Process Architecture

sshd (listener)
- accept → fork()
  - (parent) server accept loop
  - (child) execve(sshd-session)            # one per connection
    - privsep_preauth: fork()               # privilege separate
      - (parent) user session               # monitor [root]
      - (child) execve(sshd-auth)           # pre-auth, unprivileged
        - KEX, authentication, exit(0)
    - privsep_postauth: fork()              # after successful auth
      - (parent) sshd-session               # monitor [root]
      - (child) drop privileges             # user session

### [1] sshd (Listener) - sshd.c

Function execution flow

| 1 | main() | Entry point |
| --- | --- | --- |
| 2 | initialize_server_options() | Initialize default option values |
| 3 | load_server_config() / parse_server_config() | Parse sshd_config |
| 4 | sshkey_load_private() | Load host keys |
| 5 | daemon(0,0) | [Fork #1] Daemonize |
| 6 | server_listen() | Bind listen sockets, srclimit_init() |
| 7 | server_accept_loop() | Main accept loop (infinite loop) |
| 8 | ppoll() | Wait for events on the listen sockets |
| 9 | fork() | [Fork #2] Create a child when a connection is accepted |

After Fork #2:

- Parent (listener): continues the accept loop
- Child: takes over the socket, returns from `server_accept_loop()`, and then runs `execv(sshd-session)` in main()

### [2] sshd-session - sshd-session.c

| 1 | main() | Entry point (entered via execv) |
| --- | --- | --- |
| 2 | recv_rexec_state() | Receive config from the parent |
| 3 | ssh_packet_set_connection() | Initialize SSH state |
| 4 | channel_init_channels() | Initialize the channel layer |
| 5 | setitimer() | Set the login grace timeout |
| 6 | privsep_preauth(ssh) | [Fork #3] Pre-auth privilege separation |

Fork #3 branches:

|  | Monitor (privileged parent) | Unprivileged child |
| --- | --- | --- |
| Function | monitor_child_preauth() | execv(sshd-auth) |
| Role | Mediates authentication requests | Handles the network directly, performs KEX and authentication |
| Continues in | [3] below | [4] below |

After authentication completes (sshd-session.c):

| Step | Function | Role |
| --- | --- | --- |
| 7 | privsep_postauth(ssh, authctxt) | [Fork #4] Post-auth privilege separation |

Fork #4 branches:

|  | Privileged parent | User session child |
| --- | --- | --- |
| Function | monitor_child_postauth() | do_setusercontext() → continues |
| Role | Mediates operations that need privileges | Handles the session with the user's privileges |
| Continues in | [3] below | [5] below |

### [3] Monitor process - monitor.c

| Function | Role |
| --- | --- |
| monitor_child_preauth() | Mediates sshd-auth's requests during pre-auth (key signing, PAM, etc.) |
| monitor_child_postauth() | Mediates the user session's privileged requests during post-auth |
| mm_answer_*() | Handler functions for each request type |

### [4] sshd-auth (unprivileged) - sshd-auth.c

| 1 | main() | Entry point |
| --- | --- | --- |
| 2 | do_authentication2(ssh) | Main authentication loop |
| 3 | ssh_dispatch_run() | Handle SSH2_MSG_USERAUTH_REQUEST and similar messages |
| 4 | input_userauth_request() | Parse the authentication request |
| 5 | userauth_pubkey() / userauth_password() | Per-method handling |
| 6 | Report the result to the monitor | Notify the monitor with mm_request_send() |
| 2 | ssh_packet_set_connection() | Initialize SSH state |
| 3 | recv_privsep_state() → mm_get_state() | Request the config and host public keys from the monitor over RPC |
| 4 | privsep_child_demote() | Apply the sandbox |
| 5 | do_ssh2_kex() | KEX |
| 6 | do_authentication2(ssh) | authentication |
| 7  | mm_send_keystate() → exit(0) | After authentication, hand the keystate to the monitor and exit |

### [5] User Session (post-auth) - serverloop.c, session.c

5-1. Server main loop

| 1 | do_authenticated(ssh, authctxt) | Post-auth session entry point |
| --- | --- | --- |
| 2 | do_authenticated2(ssh. authctxt) | Calls server_loop2() |
| 3 | server_loop2(ssh, authctxt) | Channel event main loop |
| 4 | server_init_dispatch(ssh) | Register the dispatch table |
| 5 | ssh_dispatch_run_fatal() | Receive packets → call handlers |

5-2. Channel open handling

SSH2_MSG_CHANNEL_OPEN received
  - server_input_channel_open()
    - server_request_session()             // "session" type
      - session_open()                     // Create the Session object
      - SSH2_MSG_CHANNEL_OPEN_CONFIRMATION reply

5-3. Channel request handling (shell/exec/pty)

SSH2_MSG_CHANNEL_REQUEST received

- server_input_channel_req()
  - session_input_channel_req()
    - "pty-req"   → session_pty_req()       // Allocate the PTY (no fork)
    - "shell"     → session_shell_req()     → do_exec(ssh, s, NULL)
    - "exec"      → session_exec_req()      → do_exec(ssh, s, cmd)
    - "subsystem" → session_subsystem_req() → do_exec(ssh, s, cmd)

5-4. Command execution - do_exec() → Fork #5

do_exec()

- No PTY → do_exec_no_pty()
    - pipe() x3 (stdin/stdout/stderr)
    - fork()
        - Child: do_child()
        - Parent: session_set_fds() → back to server_loop2()
- PTY → do_exec_pty()
    - Prepare the PTY master fd
    - fork()
        - Child: pty_make_controlling_tty() → do_login() → do_child()
        - Parent: session_set_fds() → back to server_loop2()

5-5. Child process - do_child()

| 1 | Remove the SSH keys from memory with ssh_packet_clear_key() |
| --- | --- |
| 2 | do_setup_env() - build the environment variables |
| 3 | Run RC files (~/.ssh/rc, etc.) |
| 4 | For internal-sftp, call sftp_server_main() directly (no execve) |
| 5 | Login shell: execve(shell, ["-bash"], env) |
| 6 | Command: execve(shell, [sehll0, "-c", cmd], env) |

Fork summary

[Fork #1] sshd main() → daemon()          : Daemonize

[Fork #2] server_accept_loop()            : Create one sshd-session per connection

[Fork #3] privsep_preauth()               : Split off the pre-auth unprivileged process

[Fork #4] privsep_postauth()              : Split off the post-auth user-privilege process

[Fork #5] do_exec_no_pty/do_exec_pty()    : Run the actual shell/command

---


## pre-auth

The process that handles the stage before authentication during SSH connection setup.

OpenSSH uses privilege separation for security.

client

↓

[monitor]    ← root privileges, makes the authentication decisions (password check, key check, etc.)

↓   fork

[pre-auth child]   ← unprivileged process, handles network data

↓   seccomp sandbox applied

(communicates with the client directly)



What the pre-auth child does:

- SSH banner exchange
- Key exchange (kex)
- Receives the client's authentication requests → forwards them to the monitor
- Receives the result from the monitor and replies to the client
