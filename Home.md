# Workspace
## A fork of WindowMaker

# Build
Build and run Workspace:

## Debian:

Install xorg-dev, xorg, jpeg-dev, git, autotools

    apt install xorg-dev xorg jpev-dev git autotools

    git clone https://github.com/juddy/workspace.git

    cd workspace

    ./configure ; make ; sudo make install

    workspace.inst

Verify 'workspace' is in your .xinitrc

    startx

