---
filetags: ":nix:nixos:package-manager:linux:snippets:epubnote:"
id: 70ae2a4f-f340-45b8-b3eb-63d2faa0e987
title: Nix Snippets
---

## nix-env - system wide programs

```shell

# View packages and search for firefox
# or search at Nix https://search.nixos.org/packages
nix-env -qaP firefox

# Install package like Firefox
nix-env -iA nixpkgs.firefox

# List installed packages
nix-env -q

# Update all nix packages
nix-env -u

# Install a package
nix-env -iA nixpkgs.<package>

# Rollback packages to a previous generation (last set of upgrades)
nix-env --rollback

# Uninstall package
# Note name is a regular name and not with nixpkgs prefix
nix-env -e firefox
# or
nix-env --uninstall firefox

# Uninstall all nix-env packages, Warning, removes itself as well
nix-env --uninstall '*'

```

## nix-channel, nix-collect-garbage, nixos-rebuild - updates and clean

``` bash

# Update Nix index
nix-channel --update

# List current channel
nix-channel --list

# Add the current stable channel as of 2024-08
nix-channel --add https://channels.nixos.org/nixos-24.05 nixpkgs
# Add unstable channel
nix-channel --add https://nixos.org/channels/nixpkgs-unstable

# Remove a channel using its alias, in this case nixpkgs
## Common fix for "Warning: name collision in input Nix expressions,  skipping"
## Is to remove the channel causing the collision for a user
## since the channel is duplicated in the root
## as root, check nix-channel --list
nix-channel remove nixpkgs

# List nixos generations
nixos-rebuild list-generations

# Generate configurations or update it from hardware scan
sudo nixos-generate-config

# NixOS Rebuild from updated configurations
sudo nixos-rebuild switch
## Rebuild using a flake referencing a specific host name (nixoshostname in this example)
sudo nixos-rebuild switch --flake ~/flake-dir#nixoshostname
### or
cd ~/flake-dir
sudo nixos-rebuild switch --flake .#nixoshostname

# NixOS Rebuild on local machine using flake and host called vps and deploy to a remote machine
nixos-rebuild switch --flake .#vps \
    --target-host root@10.1.1.2 \
    --sudo \
    --use-substitutes
## --sudo : elevate command, switch command requires root access on the target
## --use-substitutes : useful when target-host connection to cache.nixos.org is faster than connection between hosts
## Advantage of --target-host is all target host can use the security, tools, and power available on the host machine without
## the target host having that setup

## Preview rebuild changes without applying
sudo nixos-rebuild dry-activate --flake ~/flake-dir#nixoshostname

## Roll back system to previous generation
sudo nixos-rebuild switch --rollback

# Clean up old generations and packages to prevent space issues
nix-collect-garbage

# Clean up generations older than 30 days
nix-collect-garbage --delete-older-than 30d

# NixOS garbage collection
sudo nix-collect-garbage --delete-older-than 30d

```

## nix

```shell

# Active repl for commands, :q or Ctrl + d to exit
nix repl

## Flakes

### Temporary enable flakes on a command
nix flake init --experimental-features 'nix-command flakes'

### Initialize flake
nix flake init 

### Update flake inputs
nix flake update

### Update specific flake inputs
### Update only home-manager input
nix flake update home-manager
### Update only nixpkgs-unstable input
nix flake update nixpkgs-unstable
### Update only nixpkgs input
nix flake update nixpkgs
### Update an input called app, for example to update application configuration and code
nix flake update app

### Show dependencies
nix flake show

# Update Nix - see https://nix.dev/manual/nix/2.34/installation/upgrading.html
# depending on original install method
# Example - Linux multi-user non-NixOS
sudo su
nix-env --install --file '<nixpkgs>' --attr nix cacert -I nixpkgs=channel:nixpkgs-unstable
systemctl daemon-reload
systemctl restart nix-daemon

```

