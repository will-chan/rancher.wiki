# Kubernetes

## Installing Kubernetes on Rancher
The following are the steps to install Kubernetes on Rancher using Rancher's managed network to allow container-to-container and host-to-container access across hosts.  The installation can be done using native docker run commands, and can be done via Rancher container create or service create when a few more fixes have been added in.  See below.

## Setup
Assumptions:
- Rancher Server is setup (v0.21.0 or later).  Currently, the host network support for docker has not been merged so running the following steps through Rancher will not work.  Only native docker run commands will work.  
- 2 or more compute nodes for k8s master and minions.
- Instructions are based on Ubuntu.  If you are using something else, the syntax may change.

In the following setup, we will follow instructions very similar to what is described here https://github.com/GoogleCloudPlatform/kubernetes/blob/master/docs/getting-started-guides/docker-multinode.md except we will replace flannel with Rancher networking.

### Master Node Setup:
To incorporate Rancher networking, you will need to modify the Docker daemon, specifically the docker0 interface to allocate a set of container IPs that is within the larger Rancher network subnet (10.42.0.0/16 by default).  As long as an container IP is within this subnet, Rancher will recognize this and automatically setup the IPSec tunnels and iptables rules required for container-to-container and host-to-container access across hosts.

**Step 1: Reconfigure Docker networking for Rancher.**

    vi /etc/default/docker

Add the following, for example, to tell Docker to allocate an IP from the 10.42.1.1/24 subnet to a container. 

    DOCKER_OPTS="--bip=10.42.1.1/24"

Since Docker already creates the docker0 bridge by default, you will need to remove it along with POSTROUTING iptables so Docker can re-create them with the new ip allocation range that has been configured.

Execute the following to re-configure Docker:

You may need to install the `bridge-utils` package for the `brctl` binary.  Skip the first step if you already have it.

    sudo apt-get install bridge-utils

    sudo service docker stop
    sudo /sbin/ifconfig docker0 down
    sudo brctl delbr docker0
    sudo iptables -t nat -F POSTROUTING
    sudo service docker start

To make sure the bridge is correctly configured, execute the following:

    ip addr show

You should see something like this:

    docker0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default 
    link/ether 56:84:7a:fe:97:99 brd ff:ff:ff:ff:ff:ff
    inet 10.42.1.1/24 scope global docker0
       valid_lft forever preferred_lft forever

To make sure the iptables have correctly configured, execute the following:

    sudo iptables -t nat -L -n

You should see something like this:

    Chain POSTROUTING (policy ACCEPT)
    target     prot opt source               destination         
    CATTLE_POSTROUTING  all  --  0.0.0.0/0            0.0.0.0/0           
    MASQUERADE  all  --  10.42.1.0/24         0.0.0.0/0

**Step 2: Install etcd for Kubernetes**

Kubernetes requires etcd for the k8s api server to use.  
Run:

    docker run --net=host -d gcr.io/google_containers/etcd:2.0.9 /usr/local/bin/etcd --addr=127.0.0.1:4001 --bind-addr=0.0.0.0:4001 --data-dir=/var/etcd/data

**Step 3: Install the k8s apiserver, scheduler, controller-manager, and kubelet.**

We use the Kubernete supported Hypercube distro which includes all the above services and will launch them all for you.

Run:
    
    sudo docker run --net=host -d -v /var/run/docker.sock:/var/run/docker.sock  gcr.io/google_containers/hyperkube:v0.17.0 /hyperkube kubelet --api_servers=http://localhost:8080 --v=2 --address=0.0.0.0 --enable_server --hostname_override=127.0.0.1 --config=/etc/kubernetes/manifests-multi

**Step 4: Install the master proxy service.**

Run:
    
    docker run -d --net=host --privileged gcr.io/google_containers/hyperkube:v0.17.0 /hyperkube proxy --master=http://127.0.0.1:8080 --v=2

