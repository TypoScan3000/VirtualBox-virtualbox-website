---
layout: wiki
---

## FreeBSD build instructions

<https://www.freebsd.org/doc/handbook/virtualization-host-virtualbox.html> <br />
<https://wiki.freebsd.org/VirtualBox>

The FreeBSD build instructions are being worked on as the FreeBSD port advances.

If you like to help out with the FreeBSD port, please join the <a id="vbox-dev"></a> irc channel or drop a mail on the development mailing list.

*Current state:* It works quite stable by now for FreeBSD 7.x and 8-CURRENT. There is a port in the FreeBSD ports tree too.

## Prerequisites

You need:

 * *GCC 3.2.3 or later (except for the GCC 4.0.x series)* <br />
   => The default GCC should be fine.
 * *Yasm 0.6.2 or later* <br />
   => `/usr/ports/devel/yasm`
 * *as86* (real mode assembler, usually part of the _dev86_ or _bin86_ package) <br />
   => `/usr/ports/devel/dev86`
 * *bcc* (Bruce Evans C Compiler; often part of the _dev86_ package) <br />
   => `/usr/ports/devel/dev86` (same as above)
 * *IASL* (Intel ACPI compiler) <br />
   => The one installed into `/usr/sbin/iasl` should be fine. <br />
 * *xsltproc* (libxslt, XML style sheet processor)<br />
   => `/usr/ports/textproc/libxslt`
 * *libxml2* <br />
   => `/usr/ports/textproc/libxml2`
 * *libXcursor* (required to support color mouse pointers in guest) <br />
   => Probably installed, if not try `/usr/ports/x11/libXcursor`.
 * *libpng* <br />
   => `/usr/ports/graphics/png`
 * *libIDL* <br />
   => `/usr/ports/devel/libIDL`
 * *libSDL* <br />
   => `/usr/ports/devel/sdl12`
 * *mkisofs* (required only for additions which aren't supported yet) <br />
   => `/usr/ports/sysutils/cdrtools`
 * *kBuild* (The one provided with the VirtualBox sources doesn't with FreeBSD 8-CURRENT) <br />
   => `/usr/ports/devel/kBuild`
 * *curl* <br />
   => `/usr/ports/ftp/curl`
 * *libXmu* <br />
   => `/usr/ports/x11-toolkits/libXmu`
 * *Qt 4.4.x* <br />
   => `/usr/ports/x11-toolkits/qt4-gui`, `/usr/ports/net/qt4-network`, `/usr/ports/devel/qt4-moc`, `/usr/ports/net/qt4-uic`, `/usr/ports/net/qt4-rcc`   and `/usr/ports/net/qt4-linguist` ; or configure --disable-qt

## Building VirtualBox

 1. Change to the root directory of the sources and execute the configure script:
  ```wiki
  ./configure --disable-hardening
  ```
 If it finds everything it needs, it will create a file called 'AutoConfig.kmk' containing paths to the various tools on your system. Also, it will create an environment setup script called `env.sh`.  This step only has to be done once (if something changes in your build tool setup, you might have to repeat it but keep in mind that both output files will be overwritten).

 The switch _--disable-hardening_ should *not* be used for building packages for redistribution or for production use.

 2. Whenever you want to build VirtualBox, you have to open a shell and source the generated environment setup script 'env.sh', i.e. do
  ```wiki
  source ./env.sh
  ```

 3. To build a release package, type
  ```wiki
  kmk all
  ```
 This produces the required binaries in `out/freebsd.x86/release/bin/`. If you want to build a debug version, type
  ```wiki
  kmk BUILD_TYPE=debug
  ```
 In case you have more than one CPU core, kmk will automatically do a parallel build.

## Running your build
You can run VirtualBox directly from the build target directory (`out/freebsd.x86/release/bin/`).

You have to load the kernel driver first using `kldload ./vboxdrv.ko` as root. Make sure you give yourself read and write access to `/dev/vboxdrv`.

If you made a _hardened build_, make sure that the setuid stubs have the correct permissions:
  ```wiki
  for f in VirtualBox VBoxHeadless VBoxSDL VBoxBFE VBoxNetDHCP VBoxNetAdpCtl; do
    chown root.root $f
    chmod 4511 $f
  done
  ```

Finally, you can start one of the frontends, e.g.
  ```wiki
  LD_LIBRARY_PATH=. ./VirtualBox
  ```

