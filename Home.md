None selected

Skip to content
Using Gmail with screen readers
in:sent 
Conversations
51% of 15 GB used
Terms · Privacy · Program Policies
Last account activity: 0 minutes ago
Open in 1 other location · Details
Microsoft Windows [Version 10.0.19045.4894]
(c) Microsoft Corporation. All rights reserved.

C:\Users\pc>ssh -i C:\Users\pc\Downloads\hacker2.pem ec2-user@54.210.85.110
The authenticity of host '54.210.85.110 (54.210.85.110)' can't be established.
ECDSA key fingerprint is SHA256:s014WMIV9weNHzrZovI/EHf/al79yzxpVQ7uRMCQHIM.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '54.210.85.110' (ECDSA) to the list of known hosts.
Register this system with Red Hat Insights: insights-client --register
Create an account or view all your systems at https://red.ht/insights-dashboard
[ec2-user@ip-172-31-33-20 ~]$
[ec2-user@ip-172-31-33-20 ~]$
[ec2-user@ip-172-31-33-20 ~]$
[ec2-user@ip-172-31-33-20 ~]$
[ec2-user@ip-172-31-33-20 ~]$ sudo -i
[root@ip-172-31-33-20 ~]#
[root@ip-172-31-33-20 ~]#
[root@ip-172-31-33-20 ~]#
[root@ip-172-31-33-20 ~]#
[root@ip-172-31-33-20 ~]#
[root@ip-172-31-33-20 ~]# hostnamectl set-hostname ansible.example.com
[root@ip-172-31-33-20 ~]# bash
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]# yum install -y
Updating Subscription Management repositories.
Unable to read consumer identity

This system is not registered with an entitlement server. You can use "rhc" or "subscription-manager" to register.

usage: yum install [-c [config file]] [-q] [-v] [--version] [--installroot [path]] [--nodocs] [--noplugins] [--enableplugin [plugin]] [--disableplugin [plugin]] [--releasever RELEASEVER] [--setopt SETOPTS] [--skip-broken] [-h]
                   [--allowerasing] [-b | --nobest] [-C] [-R [minutes]] [-d [debug level]] [--debugsolver] [--showduplicates] [-e ERRORLEVEL] [--obsoletes] [--rpmverbosity [debug level name]] [-y] [--assumeno] [--enablerepo [repo]]
                   [--disablerepo [repo] | --repo [repo]] [--enable | --disable] [-x [package]] [--disableexcludes [repo]] [--repofrompath [repo,path]] [--noautoremove] [--nogpgcheck] [--color COLOR] [--refresh] [-4] [-6]
                   [--destdir DESTDIR] [--downloadonly] [--comment COMMENT] [--bugfix] [--enhancement] [--newpackage] [--security] [--advisory ADVISORY] [--bz BUGZILLA] [--cve CVES] [--sec-severity {Critical,Important,Moderate,Low}]
                   [--forcearch ARCH]
                   PACKAGE [PACKAGE ...]
yum install: error: the following arguments are required: PACKAGE
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]# lsblk
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
xvda    202:0    0   10G  0 disk
├─xvda1 202:1    0    1M  0 part
├─xvda2 202:2    0  200M  0 part /boot/efi
├─xvda3 202:3    0    1G  0 part /boot
└─xvda4 202:4    0  8.8G  0 part /
xvdb    202:16   0    2G  0 disk
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]# fdisk dev/xvdb

Welcome to fdisk (util-linux 2.37.4).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

fdisk: cannot open dev/xvdb: No such file or directory
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]# fdisk
fdisk: bad usage
Try 'fdisk --help' for more information.
[root@ansible ~]# fdisk /dev/xvdb

Welcome to fdisk (util-linux 2.37.4).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table.
Created a new DOS disklabel with disk identifier 0xc169fd0d.

Command (m for help):


Command (m for help):


Command (m for help):


Command (m for help):


Command (m for help):


Command (m for help): p

Disk /dev/xvdb: 2 GiB, 2147483648 bytes, 4194304 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xc169fd0d

Command (m for help): g
Created a new GPT disklabel (GUID: 4CDFABE9-B4CA-9A4B-818F-8DAC60022CBE).

Command (m for help): n
Partition number (1-128, default 1):
First sector (2048-4194270, default 2048):
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-4194270, default 4194270):

Created a new partition 1 of type 'Linux filesystem' and of size 2 GiB.

Command (m for help): p
Disk /dev/xvdb: 2 GiB, 2147483648 bytes, 4194304 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 4CDFABE9-B4CA-9A4B-818F-8DAC60022CBE

Device     Start     End Sectors Size Type
/dev/xvdb1  2048 4194270 4192223   2G Linux filesystem

