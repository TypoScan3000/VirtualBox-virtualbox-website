---
layout: wiki
---

# Download VirtualBox for Linux Hosts

*Note:* The package architecture has to match the Linux kernel architecture, that is, if you are running a 64-bit kernel, install the appropriate AMD64 package (it does not matter if you have an Intel or an AMD CPU). Mixed installations (e.g. Debian/Lenny ships an AMD64 kernel with 32-bit packages) are not supported. To install VirtualBox anyway you need to setup a 64-bit chroot environment.

The VirtualBox base package binaries are released under the terms of the [GPL version 3](GPLv3).

Please choose the appropriate package for your Linux distribution.
{% include lin-latest.md %}

You might want to compare the checksums to verify the integrity of downloaded packages.
_The SHA256 checksums should be favored as the MD5 algorithm must be treated as insecure! _
{% include chk-latest.md %}

### Oracle Linux
Users of Oracle Linux 7, 8 and 9 can use the Oracle Linux yum [repository](http://yum.oracle.com/) and enable the [ol7_developer](http://yum.oracle.com/repo/OracleLinux/OL7/developer/x86_64/index.html) channel for Oracle Linux 7, the [ol8_developer](http://yum.oracle.com/repo/OracleLinux/OL8/developer/x86_64/index.html) channel for Oracle Linux 8, or the [ol9_developer](http://yum.oracle.com/repo/OracleLinux/OL9/developer/x86_64/index.html) channel for Oracle Linux 9.

This can be done with
  ```wiki
  yum install oraclelinux-developer-release-*
  ```

After that, do
  ```wiki
  yum install VirtualBox-7.0
  ```
to get the latest maintenance release of VirtualBox 7.0.x installed.

### Debian-based Linux distributions
Add the following line to your `/etc/apt/sources.list`. For Debian 11 and older, replace '`<mydist>`' with '`bullseye`', '`buster`', or '`stretch`'. For Ubuntu 22.04 and older, 'replace '`<mydist>`' with '`jammy`', '`eoan`', '`bionic`', '`xenial`',
  ```wiki
  deb [arch=amd64 signed-by=/usr/share/keyrings/oracle-virtualbox-2016.gpg] https://download.virtualbox.org/virtualbox/debian <mydist> contrib
  ```

The Oracle public key for verifying the signatures can be downloaded [here](https://www.virtualbox.org/download/oracle_vbox_2016.asc). You can add these keys with
  ```wiki
  sudo gpg --yes --output /usr/share/keyrings/oracle-virtualbox-2016.gpg --dearmor oracle_vbox_2016.asc
  ```
or combine downloading and registering:
  ```wiki
  wget -O- https://www.virtualbox.org/download/oracle_vbox_2016.asc | sudo gpg --yes --output /usr/share/keyrings/oracle-virtualbox-2016.gpg --dearmor
  ```
The key fingerprint for oracle_vbox_2016.asc is
  ```wiki
  B9F8 D658 297A F3EF C18D  5CDF A2F6 83C5 2980 AECF
  Oracle Corporation (VirtualBox archive signing key) <info@virtualbox.org>
  ```

To install VirtualBox, do
  ```wiki
  sudo apt-get update
  sudo apt-get install virtualbox-7.1
  ```
Replace `virtualbox-7.1` by `virtualbox-7.0` to install the latest VirtualBox 7.0 build.

What to do when experiencing *The following signatures were invalid: BADSIG ...* when refreshing the packages from the repository?
  ```wiki
  # sudo -s -H
  # apt-get clean
  # rm /var/lib/apt/lists/*
  # rm /var/lib/apt/lists/partial/*
  # apt-get clean
  # apt-get update
  ```

If you previously added the Oracle key(s) to your default keyring (now considered insecure), remove them again with:
  ```wiki
  sudo apt-key remove 5CDFA2F683C52980AECF
  sudo apt-key remove D9C954422A4B98AB5139
  ```

_(As of VirtualBox 3.2, the signing key was changed. The old Sun public key for apt-secure can be downloaded [here](https://download.virtualbox.org/virtualbox/debian/sun_vbox.asc). Likewise, the Oracle public key for distributions older than Debian 8 and Ubuntu 16.04 can be downloaded [here](https://www.virtualbox.org/download/oracle_vbox.asc).)_


### RPM-based Linux distributions

We provide a yum/dnf-style repository for Oracle Linux/Fedora/RHEL/openSUSE. All .rpm packages are signed. The Oracle public key for rpm can be downloaded [here](https://www.virtualbox.org/download/oracle_vbox_2016.asc). You can add this key _(not normally necessary, see below!)_ with
  ```wiki
  sudo rpm --import oracle_vbox_2016.asc
  ```
or combine downloading and registering:
  ```wiki
  wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | rpm --import -
  ```
The key fingerprint is
  ```wiki
  B9F8 D658 297A F3EF C18D  5CDF A2F6 83C5 2980 AECF
  Oracle Corporation (VirtualBox archive signing key) <info@virtualbox.org>
  ```
After importing the public key, the package signature can be checked with
  ```wiki
  rpm --checksig PACKAGE_NAME
  ```
''Note that importing the key is not necessary for yum users (Oracle Linux/Fedora/RHEL/CentOS) when using one of the virtualbox.repo files from below as yum downloads and imports the public key automatically! Zypper users should run
  ```wiki
  zypper refresh
  ```
''

_(As of VirtualBox 6.1.44/7.0.8, the same signing key as for Debian packages since 2016 is used. The Oracle public key for older rpm packages and not updated repositories can be downloaded [here](https://www.virtualbox.org/download/oracle_vbox.asc).)_

The package signature is checked by yum/dnf/zypper as well:
 * Users of *Oracle Linux* / *RHEL* can add [the Oracle Linux repo file](https://download.virtualbox.org/virtualbox/rpm/el/virtualbox.repo) to _/etc/yum.repos.d/_.
 * Users of *Fedora* can add [the Fedora repo file](https://download.virtualbox.org/virtualbox/rpm/fedora/virtualbox.repo) to _/etc/yum.repos.d/_.
 * Users of *openSUSE* can add [the openSUSE repo file](https://download.virtualbox.org/virtualbox/rpm/opensuse/virtualbox.repo) to _/etc/zypp/repos.d/_.
