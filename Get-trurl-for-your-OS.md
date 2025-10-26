# Linux

## debian | ubuntu

    apt install trurl

## Arch Linux

    pacman -S trurl

## Fedora

    dnf install trurl

[package details](https://src.fedoraproject.org/rpms/trurl)

## Nix/NixOS

Depending on your system, one of:

    nix-shell -p trurl
    nix-env -iA nixpkgs.trurl
    nix profile install nixpkgs#trurl
    environment.systemPackages = [ pkgs.trurl ];

[package details](https://search.nixos.org/packages?channel=unstable&show=trurl&from=0&size=50&sort=relevance&type=packages&query=trurl)

## Gentoo

    emerge net-misc/trurl

# macOS

## macports

    sudo port install trurl

## Homebrew

    brew install trurl

# Windows

As part of the official curl binary packages (EXPERIMENTAL):<br>
https://curl.se/windows/

Unstable/development daily builds:<br>
https://github.com/curl/curl-for-win/actions/workflows/daily.yml

# Build it yourself

1. Download the tarball from https://curl.se/trurl
2. Run `make`
3. Invoke `./trurl`
x.