If you have successfully installed the services, a `docker ps` should look something like this:

    CONTAINER ID        IMAGE                                        COMMAND                CREATED             STATUS              PORTS                                          NAMES                 
    2058f0664deb        gcr.io/google_containers/pause:0.8.0         "/pause"               24 hours ago        Up 24 hours                                                        k8s_POD.ef28e851_nginx-7qrwm_default_f00771f1-fe7c-11e4-bbfa-04015184dd01_f512bead                       
    5d9b1d5475fe        gcr.io/google_containers/hyperkube:v0.17.0   "/hyperkube proxy --   25 hours ago        Up 25 hours                                                        e1d2cf0b-4a46-4374-a382-bf9b05735abd                                                                     
    61442f2c151f        gcr.io/google_containers/hyperkube:v0.17.0   "/hyperkube controll   25 hours ago        Up 25 hours                                                        k8s_controller-manager.33f83d43_k8s-master-127.0.0.1_default_5be54b3db414e705321dcb3869fcc859_cf40768d   
    694baed84af9        gcr.io/google_containers/hyperkube:v0.17.0   "/hyperkube schedule   25 hours ago        Up 25 hours                                                        k8s_scheduler.509f29c9_k8s-master-127.0.0.1_default_5be54b3db414e705321dcb3869fcc859_53dc5e38            
    411c98e11f23        gcr.io/google_containers/hyperkube:v0.17.0   "/hyperkube apiserve   25 hours ago        Up 25 hours                                                        k8s_apiserver.7605448f_k8s-master-127.0.0.1_default_5be54b3db414e705321dcb3869fcc859_bbfb8477            
    7ecd39018bc5        gcr.io/google_containers/hyperkube:v0.17.0   "/hyperkube kubelet    25 hours ago        Up 25 hours                                                        dd96c9b0-f1f0-44d3-8b54-5407e7983700                                                                     
    a27ba54637fb        gcr.io/google_containers/etcd:2.0.9          "/usr/local/bin/etcd   25 hours ago        Up 25 hours                                                        57f923c3-bfd5-48f9-bfb0-01d0e8696f0d     

**Step 5: Test it!**