Command (m for help): t
Selected partition 1
Partition type or alias (type L to list all): l
  1 EFI System                     C12A7328-F81F-11D2-BA4B-00A0C93EC93B
  2 MBR partition scheme           024DEE41-33E7-11D3-9D69-0008C781F39F
  3 Intel Fast Flash               D3BFE2DE-3DAF-11DF-BA40-E3A556D89593
  4 BIOS boot                      21686148-6449-6E6F-744E-656564454649
  5 Sony boot partition            F4019732-066E-4E12-8273-346C5641494F
  6 Lenovo boot partition          BFBFAFE7-A34F-448A-9A5B-6213EB736C22
  7 PowerPC PReP boot              9E1A2D38-C612-4316-AA26-8B49521E5A8B
  8 ONIE boot                      7412F7D5-A156-4B13-81DC-867174929325
  9 ONIE config                    D4E6E2CD-4469-46F3-B5CB-1BFF57AFC149
 10 Microsoft reserved             E3C9E316-0B5C-4DB8-817D-F92DF00215AE
 11 Microsoft basic data           EBD0A0A2-B9E5-4433-87C0-68B6B72699C7
 12 Microsoft LDM metadata         5808C8AA-7E8F-42E0-85D2-E1E90434CFB3
 13 Microsoft LDM data             AF9B60A0-1431-4F62-BC68-3311714A69AD
 14 Windows recovery environment   DE94BBA4-06D1-4D40-A16A-BFD50179D6AC
 15 IBM General Parallel Fs        37AFFC90-EF7D-4E96-91C3-2D7AE055B174
 16 Microsoft Storage Spaces       E75CAF8F-F680-4CEE-AFA3-B001E56EFC2D
 17 HP-UX data                     75894C1E-3AEB-11D3-B7C1-7B03A0000000
 18 HP-UX service                  E2A1E728-32E3-11D6-A682-7B03A0000000
 19 Linux swap                     0657FD6D-A4AB-43C4-84E5-0933C84B4F4F
 20 Linux filesystem               0FC63DAF-8483-4772-8E79-3D69D8477DE4
 21 Linux server data              3B8F8425-20E0-4F3B-907F-1A25A76F98E8
 22 Linux root (x86)               44479540-F297-41B2-9AF7-D131D5F0458A
 23 Linux root (x86-64)            4F68BCE3-E8CD-4DB1-96E7-FBCAF984B709
 24 Linux root (ARM)               69DAD710-2CE4-4E3C-B16C-21A1D49ABED3
 25 Linux root (ARM-64)            B921B045-1DF0-41C3-AF44-4C6F280D3FAE
 26 Linux root (IA-64)             993D8D3D-F80E-4225-855A-9DAF8ED7EA97
 27 Linux reserved                 8DA63339-0007-60C0-C436-083AC8230908
 28 Linux home                     933AC7E1-2EB4-4F13-B844-0E14E2AEF915
 29 Linux RAID                     A19D880F-05FC-4D3B-A006-743F0F84911E
 30 Linux LVM                      E6D6D379-F507-44C2-A23C-238F2A3DF928
 31 Linux variable data            4D21B016-B534-45C2-A9FB-5C16E091FD2D
 32 Linux temporary data           7EC6F557-3BC5-4ACA-B293-16EF5DF639D1
 33 Linux /usr (x86)               75250D76-8CC6-458E-BD66-BD47CC81A812
 34 Linux /usr (x86-64)            8484680C-9521-48C6-9C11-B0720656F69E
 35 Linux /usr (ARM)               7D0359A3-02B3-4F0A-865C-654403E70625
 36 Linux /usr (ARM-64)            B0E01050-EE5F-4390-949A-9101B17104E9
 37 Linux /usr (IA-64)             4301D2A6-4E3B-4B2A-BB94-9E0B2C4225EA
 38 Linux root verity (x86)        D13C5D3B-B5D1-422A-B29F-9454FDC89D76
 39 Linux root verity (x86-64)     2C7357ED-EBD2-46D9-AEC1-23D437EC2BF5
 40 Linux root verity (ARM)        7386CDF2-203C-47A9-A498-F2ECCE45A2D6
 41 Linux root verity (ARM-64)     DF3300CE-D69F-4C92-978C-9BFB0F38D820
 42 Linux root verity (IA-64)      86ED10D5-B607-45BB-8957-D350F23D0571
 43 Linux /usr verity (x86)        8F461B0D-14EE-4E81-9AA9-049B6FB97ABD
 44 Linux /usr verity (x86-64)     77FF5F63-E7B6-4633-ACF4-1565B864C0E6
 45 Linux /usr verity (ARM)        C215D751-7BCD-4649-BE90-6627490A4C05
 46 Linux /usr verity (ARM-64)     6E11A4E7-FBCA-4DED-B9E9-E1A512BB664E
 47 Linux /usr verity (IA-64)      6A491E03-3BE7-4545-8E38-83320E0EA880
 48 Linux extended boot            BC13C2FF-59E6-4262-A352-B275FD6F7172
 49 Linux user's home              773f91ef-66d4-49b5-bd83-d683bf40ad16
 50 FreeBSD data                   516E7CB4-6ECF-11D6-8FF8-00022D09712B
 51 FreeBSD boot                   83BD6B9D-7F41-11DC-BE0B-001560B84F0F
 52 FreeBSD swap                   516E7CB5-6ECF-11D6-8FF8-00022D09712B
 53 FreeBSD UFS                    516E7CB6-6ECF-11D6-8FF8-00022D09712B
 54 FreeBSD ZFS                    516E7CBA-6ECF-11D6-8FF8-00022D09712B
 55 FreeBSD Vinum                  516E7CB8-6ECF-11D6-8FF8-00022D09712B
 56 Apple HFS/HFS+                 48465300-0000-11AA-AA11-00306543ECAC
 57 Apple APFS                     7C3457EF-0000-11AA-AA11-00306543ECAC
 58 Apple UFS                      55465300-0000-11AA-AA11-00306543ECAC
 59 Apple RAID                     52414944-0000-11AA-AA11-00306543ECAC
 60 Apple RAID offline             52414944-5F4F-11AA-AA11-00306543ECAC
 61 Apple boot                     426F6F74-0000-11AA-AA11-00306543ECAC
 62 Apple label                    4C616265-6C00-11AA-AA11-00306543ECAC
