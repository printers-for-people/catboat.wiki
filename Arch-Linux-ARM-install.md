# Installation on Arch Linux ARM

This guide assumes some basic familiarity with [Arch Linux ARM][alarm]. In particular, we don't cover how to actually set up a working Arch Linux ARM on a board: the instructions begin from the point where you've got an 'upright' system with at least one user and a working shell.

## Before you begin

1. Ensure you have some way of 'reaching' your device. This can be via SSH, or something similar: as long as you can get a shell with the ability to do root things somehow, this will work.
2. Get yourself into a shell where you either have root privileges, or (as this guide will assume) a wheel user with `sudo`.
3. If working via `sudo`, have `EDITOR` set to something (or just use `EDITOR=whatever` whenever we use `sudoedit`).

## User preparation

1. Run `sudo useradd -m -G uucp -s /bin/bash catboat`. This will create a new user `catboat`, which will be pre-added to the `uucp` group, which allows serial communication, as well as create a home directory at `/home/catboat` and set the login shell to `bash`.
2. Run `sudo pacman -Syy`, then `sudo pacman -S python-virtualenv libffi base-devel ncurses git libusb`. This will install the minimum requirements to set up, and start up, Catboat.
3. Switch to the Catboat user with `sudo -u catboat -i`.

## Catboat setup

1. Clone the Catboat repository with `git clone https://github.com/printers-for-people/catboat`.
2. Create a Python virtualenv dir with `mkdir catboat-env`, then set up a virtualenv with `virtualenv catboat-env`.
3. Install the necessary dependencies using `catboat-env/bin/pip install -r catboat/scripts/klippy-requirements.txt`.
4. Make an empty configuration file in the `catboat` user home directory using `touch printer.cfg`.
5. Return to the previous user using `exit`.

## Systemd setup and test drive

1. Copy the unit file for Catboat to the systemd init file dir using `sudo cp /home/catboat/catboat/catboat.service /etc/systemd/system`.
2. Start the Catboat unit with `sudo systemctl start catboat`.
3. Check that the Catboat unit is active using `systemctl status catboat`.
4. Ensure that the unit runs at startup with `sudo systemctl enable catboat`.

From here, you can now set up the rest. In particular, you will still need to:

* Set up Moonraker.
* Make a proper configuration file for your board.
* Set up some kind of front-end (Mainsail, Fluidd or Klipper Screen).

[alarm]: https://archlinuxarm.org/