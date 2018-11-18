# What's this?

A dumb attempt to build ancient emacs-18.59 on the latest NetBSD (and Linux), including non-x86 archtectures.

## How to build

[Gentoo portage ebuild](https://gitweb.gentoo.org/repo/gentoo.git/tree/app-editors/emacs/emacs-18.59-r12.ebuild#n45) says:
> autoconf? What's autoconf? We are living in 1992. ;-)

### NetBSD

```
% su
# export PKG_PATH=http://ftp.NetBSD.org/pub/pkgsrc/packages/NetBSD/`uname -p`/`uname -r`/All
# pkg_add -v git-base mozilla-rootcerts
# /usr/pkg/sbin/mozilla-rootcerts install
# exit
% git clone https://github.com/tsutsui/emacs-18.59-netbsd emacs-18.59
% cd emacs-18.59
% cp src/config.h-netbsd src/config.h
% make
% su
# make install
```

### debian / ubuntu / Raspbian

```
% sudo apt update
% sudo apt upgrade
% sudo apt install make gcc libx11-dev ncurses-dev git 
% git clone https://github.com/tsutsui/emacs-18.59-netbsd emacs-18.59
% cd emacs-18.59
% cp src/config.h-linux src/config.h
% make
% sudo make install
```

On ubuntu on Windows WSL, you also need the following command to disable ASLR before 'make':
```
% sudo sh -c "echo 0 > /proc/sys/kernel/randomize_va_space"
```

See also a blog entry ["Emacs 18.59 on WSL ubuntu 18.04 LTS"](http://ch.nicovideo.jp/tsutsui/blomaga/ar1554908) for more details.

### ArchLinux

```
% sudo pacman -Syu
% sudo pacman -S git base-devel libx11
% git clone https://github.com/tsutsui/emacs-18.59-netbsd emacs-18.59
% cd emacs-18.59
% cp src/config.h-linux src/config.h
% make
% sudo make install
```
