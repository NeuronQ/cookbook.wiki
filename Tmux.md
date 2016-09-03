# Tmux Chetsheet

**NOTE:** Tmux is client-server. When you start it by running simply `tmux`, it starts the server process if it's not already running, then it creates a new session for you and puts you in this new session.

* [Starting / stopping & sessions](##starting--stopping--sessions)
* [Windows (tabs)](#windows-tabs)

---
## Starting / stopping & sessions

### Start (a new session)

* `tmux` - start a new session named `0`
* `tmux new -s my-session` - start a named session

### List existing sessions

* `tmux ls`

### Start by attaching to a session

* `tmux a -t mysession`

### Detach from session

* `C-b -d` - detach from current session

### Kill session

* `tmux kill-session -t mysession`

### Session management from inside

* `C-b :new` - create new session
* `C-b s` - list existing sessions
* `C-b $` - rename current session

### Other session commands

* `tmux rename-session -t 0 database`
* `C-b D` - detach from a session (will ask for it)

---
## Windows (tabs)

### Essential

* `C-b c` - create new window
* `C-b ,` - rename window
* `C-b <number>`, `C-b p`, `C-b n` - switch window
* `C-b &` - close window
* `C-b .` - move window

### More
* `C-b w` - list windows
* `C-b f` - find window with text

