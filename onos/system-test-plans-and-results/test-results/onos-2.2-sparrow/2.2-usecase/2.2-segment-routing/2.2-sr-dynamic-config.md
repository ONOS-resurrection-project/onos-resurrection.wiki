# 2.2-SR Dynamic Config

SRDynamicConf at 31 Aug 2021 14:40:40![SRDynamicConf](https://jenkins.onosproject.org/view/QA/job/postjob-Fabric3/lastSuccessfulBuild/artifact/SRDynamicConf_onos-2.2_20-builds_graph.jpg)
> commit 90613fc8b563f96866f390f3c47f857c79344972 (HEAD -] onos-2.2, origin/onos-2.2)  
> Author: Jian Li [pyguni@gmail.com]  
> AuthorDate: Thu Aug 26 22:04:08 2021 +0900  
> Commit: Jian Li [pyguni@gmail.com]  
> CommitDate: Thu Aug 26 22:20:33 2021 +0900  
>   
> Fix: use k8s API config IP address as the controller's IP

### Case 13: Changing port configuration from untagged 10 to tagged 10, with 2x2 leaf-spine topology and 3 ONOS instances - FAIL

* 13.1 Constructing test variables - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.2 Apply cell to environment - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.3 Uninstalling Atomix - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.4 Uninstalling ONOS package - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.5 Creating ONOS package - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.6 Installing Atomix - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.7 Installing ONOS package - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.8 Set up ONOS secure SSH - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.9 Checking ONOS service - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.10 Starting ONOS CLI sessions - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.11 Checking ONOS nodes - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.12 Checking ONOS applications - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.13 Set logging levels - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.14 Set ONOS configurations - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.15 Starting Mininet Topology - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.16 Check whether the flow count is >= 104 - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.17 Check whether all flow status are ADDED - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.18 Verify full connectivity for [u'h1', u'h2', u'h3', u'h4'] with tag CASE13\_Before - FAIL ![(error)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/error.svg)

+ IP connectivity failed

* 13.19 Check whether the flow count of device of:0000000000000001 >= than 52 - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.20 Check whether the flow count of device of:0000000000000002 >= than 52 - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.21 Check whether the flow count is >= 104 - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.22 Check whether all flow status are ADDED - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.23 Verify full connectivity for [u'h1', u'h2', u'h3', u'h4'] with tag CASE13\_After - FAIL ![(error)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/error.svg)

+ IP connectivity failed

* 13.24 Stopping Mininet - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)
* 13.25 Copying karaf logs - PASS ![(tick)](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/check.svg)

### Case 23: Changing port configuration from untagged 10 to tagged 20 and native 10, with 2x2 leaf-spine topology and 3 ONOS instances - FAIL