Partition type or alias (type L to list all): 19
Changed type of partition 'Linux filesystem' to 'Linux swap'.

Command (m for help): p
Disk /dev/xvdb: 2 GiB, 2147483648 bytes, 4194304 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 4CDFABE9-B4CA-9A4B-818F-8DAC60022CBE

Device     Start     End Sectors Size Type
/dev/xvdb1  2048 4194270 4192223   2G Linux swap

Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.

[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]# lsblk
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
xvda    202:0    0   10G  0 disk
├─xvda1 202:1    0    1M  0 part
├─xvda2 202:2    0  200M  0 part /boot/efi
├─xvda3 202:3    0    1G  0 part /boot
└─xvda4 202:4    0  8.8G  0 part /
xvdb    202:16   0    2G  0 disk
└─xvdb1 202:17   0    2G  0 part
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]# mkswap /dev/xvdb1
Setting up swapspace version 1, size = 2 GiB (2146410496 bytes)
no label, UUID=f19ef024-b09c-4c94-8863-243ca69f8877
[root@ansible ~]# swapon /dev/xvdb1
[root@ansible ~]# lsblk
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
xvda    202:0    0   10G  0 disk
├─xvda1 202:1    0    1M  0 part
├─xvda2 202:2    0  200M  0 part /boot/efi
├─xvda3 202:3    0    1G  0 part /boot
└─xvda4 202:4    0  8.8G  0 part /
xvdb    202:16   0    2G  0 disk
└─xvdb1 202:17   0    2G  0 part [SWAP]
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]# dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
Updating Subscription Management repositories.
Unable to read consumer identity

This system is not registered with an entitlement server. You can use "rhc" or "subscription-manager" to register.

Red Hat Enterprise Linux 9 for x86_64 - AppStream from RHUI (RPMs)                                                                                                                                            56 MB/s |  40 MB     00:00
Red Hat Enterprise Linux 9 for x86_64 - BaseOS from RHUI (RPMs)                                                                                                                                               56 MB/s |  31 MB     00:00
Red Hat Enterprise Linux 9 Client Configuration                                                                                                                                                               33 kB/s | 3.2 kB     00:00
epel-release-latest-9.noarch.rpm                                                                                                                                                                             317 kB/s |  18 kB     00:00
Dependencies resolved.
=============================================================================================================================================================================================================================================
 Package                                                     Architecture                                          Version                                                 Repository                                                   Size
=============================================================================================================================================================================================================================================
Installing:
 epel-release                                                noarch                                                9-8.el9                                                 @commandline                                                 18 k

Transaction Summary
=============================================================================================================================================================================================================================================
Install  1 Package

Total size: 18 k
Installed size: 26 k
Is this ok [y/N]: y
Downloading Packages:
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                                                                                                                                     1/1
  Installing       : epel-release-9-8.el9.noarch                                                                                                                                                                                         1/1
  Running scriptlet: epel-release-9-8.el9.noarch                                                                                                                                                                                         1/1
Many EPEL packages require the CodeReady Builder (CRB) repository.
It is recommended that you run /usr/bin/crb enable to enable the CRB repository.

  Verifying        : epel-release-9-8.el9.noarch                                                                                                                                                                                         1/1
Installed products updated.

Installed:
  epel-release-9-8.el9.noarch

Complete!
[root@ansible ~]# yum repolist
Updating Subscription Management repositories.
Unable to read consumer identity

This system is not registered with an entitlement server. You can use "rhc" or "subscription-manager" to register.

repo id                                                                                           repo name
epel                                                                                              Extra Packages for Enterprise Linux 9 - x86_64
epel-cisco-openh264                                                                               Extra Packages for Enterprise Linux 9 openh264 (From Cisco) - x86_64
rhel-9-appstream-rhui-rpms                                                                        Red Hat Enterprise Linux 9 for x86_64 - AppStream from RHUI (RPMs)
rhel-9-baseos-rhui-rpms                                                                           Red Hat Enterprise Linux 9 for x86_64 - BaseOS from RHUI (RPMs)
rhui-client-config-server-9                                                                       Red Hat Enterprise Linux 9 Client Configuration
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]#
[root@ansible ~]# yum install ansible*
Updating Subscription Management repositories.
Unable to read consumer identity

This system is not registered with an entitlement server. You can use "rhc" or "subscription-manager" to register.

Extra Packages for Enterprise Linux 9 - x86_64                                                                                                                                                                37 MB/s |  23 MB     00:00
Extra Packages for Enterprise Linux 9 openh264 (From Cisco) - x86_64                                                                                                                                         3.8 kB/s | 2.5 kB     00:00
Dependencies resolved.
=============================================================================================================================================================================================================================================
 Package                                                                      Architecture                             Version                                            Repository                                                    Size
