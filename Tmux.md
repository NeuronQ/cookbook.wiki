# Tmux Chetsheet

**NOTE:** Tmux is client-server. When you start it by running simply `tmux`, it starts the server process if it's not already running, then it creates a new session for you and puts you in this new session.

* [Starting / stopping & sessions](##starting--stopping--sessions)
* [Windows (tabs)](#windows-tabs)
* [Panes (splits)](#panes-splits)
* [Config file](#config-file)
* [Tmuxinator](#tmuxinator)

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

* `C-b d` - detach from current session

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
* `C-b ,` - rename current window
* `C-b <number>`, `C-b p`, `C-b n` - switch window
* `C-b &` - close window
* `C-b .` - move window

### More
* `C-b w` - list windows
* `C-b f` - find window with text
* `:joinp -s :2` - move window 2 into a new pane in the current window
* `:joinp -t :1` - move the current pane into a new pane in window 1

---
## Panes (splits)

### Essential

`C-b %` - split current pane into left/right panes
`C-b "` - split current pane into top/bottom panes
`C-b <arrow_keys>` - switch panel
`C-d`, `C-b x`, `exit` - close panel
`C-b z` - minimize/maximize current pane (make it go full screen)
`C-b C-<arrow_key>` - resize pane in a particular direction

### More

* `C-b q` - show pane numbers
* `C-b o` - go to the next pane (cycle through all of them)
* `C-a ;` - go to the "last" (previously used) pane
* `C-b <space>` - toggle between layouts

Moving panes around:

```
C-a {          move the current pane to the previous position
C-a }          move the current pane to the next position
C-a C-o        rotate window ‘up’ (i.e. move all panes)
C-a M-o        rotate window ‘down’
C-a !          move the current pane into a new separate
               window (‘break pane’)
C-a :move-pane -t :3.2
               split window 3's pane 2 and move the current pane there
```

Resizing panes:

```
C-a M-up, C-a M-down, C-a M-left, C-a M-right
               resize by 5 rows/columns
C-a C-up, C-a C-down, C-a C-left, C-a C-right
               resize by 1 row/column
```

Applying predefined layouts:

```
C-a M-1        switch to even-horizontal layout
C-a M-2        switch to even-vertical layout
C-a M-3        switch to main-horizontal layout
C-a M-4        switch to main-vertical layout
C-a M-5        switch to tiled layout
C-a space      switch to the next layout
```

---
## Config file

Loaded by default on start: `~/.tmux.conf`

Things to have in it:

```
# remap prefix to Control + a
set -g prefix C-a
unbind C-b
bind C-a send-prefix

# force a reload of the config file
unbind r
bind r source-file ~/.tmux.conf
```

---
### Tmuxinator

Mostly to manually save tmux sessions.

https://github.com/tmuxinator/tmuxinator

```
sudo apt-get install tmuxinator
```

**NOTE:** This assumes `$EDITOR` variable is set. If not, add `export EDITOR='vim'` (or whatever else you like) to `~/.bashrc` and `source ~/.bashrc` to apply change to current session too.

```
mux new <project-name> # create and start editing config
mux open <project-name> # edit config
mux start <project-name> [-n <session-name>] # start
```

**NOTES:**
- the project name becomes the tmux session name (the `-n <session-name>` option can prevnet this when starting so as not to attach to an existing session -  as explained below - but instead to make a new one with the given name, leaving the old one alone)
- if a session with this name already exists, it attaches to it instead (so kill the session before to apply your changes to its config)
