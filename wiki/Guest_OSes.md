---
layout: wiki
---

# Status: Guest OSes

The following table gives an overview of how well VirtualBox operating systems work in its virtual machines. Rows marked with an asterisk (*) contain information reported by users and not verified by the VirtualBox team.
(Page last updated 2020-02-24)

*This table reflects operating systems which should work with the most recent version of VirtualBox but without any guarantee. To get a list of commercially supported guest operating systems of VirtualBox, please follow [this](http://www.oracle.com/technetwork/server-storage/virtualbox/support/index.html) link.*

<table width="100%" style="background:rgb(222,228,234);">
  <tr>
    <td style="background: white;"></td>
    <td style="background: white;"><b>Guest OS</b></td>
    <td style="background: white;"><b>Status</b></td>
    <td style="background: white;"><b>Remarks</b></td>
  </tr>
  
  <tr><td colspan=4><b>Windows family</b></td></tr>
  
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Windows 10 build 10586 (32/64-bit)</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;">Requires AMD-V or VT-x.</td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Windows 10 build 10240 (32/64-bit)</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;">Requires AMD-V or VT-x.</td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Windows 8 (32/64-bit)</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;">Requires AMD-V or VT-x.</td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Windows 7 (32/64-bit)</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Windows Vista (32/64-bit)</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Windows 2000</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Windows XP (32/64-bit)</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Windows Server 2012 (also R2)</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Windows Server 2008 (32/64-bit, also R2)</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Windows Server 2003 (32/64-bit)</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Windows NT</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;">Some issues with old service packs. Recommended to install service pack 6a. Shared folders not implemented.</td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">* Windows 98/98 SE/ME</td>
    <td style="background: white;">Works, no Additions available</td>
    <td style="background: white;">Slow because VirtualBox is not optimized for it. Install a 3rd party VESA graphics driver or disable hardware virtualization.</td>
    <td style="background: white;"> </td>
  </tr>
  
  <tr><td colspan=4><b>Linux family</b></td></tr>
  
  <tr><td colspan=4>Generally, all 2.4 and 2.6+ kernels work; however, we recommend 2.6.13 or above for better performance.  Kernels 2.6.18 to 2.6.18.2 contain a race condition (which was unfortunately backported to the Ubuntu 6.06 Server and 6.10 kernels) that can cause boot crashes in virtual machines.</td></tr>
  
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Ubuntu 5.10 /<br>6.06 Desktop /<br> 7.04 - 12.10</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <!--works partially: -->
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">Ubuntu 6.06 Server/6.10</td>
    <td style="background: white;">Works partially, with Additions</td>
    <td style="background: white;"> 	 The Ubuntu 6.06 Server and 6.10 kernels suffer from the race condition mentioned above. </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Debian 6.0 - 8.0</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Debian 5.0</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Debian 4.0 (32-bit)</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Debian 3.1</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;">Requires IDE Controller. </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">SUSE 9/10.0</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;">Disable VT-x </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">openSUSE 10.2</td>
    <td style="background: white;">Works partially, with Additions</td>
    <td style="background: white;"> 	 The openSUSE 10.2 kernel suffers from the race condition mentioned above. </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">openSUSE 10.3</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"></td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">openSUSE 11.0-11.3</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"></td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Mandriva 2008</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;">Mandriva 2008 has the guest additions for VirtualBox 1.5 installed by default.  These should be updated after installation.</td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Mandriva 2009.0/2009.1</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Mandrake 10.1</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">*Mandrake 9.2</td>
    <td style="background: white;">Works, without Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Fedora Core 1/4/5/6</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Fedora 7-23</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;">Fedora 7 and 9 have problems with Additions. We recommend you upgrade before installing Guest Additions.</td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Oracle Linux 8</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Oracle Linux 7</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Oracle Linux 6</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Oracle Linux 5</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;">5.3+ Recommended if using VirtIO. </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Oracle Linux 4</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;">Requires IDE Controller, 4.8+ Recommended if using VirtIO. </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">RHEL7</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">RHEL6</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">RHEL5, CentOS 5 (32/64-bit)</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;">5.3+ Recommended if using VirtIO. </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">RHEL4, CentOS 4 (32/64-bit)</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;">Requires IDE Controller. 4.8+ Recommended if using VirtIO. </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">RHEL3, OEL3, CentOS 3 (32/64-bit)</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;">Requires IDE Controller. Sound broken.</td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">* Red Hat Linux 9</td>
    <td style="background: white;">Works, without Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">* Red Hat Linux 7</td>
    <td style="background: white;">Works, partially without Additions</td>
    <td style="background: white;">Requires VT-x, and text-mode only. </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">* Xandros 4</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">ArchLinux</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;">Installation has to be booted with the <code>ide-legacy</code> option.</td>
  </tr>
  <tr><td colspan=4><b>Solaris</b></td></tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Solaris 10 5.08 and later</td>
    <td style="background: white;">Works, with Guest Additions</td>
    <td style="background: white;"></td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Solaris 11</td>
    <td style="background: white;">Works, with Guest Additions</td>
    <td style="background: white;"></td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">OpenSolaris 2008.05 and later</td>
    <td style="background: white;">Works, with Guest Additions</td>
    <td style="background: white;"></td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">Older Solaris x86 releases</td>
    <td style="background: white;">Works, no Guest Additions</td>
    <td style="background: white;"></td>
  </tr>
  <tr><td colspan=4><b>Mac OS X</b></td></tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">Mac OS X Server (Leopard, Snow Leopard)</td>
    <td style="background: white;">Works without Additions</td>
    <td style="background: white;">See Manual for more information.</td>
  </tr>
  <tr><td colspan=4><b>Unices</b></td></tr>
  
  <!--works partially: -->
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">FreeBSD</td>
    <td style="background: white;">Works, with Guest Additions</td>
    <td style="background: white;">FreeBSD 6.2 is known to cause problems. Requires VT-x. Requires FreeBSD Guest Additions, available as a port emulators/virtualbox-ose-additions.</td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_red.png" width="10" height="10"></td>
    <td style="background: white;">* PC-BSD 1.3</td>
    <td style="background: white;">Doesn't work</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">* PC-BSD 7.1.1</td>
    <td style="background: white;">Works, no Additions available</td>
    <td style="background: white;">Requires VT-x or AMD-V hardware virtualization support.</td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">* PC-BSD 8.1</td>
    <td style="background: white;">Works, no Additions available</td>
    <td style="background: white;">Requires VT-x or AMD-V hardware virtualization support.</td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">* PC-BSD >= 9.0</td>
    <td style="background: white;">Works, with Guest Additiona</td>
    <td style="background: white;">Requires VT-x or AMD-V hardware virtualization support. Requires FreeBSD Guest Additions, available as a port emulators/virtualbox-ose-additions.</td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">OpenBSD</td>
    <td style="background: white;">Works, no Additions available</td>
    <td style="background: white;">Requires VT-x or AMD-V hardware virtualization support.</td>
  </tr>
  
  
  
  <tr><td colspan=4><b>Others</b></td></tr>
  
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">DOS</td>
    <td style="background: white;">Works, no Additions available</td>
    <td style="background: white;">Only limited testing as part of system installation processes has been performed.</td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_green.png" width="10" height="10"></td>
    <td style="background: white;">OS/2 2.0 and later (32-bit)</td>
    <td style="background: white;">Works, with Additions</td>
    <td style="background: white;">Requires VT-x or AMD-V hardware virtualization support.</td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">OS/2 1.x (16-bit)</td>
    <td style="background: white;">Works, no Additions available</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">QNX 4.25</td>
    <td style="background: white;">Works, no Additions available</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">* QNX Neutrino 6.32</td>
    <td style="background: white;">Works, no Additions available</td>
    <td style="background: white;">Requires VT-x or AMD-V hardware virtualization support.</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">Novell Netware 6.5</td>
    <td style="background: white;">Works, no Additions available</td>
    <td style="background: white;">Single VCPU only.</td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">BeOS R5</td>
    <td style="background: white;">Works, no Additions available</td>
    <td style="background: white;">Minor issues. PIIX3 IDE needs to be used for good performance.</td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">Haiku</td>
    <td style="background: white;">Works, no Additions available</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">Syllable</td>
    <td style="background: white;">Works, no Additions available</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">* Visopsys</td>
    <td style="background: white;">Works, no Additions available</td>
    <td style="background: white;">Note there is a bug in the Visopsys installer, see <a href="https://forums.virtualbox.org/viewtopic.php?f=4&t=3730&start=45#p259925">forum post</a>.</td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">ReactOS</td>
    <td style="background: white;">Works, no Additions available</td>
    <td style="background: white;"> </td>
  </tr>
  <tr>
    <td style="background: white;"><img src="/graphics/status_yellow.png" width="10" height="10"></td>
    <td style="background: white;">* SkyOS</td>
    <td style="background: white;">Works, no Additions available</td>
    <td style="background: white;"> </td>
  </tr>
<!-- this creates extraneous text, but why?! </table> -->