=============================================================================================================================================================================================================================================
Installing:
 ansible                                                                      noarch                                   1:7.7.0-1.el9                                      epel                                                          34 M
 ansible-collection-ansible-posix                                             noarch                                   1.5.4-1.el9                                        epel                                                         109 k
 ansible-collection-awx-awx                                                   noarch                                   24.6.1-1.el9                                       epel                                                          95 k
 ansible-collection-chocolatey-chocolatey                                     noarch                                   1.4.0-1.el9                                        epel                                                          48 k
 ansible-collection-community-crypto                                          noarch                                   2.15.0-1.el9                                       epel                                                         232 k
 ansible-collection-community-docker                                          noarch                                   3.4.6-1.el9                                        epel                                                         214 k
 ansible-collection-community-general                                         noarch                                   7.5.0-1.el9                                        epel                                                         1.4 M
 ansible-collection-community-libvirt                                         noarch                                   1.2.0-1.el9                                        epel                                                          46 k
 ansible-collection-community-mysql                                           noarch                                   3.5.1-1.el9                                        epel                                                          77 k
 ansible-collection-community-postgresql                                      noarch                                   3.0.0-1.el9                                        epel                                                         121 k
 ansible-collection-community-rabbitmq                                        noarch                                   1.2.3-1.el9                                        epel                                                          56 k
 ansible-collection-containers-podman                                         noarch                                   1.12.0-5.el9                                       epel                                                          97 k
 ansible-collection-mdellweg-filters                                          noarch                                   0.0.3-1.el9                                        epel                                                          26 k
 ansible-collection-microsoft-sql                                             noarch                                   2.2.3-2.el9                                        rhel-9-appstream-rhui-rpms                                   190 k
 ansible-collection-netbox-netbox                                             noarch                                   3.9.0-1.el9                                        epel                                                         572 k
 ansible-collection-pulp-pulp_installer                                       noarch                                   3.22.1-2.el9                                       epel                                                         137 k
 ansible-collection-pulp-pulp_installer-doc                                   noarch                                   3.22.1-2.el9                                       epel                                                         434 k
 ansible-collection-redhat-rhel_mgmt                                          noarch                                   1.1.0-2.el9                                        rhel-9-appstream-rhui-rpms                                    52 k
 ansible-core                                                                 x86_64                                   1:2.14.14-1.el9                                    rhel-9-appstream-rhui-rpms                                   2.6 M
 ansible-freeipa                                                              noarch                                   1.12.1-1.el9                                       rhel-9-appstream-rhui-rpms                                   491 k
 ansible-freeipa-tests                                                        noarch                                   1.12.1-1.el9                                       rhel-9-appstream-rhui-rpms                                   194 k
 ansible-packaging                                                            noarch                                   1-12.el9                                           epel                                                          12 k
 ansible-packaging-tests                                                      noarch                                   1-12.el9                                           epel                                                         8.4 k
 ansible-pcp                                                                  noarch                                   2.3.0-1.el9                                        rhel-9-appstream-rhui-rpms                                   193 k
 ansible-srpm-macros                                                          noarch                                   1-12.el9                                           epel                                                          21 k
 ansible-test                                                                 x86_64                                   1:2.14.14-1.el9                                    rhel-9-appstream-rhui-rpms                                   873 k
Installing dependencies:
 git-core                                                                     x86_64                                   2.43.5-1.el9_4                                     rhel-9-appstream-rhui-rpms                                   4.4 M
 python3-cffi                                                                 x86_64                                   1.14.5-5.el9                                       rhel-9-appstream-rhui-rpms                                   257 k
 python3-cryptography                                                         x86_64                                   36.0.1-4.el9                                       rhel-9-baseos-rhui-rpms                                      1.2 M
 python3-execnet                                                              noarch                                   1.9.0-3.el9                                        epel                                                         333 k
 python3-iniconfig                                                            noarch                                   1.1.1-7.el9                                        rhel-9-appstream-rhui-rpms                                    21 k
 python3-packaging                                                            noarch                                   20.9-5.el9                                         rhel-9-appstream-rhui-rpms                                    81 k
 python3-pluggy                                                               noarch                                   0.13.1-7.el9                                       rhel-9-appstream-rhui-rpms                                    45 k
 python3-ply                                                                  noarch                                   3.11-14.el9                                        rhel-9-appstream-rhui-rpms                                   111 k
 python3-py                                                                   noarch                                   1.10.0-6.el9                                       rhel-9-appstream-rhui-rpms                                   481 k
 python3-pycparser                                                            noarch                                   2.20-6.el9                                         rhel-9-appstream-rhui-rpms                                   139 k
 python3-pyparsing                                                            noarch                                   2.4.7-9.el9                                        rhel-9-baseos-rhui-rpms                                      154 k
 python3-pytest                                                               noarch                                   6.2.2-6.el9                                        rhel-9-appstream-rhui-rpms                                   525 k
 python3-pytest-forked                                                        noarch                                   1.4.0-1.el9                                        epel                                                          17 k
 python3-pytest-mock                                                          noarch                                   3.6.1-1.el9                                        epel                                                          34 k
 python3-pytest-xdist                                                         noarch                                   2.5.0-2.el9                                        epel                                                          74 k
 python3-resolvelib                                                           noarch                                   0.5.4-5.el9                                        rhel-9-appstream-rhui-rpms                                    38 k
 python3-toml                                                                 noarch                                   0.10.2-6.el9                                       rhel-9-appstream-rhui-rpms                                    46 k
 rhel-system-roles                                                            noarch                                   1.23.0-2.21.el9                                    rhel-9-appstream-rhui-rpms                                   3.5 M
 sshpass                                                                      x86_64                                   1.09-4.el9                                         rhel-9-appstream-rhui-rpms                                    30 k

