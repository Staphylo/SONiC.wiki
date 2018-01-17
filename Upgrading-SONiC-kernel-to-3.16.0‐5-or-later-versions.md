# Motivation

Meltdown is a hardware vulnerability affecting Intel x86 microprocessors and some ARM-based microprocessors. It allows a rogue process to read any kernel memory, even when it is not authorized to do so. Meltdown affects a wide range of systems. At the time of disclosure, this included all devices running any but the most recent and patched versions of iOS, Linux, macOS, or Windows.

Debian has addressed one of the three known Meltdown attack vectors, CVE-2017-5754 for Linux kernel 3.16.0-5. As for the other two, CVE-2017-5715 and CVE-2017-5753, Debian is still open for attack. Check the [latest status](https://security-tracker.debian.org/tracker/source-package/linux).

SONiC is currently based on Debian Linux kernel 3.16.0-4 and has this vulnerability. To make SONiC switches secure in large scale cloud service, we should take prompt action to upgrade its kernel to latest kernel version and keep following possible future version for security kernel patches.

# Approach

SONiC uses Debian Linux kernel 3.16.0-4 for both base image and containers. There are several steps
to upgrade SONiC to Linux kernel 3.16.0-5.

1. Upgrade base image to Linux kernel 3.16.0-5
 
   Since all docker containers in the same SONiC switch shares the unique host Linux kernel, we should first upgrade base image kernel.

2. Upgrade platform drivers to Linux kernel 3.16.0-5

3. Upgrade platform SDK/SAI to Linux kernel 3.16.0-5

# Progress

What has been done so far

- Build Debian Linux kernel 3.16.0-5
- Build a base image with Linux kernel 3.16.0-5
- Test the basic Linux operation with the base image on Mellanox platform
- Build several platform independent kernel modules with Linux kernel 3.16.0-5

## Source code and Image

- new SONiC branch is at [here](https://github.com/qiluo-msft/sonic-buildimage/tree/qiluo/linux-image-3.16.0-5).
- new SONiC image is at the 'Details' links in pull request checks [here](https://github.com/Azure/sonic-buildimage/pull/1294).

## Limitation

- None of platform drivers/SDK/SAI has been ported to 3.16.0-5.

# Timeline

- Target finish within one month after Debian releases security patch
  - CVE-2017-5754 releases on Jan 8, 2018
  - To be updated for future fixes

# Development model

- Pull request against the new SONiC branch before it is merged into Azure:master
- The branches will be periodically (1~2 weeks) or on-demand rebased to Azure:master to sync with latest development.

# Call for Action

- Porting ASIC drivers/SDK/SAI to Linux kernel 3.16.0-5
  - ASIC vendors please submit PR against the [personal branch](https://github.com/qiluo-msft/sonic-buildimage/tree/qiluo/linux-image-3.16.0-5)
  - Microsoft will review and merge to the personal branch
  - ASIC vendors please wait the pull request build ready on [webpage](https://github.com/Azure/sonic-buildimage/pull/1294)
  - ASIC vendors please fetch the new image at the 'Details' links in pull request checks [here](https://github.com/Azure/sonic-buildimage/pull/1294).
  - ASIC vendors please test the new image
  - Microsoft will merge the personal branch to Azure:master

- Porting other platform drivers to Linux kernel 3.16.0-5
  - Platform vendors please submit PR against the [personal branch](https://github.com/qiluo-msft/sonic-buildimage/tree/qiluo/linux-image-3.16.0-5)
  - Microsoft will review and merge to Azure:master
  - Platform vendors please wait the pull request build ready on [webpage](https://github.com/Azure/sonic-buildimage/pull/1294)
  - Platform vendors please fetch the new image at the 'Details' links in pull request checks [here](https://github.com/Azure/sonic-buildimage/pull/1294).
  - Platform vendors please test the new image
  - Microsoft will merge the personal branch to Azure:master
