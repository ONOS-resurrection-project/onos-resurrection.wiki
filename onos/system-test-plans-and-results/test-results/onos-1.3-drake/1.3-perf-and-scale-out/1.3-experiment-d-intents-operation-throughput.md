# 1.3-Experiment D - Intents Operation Throughput

Test Env:

* Server: Dual XeonE5-2670 v2 2.5GHz; 64GB DDR3; 512GB SSD
* 1Gbps NIC
* JAVA\_OPTS="${JAVA\_OPTS:--Xms8G -Xmx8G}"
* Note: Current testing has "cfg set org.onosproject.store.flow.impl.NewDistributedFlowRuleStore backupEnabled true".

![](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/unknown-macro-5.png)

![Bar chart for Intent Event Throughput events/second with Neighbors = 0 showing Throughput (events/s) by Neighbor = 0](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/chart17246398665772614754.png)![Bar chart for Intent Event Throughput events/second with Neighbors = all showing Throughput (events/s) by Neighbor = all](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/chart17942189820817530081.png)
