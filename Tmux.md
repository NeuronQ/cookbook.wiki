# Tmux Chetsheet

**NOTE:** Tmux is client-server. When you start it by running simply `tmux`, it starts the server process if it's not already running, then it creates a new session for you and puts you in this new session.

* [Starting / stopping & sessions](##starting--stopping--sessions)
* [Windows (tabs)](#windows-tabs)
* [Panes (splits)](#panes-splits)
* [Copy-Paste](#copy-paste)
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
C-b {          move the current pane to the previous position
C-b }          move the current pane to the next position
C-b C-o        rotate window ‘up’ (i.e. move all panes)
C-b M-o        rotate window ‘down’
C-b !          move the current pane into a new separate
               window (‘break pane’)
C-b :move-pane -t :3.2
               split window 3's pane 2 and move the current pane there
```

Resizing panes:

```
C-b M-up, C-b M-down, C-b M-left, C-b M-right
               resize by 5 rows/columns
C-b C-up, C-b C-down, C-b C-left, C-b C-right
               resize by 1 row/column
```

Applying predefined layouts:

```
C-b M-1        switch to even-horizontal layout
C-b M-2        switch to even-vertical layout
C-b M-3        switch to main-horizontal layout
C-b M-4        switch to main-vertical layout
C-b M-5        switch to tiled layout
C-b space      switch to the next layout
```

---
### Copy-Paste

#### Using Tmux internal clipboard

- `C-b [`, **OR simply** simply select text with mouse if mouse is on
- move to start of selection, `C-space` to select, `M-w` at the end of selection to copy it, **OR simply** ...do nothing as text is already copied on selection
- move to destination
- `C-b ]` to paste

**NOTE:** if you see garbage text on screen while selecting, don't worry, it's not real text, just a display bug, you can scroll up/down to clear it up from the afflicted panes.

#### Using system clipboard

This is for Ubuntu, for MacOS you might need `Opt` instead of `Shift`.

- `Shift + mouse select` for lines selection (will ignore tmux panes!)
- OR `Ctrl + Shift + mouse select` for rectangular selection
- `Ctrl + Shift + C` to copy
- move somewhere else (might need to `Shift + click` to clear the selection)
- `Ctrl + Shift + V` to paster

**NOTE:** the above thing is not Tmux specific, it works with any "uncooperative" terminal app.

---
## Config file

Loaded by default on start: `~/.tmux.conf`

Things you could have in it:

```
# remap prefix to Control + a
#set -g prefix C-a
#unbind C-b
#bind C-a send-prefix

# mouse
set -g mouse on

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
