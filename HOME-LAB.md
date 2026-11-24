# Hestia Home Lab

Client based on Hestia 0.1.0 with direct streaming, game-window readiness
events, and startup audio muting for Cartuchos Home Lab.

The Linux x86_64 release contains the client used in the Home Lab, with
debug information removed. It is dynamically linked and intended for
Arch/CachyOS. The runtime libraries are listed in `packaging/arch/PKGBUILD`
in the source code.

Extract the archive and install the executable for your user:

    install -Dm755 hestia-gnome "$HOME/.local/bin/hestia-gnome"

Open Hestia and pair it with the streaming server. In Cartuchos Home Lab,
set the Hestia executable in Preferences → Home Lab. Ordinary remote games
can be selected by their application name. Shared session profiles may
use an external readiness executable configured in Cartuchos.

Source: https://github.com/alexisrocca/hestia-home-lab
Cartuchos Home Lab: https://github.com/alexisrocca/cartuchos-home-lab