Transaction Summary
=============================================================================================================================================================================================================================================
Install  45 Packages

Total download size: 54 M
Installed size: 453 M
Is this ok [y/N]: y
Downloading Packages:
(1/45): ansible-collection-ansible-posix-1.5.4-1.el9.noarch.rpm                                                                                                                                              811 kB/s | 109 kB     00:00
(2/45): ansible-collection-awx-awx-24.6.1-1.el9.noarch.rpm                                                                                                                                                   534 kB/s |  95 kB     00:00
(3/45): ansible-collection-chocolatey-chocolatey-1.4.0-1.el9.noarch.rpm                                                                                                                                      754 kB/s |  48 kB     00:00
(4/45): ansible-collection-community-crypto-2.15.0-1.el9.noarch.rpm                                                                                                                                          3.0 MB/s | 232 kB     00:00
(5/45): ansible-collection-community-docker-3.4.6-1.el9.noarch.rpm                                                                                                                                           2.3 MB/s | 214 kB     00:00
(6/45): ansible-collection-community-general-7.5.0-1.el9.noarch.rpm                                                                                                                                           15 MB/s | 1.4 MB     00:00
(7/45): ansible-collection-community-libvirt-1.2.0-1.el9.noarch.rpm                                                                                                                                          627 kB/s |  46 kB     00:00
(8/45): ansible-7.7.0-1.el9.noarch.rpm                                                                                                                                                                        63 MB/s |  34 MB     00:00
(9/45): ansible-collection-community-mysql-3.5.1-1.el9.noarch.rpm                                                                                                                                            416 kB/s |  77 kB     00:00
(10/45): ansible-collection-community-postgresql-3.0.0-1.el9.noarch.rpm                                                                                                                                      704 kB/s | 121 kB     00:00
(11/45): ansible-collection-containers-podman-1.12.0-5.el9.noarch.rpm                                                                                                                                        9.4 MB/s |  97 kB     00:00
(12/45): ansible-collection-community-rabbitmq-1.2.3-1.el9.noarch.rpm                                                                                                                                        2.6 MB/s |  56 kB     00:00
(13/45): ansible-collection-mdellweg-filters-0.0.3-1.el9.noarch.rpm                                                                                                                                          1.1 MB/s |  26 kB     00:00
(14/45): ansible-collection-pulp-pulp_installer-3.22.1-2.el9.noarch.rpm                                                                                                                                      8.0 MB/s | 137 kB     00:00
(15/45): ansible-collection-netbox-netbox-3.9.0-1.el9.noarch.rpm                                                                                                                                              16 MB/s | 572 kB     00:00
(16/45): ansible-packaging-1-12.el9.noarch.rpm                                                                                                                                                               674 kB/s |  12 kB     00:00
(17/45): ansible-packaging-tests-1-12.el9.noarch.rpm                                                                                                                                                         562 kB/s | 8.4 kB     00:00
(18/45): ansible-srpm-macros-1-12.el9.noarch.rpm                                                                                                                                                             3.8 MB/s |  21 kB     00:00
(19/45): python3-pytest-forked-1.4.0-1.el9.noarch.rpm                                                                                                                                                        2.0 MB/s |  17 kB     00:00
(20/45): python3-execnet-1.9.0-3.el9.noarch.rpm                                                                                                                                                               19 MB/s | 333 kB     00:00
(21/45): python3-pytest-mock-3.6.1-1.el9.noarch.rpm                                                                                                                                                          4.1 MB/s |  34 kB     00:00
(22/45): ansible-collection-pulp-pulp_installer-doc-3.22.1-2.el9.noarch.rpm                                                                                                                                  7.2 MB/s | 434 kB     00:00
(23/45): python3-pytest-xdist-2.5.0-2.el9.noarch.rpm                                                                                                                                                         6.9 MB/s |  74 kB     00:00
(24/45): python3-resolvelib-0.5.4-5.el9.noarch.rpm                                                                                                                                                           620 kB/s |  38 kB     00:00
(25/45): sshpass-1.09-4.el9.x86_64.rpm                                                                                                                                                                       536 kB/s |  30 kB     00:00
(26/45): python3-cffi-1.14.5-5.el9.x86_64.rpm                                                                                                                                                                3.3 MB/s | 257 kB     00:00
(27/45): python3-pycparser-2.20-6.el9.noarch.rpm                                                                                                                                                             8.8 MB/s | 139 kB     00:00
(28/45): python3-ply-3.11-14.el9.noarch.rpm                                                                                                                                                                  9.1 MB/s | 111 kB     00:00
(29/45): python3-packaging-20.9-5.el9.noarch.rpm                                                                                                                                                             3.1 MB/s |  81 kB     00:00
(30/45): python3-toml-0.10.2-6.el9.noarch.rpm                                                                                                                                                                2.9 MB/s |  46 kB     00:00
(31/45): ansible-collection-redhat-rhel_mgmt-1.1.0-2.el9.noarch.rpm                                                                                                                                          3.2 MB/s |  52 kB     00:00
(32/45): python3-pluggy-0.13.1-7.el9.noarch.rpm                                                                                                                                                              2.0 MB/s |  45 kB     00:00
(33/45): python3-iniconfig-1.1.1-7.el9.noarch.rpm                                                                                                                                                            835 kB/s |  21 kB     00:00
(34/45): python3-py-1.10.0-6.el9.noarch.rpm                                                                                                                                                                  9.4 MB/s | 481 kB     00:00
(35/45): python3-pytest-6.2.2-6.el9.noarch.rpm                                                                                                                                                                12 MB/s | 525 kB     00:00
(36/45): ansible-collection-microsoft-sql-2.2.3-2.el9.noarch.rpm                                                                                                                                             4.1 MB/s | 190 kB     00:00
(37/45): ansible-freeipa-tests-1.12.1-1.el9.noarch.rpm                                                                                                                                                       7.6 MB/s | 194 kB     00:00
(38/45): ansible-freeipa-1.12.1-1.el9.noarch.rpm                                                                                                                                                              12 MB/s | 491 kB     00:00
(39/45): ansible-core-2.14.14-1.el9.x86_64.rpm                                                                                                                                                                36 MB/s | 2.6 MB     00:00
(40/45): ansible-pcp-2.3.0-1.el9.noarch.rpm                                                                                                                                                                  5.1 MB/s | 193 kB     00:00
(41/45): ansible-test-2.14.14-1.el9.x86_64.rpm                                                                                                                                                                20 MB/s | 873 kB     00:00
(42/45): python3-pyparsing-2.4.7-9.el9.noarch.rpm                                                                                                                                                            7.4 MB/s | 154 kB     00:00
(43/45): rhel-system-roles-1.23.0-2.21.el9.noarch.rpm                                                                                                                                                         40 MB/s | 3.5 MB     00:00
(44/45): python3-cryptography-36.0.1-4.el9.x86_64.rpm                                                                                                                                                         17 MB/s | 1.2 MB     00:00
(45/45): git-core-2.43.5-1.el9_4.x86_64.rpm                                                                                                                                                                   32 MB/s | 4.4 MB     00:00
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                                                                                                                                         37 MB/s |  54 MB     00:01
Extra Packages for Enterprise Linux 9 - x86_64                                                                                                                                                               1.3 MB/s | 1.6 kB     00:00
Importing GPG key 0x3228467C:
 Userid     : "Fedora (epel9) <epel@fedoraproject.org>"
 Fingerprint: FF8A D134 4597 106E CE81 3B91 8A38 72BF 3228 467C
 From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-9