For NixOS flakes structured well, see [GitHub -
Misterio77/nix-starter-configs: Simple and documented config templates
to help you get started with NixOS + home-manager + flakes. All the
boilerplate you
need](https://github.com/Misterio77/nix-starter-configs?tab=readme-ov-file)

## nix-shell

Reproducible shell environments

Source: <span class="spurious-link"
target="Ad Hoc Shell Environments">*<https://nix.dev/tutorials/first-steps/ad-hoc-shell-environments.html>*</span>

Related links: [devenv for Declarative, Reproducible and Composable
Developer Environments using Nix](https://devenv.sh/), [Automatic
environment activation with direnv — nix.dev
documentation](https://nix.dev/guides/recipes/direnv) and [Setting up a
Python development environment — nix.dev
documentation](https://nix.dev/guides/recipes/python-environment)

```shell

# Activate shell with several programs
nix-shell -p git neovim nodejs

# Specific version of programs
## --run execute in bash, the command
## --pure discard most environment variables set on your system
## -I source of package declarations
nix-shell -p git --run "git --version" --pure -I nixpkgs=https://github.com/NixOS/nixpkgs/archive/2a601aafdc5605a5133a2ca506a34a3a73377247.tar.gz

```

### shell.nix

Example at: <https://github.com/rust-lang/rustlings>

```shell

# Run nix-shell with shell.nix file below
# to get a reproducible environment
nix-shell

```

- Install software, set environment variables, and run commands before
  shell with `shellHook` with everything in `mkShell`
- `shell.nix` sets up a rust environment

``` nix

let
nixpkgs = fetchTarball "https://github.com/NixOS/nixpkgs/tarball/nixos-23.11";
pkgs = import nixpkgs { config = {}; overlays = []; };
in

pkgs.mkShell {
packages = with pkgs; [
    cargo
    rustc
    rust-analyzer
    rustfmt
    clippy
    vim
];

GIT_EDITOR = "${pkgs.neovim}/bin/vim";

shellHook = ''
    git status
'';
}

```

- To pin a version of nixpkgs, use `fetchTarball` to get a specific
  version of nixpkgs:

``` nix

{ pkgs ? import (fetchTarball "https://github.com/NixOS/nixpkgs/archive/06278c77b5d162e62df170fec307e83f1812d94b.tar.gz") {}

}:

# ...

```

## Home Manager

```shell

# Update home manager and create back up files if overwritting files
home-manager switch -b backup

# Preview changes of home-manager defined by flake, user, and host name
home-manager build --flake .#user@nixoshostname
# Apply changes of home-manager defined by flake, user, and host name
home-manager switch --flake .#user@nixoshostname -b backup

# Roll back home-manager to previous generation
## List generations
home-manager generations
## Switch to generation
home-manager switch --switch-generation <n>

# Expire (delete) generations older than 30 days
home-manager expire-generations -30days

```

## nh - nix helper

```shell

# Search for a Nix package
nh search <query>

# Search with filter
# Scope options: nixpkgs, home-manager, nix-darwin, all
nh search options [--scope=<SCOPE>] <query>

# Search a local SPAM database without network access
nh search offline --db <PATH> <query>

# Rebuild NixOS like nixos-rebuild switch --flake .#myHost
nh os switch . -H myHost
# Rebuild NixOS with traditional /etc/nixos file locations
nh os switch -f '<nixpkgs/nixos>'
# Rebuild NixOS with custom nixos configuration.nix file location
nh os switch -f '<nixpkgs/nixos>' -- -I nixos-config=/path/to/configuration.nix

# Rebuild Darwin like darwin-rebuild switch --flake .#myHost
nh darwin switch . -H myHost
# Rebuild Home Manager like home-manager switch --flake .#myHost
nh home switch . -c myHome

# Clean and at least keep gcroots and generations in this time range  (--keep-since)
# and keep at least one kcroot per direnv project (--keep-one)
nh clean all --keep-since 30d --keep-one

# Help for clean all
nh clean all --help

```

### Building a Container with Nix and Flakes

Use cases:

- Locked dependencies and multiple platform builds
- Development environment using the shell of the result output/container
  (similar to podman/docker exec or running with interative terminal)

Commands from [Building and running Docker images -
Nix.dev](https://nix.dev/tutorials/nixos/building-and-running-docker-images.html)
and flake version from [Docker Has One BIG Problem - DevOps Toolbox -
YouTube](https://www.youtube.com/watch?v=iGHmNe9JwwY)

Sample `hello-container.nix`

```shell

# Option 1 Stable Nix
nix-build hello-container.nix
docker load < result

# Option 2 Nix with flakes
# Add files to git and lock dependencies from flake.nix with:
nix flake lock
nix build .#packages.86_64-linux.image
docker load - i result

```

Use `nixos-rebuild switch` with `--target-host` can deploy a nix built
container to a remote host where the container image is in the
`flake.nix` of the deployed application as described in [Why I'm no
longer using Docker (on a VPS) - Dreams of Code -
YouTube](https://www.youtube.com/watch?v=zCzQ88aXV4g). The video
concludes that [Nix
containers](https://wiki.nixos.org/wiki/NixOS_Containers) can do away
with Docker containers and provide isolation.

## See Also

- [NixOS and Nix functional package manager](/garden/notes/005-tech-nix-nixos)