At this point, you should have a functioning one node cluster.  To test it out, you can download the kubectl binaries ([OS X](http://storage.googleapis.com/kubernetes-release/release/v0.17.0/bin/darwin/amd64/kubectl)) ([linux](http://storage.googleapis.com/kubernetes-release/release/v0.17.0/bin/linux/amd64/kubectl))

Let's assume going forward, the master node ip is ${MASTER_IP}

To list your nodes:
    
    ./kubectl -s "http://${MASTER_IP}:8080" get nodes

You should see:
    
    NAME            LABELS    STATUS
    127.0.0.1       <none>    Ready

### Minion Node Setup:
Now, let's add a minion to this setup.

**Step 1: Reconfigure Docker networking for Rancher.**

Follow the same directions as above to setup the Docker daemon.  However, make sure your IP allocation space is different so we do not hit an IP conflict.  For example, use `--bips=10.42.2.1/24`.

**Step 2: Install the minion kubelet**

This should be very similar to setting up the Hypercube distro for master except we point it to the `${MASTER_IP}` API server.  We will also refer to the minion IP as `${NODE_IP}`.  Make sure you replace the variables below with the correct host IPs.

    sudo docker run --net=host -d -v /var/run/docker.sock:/var/run/docker.sock  gcr.io/google_containers/hyperkube:v0.17.0 /hyperkube kubelet --api_servers=http://${MASTER_IP}:8080 --v=2 --address=0.0.0.0 --enable_server --hostname_override=${NODE_IP}

**Step 3: Install the minion proxy**

Again, make sure you replace the following command with the right host IP.

    sudo docker run -d --net=host --privileged gcr.io/google_containers/hyperkube:v0.17.0 /hyperkube proxy --master=http://${MASTER_IP}:8080 --v=2

If you have successfully installed the services, a `docker ps` should look something like this:

    CONTAINER ID        IMAGE                                        COMMAND                CREATED             STATUS              PORTS                                          NAMES      
    16240b5a5ca1        gcr.io/google_containers/hyperkube:v0.17.0   "/hyperkube proxy --   25 hours ago        Up 25 hours                                                        52507ae1-9566-45ce-8a94-5b42bc98c730                                                   
    d14c662625e1        gcr.io/google_containers/hyperkube:v0.17.0   "/hyperkube kubelet    25 hours ago        Up 25 hours                                                        8a0aa857-eb6f-4ec7-891e-ad8b221abd8c

**Step 4: Add the node to your k8s cluster**

On the machine where you have installed kubectl, create a file named `node.yaml` and add the following content:

    apiVersion: v1beta3
    kind: Node
    metadata:
      name: ${NODE_IP}
    spec:
      externalID: ${NODE_IP}
    status:
      # Fill in appropriate values below
      capacity:
        cpu: "1"
        memory: 3Gi

Now add it to cluster by running:

    ./kubectl -s "http://${MASTER_IP}:8080" create -f node.yaml

Now, let's list the nodes:

    ./kubectl -s "http://${MASTER_IP}:8080" get nodes

You should see:

    NAME            LABELS    STATUS
    127.0.0.1       <none>    Ready
    ${NODE_IP}      <none>    Ready

### Adding a simple service

Let's add a simple nginx container.  The following command will create 2 pods, each running a single nginx container and a replication controller with a scale of 2.

    kubectl -s "http://{MASTER_IP}:8080" run-container nginx --image=nginx --port=80 --replicas=2

Now, let's expose it as a service:

    kubectl -s "http://{MASTER_IP}:8080" expose rc nginx --port=80

It should return:

    NAME      LABELS    SELECTOR              IP          PORT(S)
    nginx     <none>    run-container=nginx   ${SERVICE_IP}   80/TCP

You can now hit the ${SERVICE_IP} from either host (master or minion):

    curl ${SERVICE_IP}

### Configure Rancher LB to the service IP.

Unfortunately, that ${SERVICE_IP} is not accessible to anywhere other than the host or containers within the host.  To make it accessible outside, we can leverage Rancher's LB to do so.  To do that, log into your Rancher UI and do the following:

- Go to Balancing->Balancers
- Select "Add Load Balancer"
- Choose a "Name"
- Select any host
- Under "Targets", select "Add External IP Address"
- Enter ${SERVICE_IP}
- Under "Listeners", add 80/HTTP for "Source" and 80/HTTP for "Target"
- Click "Create"
- Once completed, you will be able to hit the LB IP from a browser to see the ngnix demo!

## Features

As you probably noticed, a lot of this is manual and requires many steps to manage this.  The following are features/ideas/fixes that we should implement to make this end-to-end experience good.

### Features

- Add ability to specify your own custom CIDR block for your managed network per project.  It's currently hardcoded to 10.42.0.0/16.
- Add ability for users to allocate/reserve a subnet of the main CIDR block for use on configuration per host.
- Add ability (the Rancher agent?) to automatically query and reserve a subnet, configure Docker, and restart it.  I know this can be easily done with RancherOS given we have a system-docker to do this.  This would also solve our single IP per container problem and allows us to better support native docker apps that uses docker inspect to find the container IP.
- Add List View for containers.  Unfortunately, with a native docker experience, the only way I can really tell what a container is running is via the image name + cmd.  Neither is shown in our "Host View" so it forces me to click into each container to figure out what is really running on that host.
- Somehow integrate with k8s API server so we can figure out what the portal/service IP are.  Right now, I have to kubectl get services to find the IP, and then add it to our LB.
- Create a Rancher Compose with the following:
  * Sidekick a k8s-master(hypercube) and k8s-master-proxy and have it launch on a host with label: host=k8smaster
  * Sidekick a k8s-minion(hypercube) and k8x-minion-proxy and have it launched on hosts with label: host=k8sminion
    * Apply the "Global" option to this so that every new host that gets labeled with "host=k8sminion", Rancher will automatically launch a minion and proxy on it.
- Create a Rancher UI on top of k8s API?  The current k8s UI is very limited.
- Need a way to add order to launching of services as some services require other services to be launched first.  For example, Kubernetes minions needs the master node IP before starting.
- Need a way to create variables within Compose so they can be replaced with valid values.  For example, the current Compose template for k8s is hardcoded with server IPs.  That means, it cannot be re-useable if the service IP changes.

### Bug Fixes

- Fix native docker interface to account for IP changes upon a container restart.  This may not affect k8s but the Rancher will not reflect the true IP of the container. [WIP]
- Add docker networking support (--net=host, etc).  Without this, you won't be able to use Rancher create commands or Rancher Services to launch k8s. [WIP]