Is this ok [y/N]: y
Key imported successfully
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Running scriptlet: rhel-system-roles-1.23.0-2.21.el9.noarch                                                                                                                                                                            1/1
  Running scriptlet: ansible-collection-microsoft-sql-2.2.3-2.el9.noarch                                                                                                                                                                 1/1
  Preparing        :                                                                                                                                                                                                                     1/1
  Installing       : python3-py-1.10.0-6.el9.noarch                                                                                                                                                                                     1/45
  Installing       : python3-pyparsing-2.4.7-9.el9.noarch                                                                                                                                                                               2/45
  Installing       : python3-packaging-20.9-5.el9.noarch                                                                                                                                                                                3/45
  Installing       : git-core-2.43.5-1.el9_4.x86_64                                                                                                                                                                                     4/45
  Installing       : python3-iniconfig-1.1.1-7.el9.noarch                                                                                                                                                                               5/45
  Installing       : python3-pluggy-0.13.1-7.el9.noarch                                                                                                                                                                                 6/45
  Installing       : python3-toml-0.10.2-6.el9.noarch                                                                                                                                                                                   7/45
  Installing       : python3-pytest-6.2.2-6.el9.noarch                                                                                                                                                                                  8/45
  Installing       : python3-pytest-forked-1.4.0-1.el9.noarch                                                                                                                                                                           9/45
  Installing       : python3-pytest-mock-3.6.1-1.el9.noarch                                                                                                                                                                            10/45
  Installing       : python3-ply-3.11-14.el9.noarch                                                                                                                                                                                    11/45
  Installing       : python3-pycparser-2.20-6.el9.noarch                                                                                                                                                                               12/45
  Installing       : python3-cffi-1.14.5-5.el9.x86_64                                                                                                                                                                                  13/45
  Installing       : python3-cryptography-36.0.1-4.el9.x86_64                                                                                                                                                                          14/45
  Installing       : sshpass-1.09-4.el9.x86_64                                                                                                                                                                                         15/45
  Installing       : python3-resolvelib-0.5.4-5.el9.noarch                                                                                                                                                                             16/45
  Installing       : ansible-core-1:2.14.14-1.el9.x86_64                                                                                                                                                                               17/45
  Installing       : ansible-1:7.7.0-1.el9.noarch                                                                                                                                                                                      18/45
  Installing       : rhel-system-roles-1.23.0-2.21.el9.noarch                                                                                                                                                                          19/45
  Installing       : ansible-collection-ansible-posix-1.5.4-1.el9.noarch                                                                                                                                                               20/45
  Installing       : ansible-collection-community-crypto-2.15.0-1.el9.noarch                                                                                                                                                           21/45
  Installing       : ansible-collection-community-general-7.5.0-1.el9.noarch                                                                                                                                                           22/45
  Installing       : ansible-collection-community-postgresql-3.0.0-1.el9.noarch                                                                                                                                                        23/45
  Installing       : ansible-collection-mdellweg-filters-0.0.3-1.el9.noarch                                                                                                                                                            24/45
  Installing       : ansible-freeipa-1.12.1-1.el9.noarch                                                                                                                                                                               25/45
  Installing       : ansible-test-1:2.14.14-1.el9.x86_64                                                                                                                                                                               26/45
  Installing       : python3-execnet-1.9.0-3.el9.noarch                                                                                                                                                                                27/45
  Installing       : python3-pytest-xdist-2.5.0-2.el9.noarch                                                                                                                                                                           28/45
  Installing       : ansible-srpm-macros-1-12.el9.noarch                                                                                                                                                                               29/45
  Installing       : ansible-packaging-1-12.el9.noarch                                                                                                                                                                                 30/45
  Installing       : ansible-packaging-tests-1-12.el9.noarch                                                                                                                                                                           31/45
  Installing       : ansible-freeipa-tests-1.12.1-1.el9.noarch                                                                                                                                                                         32/45
  Installing       : ansible-collection-pulp-pulp_installer-3.22.1-2.el9.noarch                                                                                                                                                        33/45
  Installing       : ansible-collection-microsoft-sql-2.2.3-2.el9.noarch                                                                                                                                                               34/45
  Installing       : ansible-pcp-2.3.0-1.el9.noarch                                                                                                                                                                                    35/45
  Installing       : ansible-collection-awx-awx-24.6.1-1.el9.noarch                                                                                                                                                                    36/45
  Installing       : ansible-collection-chocolatey-chocolatey-1.4.0-1.el9.noarch                                                                                                                                                       37/45
  Installing       : ansible-collection-community-docker-3.4.6-1.el9.noarch                                                                                                                                                            38/45
  Installing       : ansible-collection-community-libvirt-1.2.0-1.el9.noarch                                                                                                                                                           39/45
  Installing       : ansible-collection-community-mysql-3.5.1-1.el9.noarch                                                                                                                                                             40/45
  Installing       : ansible-collection-community-rabbitmq-1.2.3-1.el9.noarch                                                                                                                                                          41/45
  Installing       : ansible-collection-containers-podman-1.12.0-5.el9.noarch                                                                                                                                                          42/45
  Installing       : ansible-collection-netbox-netbox-3.9.0-1.el9.noarch                                                                                                                                                               43/45
  Installing       : ansible-collection-redhat-rhel_mgmt-1.1.0-2.el9.noarch                                                                                                                                                            44/45
  Installing       : ansible-collection-pulp-pulp_installer-doc-3.22.1-2.el9.noarch                                                                                                                                                    45/45
  Running scriptlet: ansible-collection-pulp-pulp_installer-doc-3.22.1-2.el9.noarch                                                                                                                                                    45/45
  Verifying        : ansible-1:7.7.0-1.el9.noarch                                                                                                                                                                                       1/45
  Verifying        : ansible-collection-ansible-posix-1.5.4-1.el9.noarch                                                                                                                                                                2/45
  Verifying        : ansible-collection-awx-awx-24.6.1-1.el9.noarch                                                                                                                                                                     3/45
  Verifying        : ansible-collection-chocolatey-chocolatey-1.4.0-1.el9.noarch                                                                                                                                                        4/45
  Verifying        : ansible-collection-community-crypto-2.15.0-1.el9.noarch                                                                                                                                                            5/45
  Verifying        : ansible-collection-community-docker-3.4.6-1.el9.noarch                                                                                                                                                             6/45
  Verifying        : ansible-collection-community-general-7.5.0-1.el9.noarch                                                                                                                                                            7/45
  Verifying        : ansible-collection-community-libvirt-1.2.0-1.el9.noarch                                                                                                                                                            8/45
  Verifying        : ansible-collection-community-mysql-3.5.1-1.el9.noarch                                                                                                                                                              9/45
  Verifying        : ansible-collection-community-postgresql-3.0.0-1.el9.noarch                                                                                                                                                        10/45
  Verifying        : ansible-collection-community-rabbitmq-1.2.3-1.el9.noarch                                                                                                                                                          11/45
  Verifying        : ansible-collection-containers-podman-1.12.0-5.el9.noarch                                                                                                                                                          12/45
  Verifying        : ansible-collection-mdellweg-filters-0.0.3-1.el9.noarch                                                                                                                                                            13/45
  Verifying        : ansible-collection-netbox-netbox-3.9.0-1.el9.noarch                                                                                                                                                               14/45
  Verifying        : ansible-collection-pulp-pulp_installer-3.22.1-2.el9.noarch                                                                                                                                                        15/45
  Verifying        : ansible-collection-pulp-pulp_installer-doc-3.22.1-2.el9.noarch                                                                                                                                                    16/45
  Verifying        : ansible-packaging-1-12.el9.noarch                                                                                                                                                                                 17/45
  Verifying        : ansible-packaging-tests-1-12.el9.noarch                                                                                                                                                                           18/45
  Verifying        : ansible-srpm-macros-1-12.el9.noarch                                                                                                                                                                               19/45
  Verifying        : python3-execnet-1.9.0-3.el9.noarch                                                                                                                                                                                20/45
  Verifying        : python3-pytest-forked-1.4.0-1.el9.noarch                                                                                                                                                                          21/45
  Verifying        : python3-pytest-mock-3.6.1-1.el9.noarch                                                                                                                                                                            22/45
  Verifying        : python3-pytest-xdist-2.5.0-2.el9.noarch                                                                                                                                                                           23/45
  Verifying        : python3-cffi-1.14.5-5.el9.x86_64                                                                                                                                                                                  24/45
  Verifying        : python3-resolvelib-0.5.4-5.el9.noarch                                                                                                                                                                             25/45
  Verifying        : sshpass-1.09-4.el9.x86_64                                                                                                                                                                                         26/45
  Verifying        : python3-pycparser-2.20-6.el9.noarch                                                                                                                                                                               27/45
  Verifying        : python3-packaging-20.9-5.el9.noarch                                                                                                                                                                               28/45
  Verifying        : python3-ply-3.11-14.el9.noarch                                                                                                                                                                                    29/45
  Verifying        : python3-toml-0.10.2-6.el9.noarch                                                                                                                                                                                  30/45
  Verifying        : ansible-collection-redhat-rhel_mgmt-1.1.0-2.el9.noarch                                                                                                                                                            31/45
  Verifying        : python3-pluggy-0.13.1-7.el9.noarch                                                                                                                                                                                32/45
  Verifying        : python3-iniconfig-1.1.1-7.el9.noarch                                                                                                                                                                              33/45
  Verifying        : python3-py-1.10.0-6.el9.noarch                                                                                                                                                                                    34/45
  Verifying        : python3-pytest-6.2.2-6.el9.noarch                                                                                                                                                                                 35/45
  Verifying        : ansible-collection-microsoft-sql-2.2.3-2.el9.noarch                                                                                                                                                               36/45
  Verifying        : ansible-core-1:2.14.14-1.el9.x86_64                                                                                                                                                                               37/45
  Verifying        : ansible-freeipa-1.12.1-1.el9.noarch                                                                                                                                                                               38/45
  Verifying        : ansible-freeipa-tests-1.12.1-1.el9.noarch                                                                                                                                                                         39/45
  Verifying        : ansible-pcp-2.3.0-1.el9.noarch                                                                                                                                                                                    40/45
  Verifying        : ansible-test-1:2.14.14-1.el9.x86_64                                                                                                                                                                               41/45
  Verifying        : rhel-system-roles-1.23.0-2.21.el9.noarch                                                                                                                                                                          42/45
  Verifying        : git-core-2.43.5-1.el9_4.x86_64                                                                                                                                                                                    43/45
  Verifying        : python3-pyparsing-2.4.7-9.el9.noarch                                                                                                                                                                              44/45
  Verifying        : python3-cryptography-36.0.1-4.el9.x86_64                                                                                                                                                                          45/45
