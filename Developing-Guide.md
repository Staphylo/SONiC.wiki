# Development Guide

## Workflow

All SONiC source code repositories follow a similar branching paradigm, as described in detail below.

 - Master: This branch is always intended to be stable. Pull requests to master are expected to come from finished features branches which have been shown to implement and pass all defined tests.
 - Release: Official builds of the repository are based off this branch. Only bug fixes will be accepted.
 - Feature: Feature branches are where development occurs prior to submitting a pull request to master. Feature branches should not be created on the main repository, but rather on forked copies of the project repository. Forked repositories should periodically (weekly) rebase onto master.

We're following basic GitHub Flow. If you have no idea what we're talking about, check out [GitHub's official guide](https://guides.github.com/introduction/flow/). Note that merges are only performed by the repository maintainer.

## New Features

If you are a developer who plans to develop new features for SONiC, you need to follow [[ Design Guidelines ]] to first write a design spec. Here are some examples:
  * [Port Breakout and Speed](https://github.com/Azure/SONiC/wiki/Port-Breakout-and-Speed-Requirements)
  * [[ MMU Allocation ]]
  * [[ PFC Watchdog Design]]
  * [[ LogAnalyzer ]]
  * [[ SONiC to SONiC update ]]
  * [[ ECMP and LAG Hash Seed ]]
  * [[ Enable ECN on lossless queues ]]
  * [ECMP Convergence Acceleration](https://github.com/Azure/SONiC/blob/gh-pages/doc/sonic-ecmp-acceleration.docx)
  * [TACACS](https://github.com/Azure/SONiC/blob/gh-pages/doc/AAA_with_SONiC_v2.docx)
  * [Vlan Trunk](https://github.com/Azure/SONiC/blob/gh-pages/doc/VLAN%20trunk%20in%20SONiC_v0.5.docx)
  * [LACP Fallback](https://github.com/Azure/SONiC/blob/gh-pages/doc/LACP%20Fallback%20Feature%20for%20SONiC_v0.5.md)
  * [IPv6 ACL](https://github.com/Azure/SONiC/blob/gh-pages/doc/ACL-enhancements-on-SONIC.docx)
  * [Critical Resource Monitoring](https://github.com/Azure/SONiC/blob/gh-pages/doc/CRM_requirements.md)
  * [[Upgrade SONiC to Debian 9]]
  * [Sensor and Transceiver Info Monitoring Requirement](https://github.com/Azure/SONiC/blob/gh-pages/doc/OIDsforSensorandTransciver.MD)

## New Tests

Here are some examples
  * [[ ACL Test Plan ]]
  * [[ DHCP Relay Agent Test Plan ]]
  * [[ Everflow Test Plan ]]
  * [[ FIB Scale Test Plan ]]
  * [[ IPv4 Decapsulation Test ]]
  * [[ LAG Feature Test Suite ]]
  * [[ VLAN Feature Test Suite ]]

## HOWTO

We also have some HOWTO guide for some debugging tips:

  * [[ HOWTO Compile and Run SAI Server Docker ]]
  * [[ HOWTO Reset syncd Docker ]]
  * [[ HOWTO Write a PTF Test ]]
  * [[ Using swssconfig to apply configuration ]]
  * [[ How to Deploy SONiC ]]
  * [[ How to Use SAI Player ]]