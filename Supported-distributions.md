pkgr and [Packager.io](https://packager.io) supports a large variety of target platforms for your packages.

Unless specified otherwise, packages will only target the x86-64 architecture (i.e. 64 bits Intel/AMD processors only).

## Ubuntu

### Ubuntu 24.04 Noble

* identifier: `ubuntu-24.04`
* init system: systemd

### Ubuntu 22.04 Jammy

* identifier: `ubuntu-22.04`
* init system: systemd

Notes: for ruby apps, Ubuntu 22.04 requires ruby 3.1+, because by default Ubuntu 22.04 ships with libssl3, which is not supported by older ruby versions.

### Ubuntu 20.04 Focal

* identifier: `ubuntu-20.04`
* init system: systemd

### Ubuntu 18.04 Bionic (EOL)

* identifier: `ubuntu-18.04`
* init system: systemd

### Ubuntu 16.04 Xenial (EOL)

* identifier: `ubuntu-16.04`
* init system: systemd

### Ubuntu 14.04 Trusty (EOL)
* identifier: `ubuntu-14.04`
* init system: upstart

### Ubuntu 12.04 Precise (EOL)
* identifier: `ubuntu-12.04`
* init system: upstart

## Debian

### Debian 12 Bookworm

* identifier: `debian-12`
* init system: systemd

### Debian 11 Bullseye

* identifier: `debian-11`
* init system: systemd

### Debian 10 Buster

* identifier: `debian-10`
* init system: systemd

### Debian 9 Stretch (EOL)

* identifier: `debian-9`
* init system: systemd

### Debian 8 Jessie (EOL)

* identifier: `debian-8`
* init system: systemd

### Debian 7 Wheezy (EOL)

* identifier: `debian-7`
* init system: sysvinit

## CentOS / RHEL

### CentOS / RHEL 9.x

* identifier: `centos-9`
* init system: systemd

### CentOS / RHEL 8.x

* identifier: `centos-8`
* init system: systemd

### CentOS / RHEL 7.x

* identifier: `centos-7`
* init system: systemd

### CentOS / RHEL 6.x (EOL)
* identifier: `centos-6`
* init system: upstart

## SuSE Linux Enterprise

### Suse Linux Enterprise Server 15
* identifier: `sles-15`
* init system: systemd

### Suse Linux Enterprise Server 12
* identifier: `sles-12`
* init system: sysvinit

### Suse Linux Enterprise Server 11 (EOL)

* identifier: `sles-11`
* init system: sysvinit

Distributions that have reached End of life (EOL) are still available on the platform, but they don’t get any official support and may or may not compile your applications properly.

A dedicated support plan is available in case you still require ongoing support for one or more EOL distributions. Please contact <support@packager.io> if interested.