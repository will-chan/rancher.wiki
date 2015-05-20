# Kubernetes

## Installing Kubernetes on Rancher
The following are the steps to install Kubernetes on Rancher using Rancher's managed network to allow container-to-container and host-to-container access across hosts.  The installation can be done via Rancher container creation, Rancher service creation, or native docker run commands.

## Setup
Assumptions:
- Rancher Server is setup (v0.21.0 or later).  Currently, the host network support for docker has not been merged so running the following steps through Rancher will not work.  Only native docker run commands will work.  
- 2 or more compute nodes for k8s master and minions.
- Instructions are based on Ubuntu.  If you are using something else, the syntax may change.

In the following setup, we will follow instructions very similar to what is described here https://github.com/GoogleCloudPlatform/kubernetes/blob/master/docs/getting-started-guides/docker-multinode.md except we will replace flannel with Rancher networking.

### Master Node Setup:
To incorporate Rancher networking, you will need to modify the docker daemon, specifically the docker0 interface to allocate a set of container IP that is within the larger Rancher network subnet (10.42.0.0/16 by default).  As long as an IP is within this subnet, Rancher will recognize this and automatically setup the IPSec tunnels and iptables rules required for container-to-container and host-to-container access across hosts.

Step 1: Reconfigure Docker networking for Rancher.





