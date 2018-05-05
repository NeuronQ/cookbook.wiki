## First things

* login/signup to an Ubuntu account to enable LivePatch
* update

## Basic Input and UX tweaks

* remove laucher icons, pin Terminal icon
* settings: Applications > Settings
  * Dock: size=32, autohide
  * Devices > Mouse & Trackpad: ...
* Gnome Tweaks: install from Software > Search
  * Top Bar > Clock > Date: On
  * Keyboard & Mouse > Keyboard > Additional Layout Options > Ctr position > Caps Lock as Ctrl: Yes
* Configure dock to only show windows from current workspace:
```
gsettings set org.gnome.shell.extensions.dash-to-dock isolate-workspaces true
```

## Gnome Extensions

To enable them:

```
sudo apt install gnome-shell-extensions -y
sudo apt install chrome-gnome-shell  # needed by browser connector
```

Visist http://extensions.gnome.org and install browser extension.

Get `No Title Bar` extension and configure it from the Tweaks Tool:
* Basic settings > Window control buttons: After app menu
* Basic settings > Autohide buttons: Off

## Terminal config

* Right click > show menu bar: off

## Basic dev & power-user tools

```
sudo apt install synaptic -y
sudo apt install git -y
sudo apt install tmux -y
sudo apt install tmuxinator -y
sudo apt install screen -y
sudo apt install vim -y
sudo apt install emacs -y
sudo apt install curl -y
sudo apt install httpie -y
sudo apt install build-essential -y
sudo apt install python -y
sudo apt install python3 -y
```

## Useful apps

Install from Ubuntu Software (as Snap Store apps have better chances of being up to date... maybe...):

* VLC
* Skype
* Gimp
* Inkscape
* Darktable
* XNViewMP
* XNSketch
* qBittorrent

Install manually:

* Chrome (remember to right-click system tray and disallow it to run in background)

* Windows fonts (NOTE: this will require license accepting confirmation).

```
sudo apt install ttf-mscorefonts-installer
```

* SublimeText

## Browsers fonts config

* Chrome:
  * settings > fonts: probably keep "medium (recommended)"
  * page zoom: probably set to 110% or 125%

* Firefox:
  * fonts settings: probably default size + change to use windows settings
  * about:config > layout.css.devPixelsPerPx: change from -1.00 to probably 1.10 or 1.25