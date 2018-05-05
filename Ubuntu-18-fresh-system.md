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

* Chrome

Windows fonts (NOTE: this will require license accepting confirmation).

```
sudo apt install ttf-mscorefonts-installer
```

## Browsers fonts config

* Chrome:
  * settings > fonts: probably keep "medium (recommended)"
  * page zoom: probably set to 110% or 125%

* Firefox:
  * fonts settings: probably default size + change to use windows settings
  * about:config > layout.css.devPixelsPerPx: change from -1.00 to probably 1.10 or 1.25