Installed products updated.

Installed:
  ansible-1:7.7.0-1.el9.noarch                                                  ansible-collection-ansible-posix-1.5.4-1.el9.noarch                              ansible-collection-awx-awx-24.6.1-1.el9.noarch
  ansible-collection-chocolatey-chocolatey-1.4.0-1.el9.noarch                   ansible-collection-community-crypto-2.15.0-1.el9.noarch                          ansible-collection-community-docker-3.4.6-1.el9.noarch
  ansible-collection-community-general-7.5.0-1.el9.noarch                       ansible-collection-community-libvirt-1.2.0-1.el9.noarch                          ansible-collection-community-mysql-3.5.1-1.el9.noarch
  ansible-collection-community-postgresql-3.0.0-1.el9.noarch                    ansible-collection-community-rabbitmq-1.2.3-1.el9.noarch                         ansible-collection-containers-podman-1.12.0-5.el9.noarch
  ansible-collection-mdellweg-filters-0.0.3-1.el9.noarch                        ansible-collection-microsoft-sql-2.2.3-2.el9.noarch                              ansible-collection-netbox-netbox-3.9.0-1.el9.noarch
  ansible-collection-pulp-pulp_installer-3.22.1-2.el9.noarch                    ansible-collection-pulp-pulp_installer-doc-3.22.1-2.el9.noarch                   ansible-collection-redhat-rhel_mgmt-1.1.0-2.el9.noarch
  ansible-core-1:2.14.14-1.el9.x86_64                                           ansible-freeipa-1.12.1-1.el9.noarch                                              ansible-freeipa-tests-1.12.1-1.el9.noarch
  ansible-packaging-1-12.el9.noarch                                             ansible-packaging-tests-1-12.el9.noarch                                          ansible-pcp-2.3.0-1.el9.noarch
  ansible-srpm-macros-1-12.el9.noarch                                           ansible-test-1:2.14.14-1.el9.x86_64                                              git-core-2.43.5-1.el9_4.x86_64
  python3-cffi-1.14.5-5.el9.x86_64                                              python3-cryptography-36.0.1-4.el9.x86_64                                         python3-execnet-1.9.0-3.el9.noarch
  python3-iniconfig-1.1.1-7.el9.noarch                                          python3-packaging-20.9-5.el9.noarch                                              python3-pluggy-0.13.1-7.el9.noarch
  python3-ply-3.11-14.el9.noarch                                                python3-py-1.10.0-6.el9.noarch                                                   python3-pycparser-2.20-6.el9.noarch
  python3-pyparsing-2.4.7-9.el9.noarch                                          python3-pytest-6.2.2-6.el9.noarch                                                python3-pytest-forked-1.4.0-1.el9.noarch
  python3-pytest-mock-3.6.1-1.el9.noarch                                        python3-pytest-xdist-2.5.0-2.el9.noarch                                          python3-resolvelib-0.5.4-5.el9.noarch
  python3-toml-0.10.2-6.el9.noarch                                              rhel-system-roles-1.23.0-2.21.el9.noarch                                         sshpass-1.09-4.el9.x86_64

Complete!
[root@ansible ~]#










Swap memory -AWS.txt
Displaying Swap memory -AWS.txt.
