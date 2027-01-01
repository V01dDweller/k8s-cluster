# k8s-cluster

This project was created to learn more about Kubernetes. Follow the instructions below to:

1. Create 3x Ubuntu 26.04 (Jammy) virtual machines
1. ~~Install `kubeadmin` on the host~~ (commented for now)
1. Install `containerd` on each node
1. Configure one virtual machine as the control plane
1. Configure the remaining two virtual machines as workers
1. Install a CNI plugin (Flannel)
1. Install the MetalLB load balancer
1. Install the Traefik ingress controller
1. Create a test deployment with service and  ingress

A Vagrantfile is provided to automate creating the virtual machines, and an Ansible playbook is provided to do everything else.

Based on [Kubernetes Official Documentation](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)

## Contents

* [To Do](#to-do)
* [Files](#files)
* [References](#references)
* [Requirements](#requirements)
* [Usage](#usage)

________________________________________________________________________

## To Do

* Switch from Flannel to Calico CNI plugin
* Break up the long plays into roles
* Move hard-coded versions to `group_vars/all.yml`
* Move SSL certificates to `group_vars/all.yml`
* Replace the hard-coded `example.com` domain with a variable in `group_vars/all.yml`
* Improve idempotence (especially with disabling swap)
* Iterate towards production readiness (e.g. add monitoring, logging, security, etc.)

________________________________________________________________________

## Files

```
├── .gitignore
├── README.md                # You are here
├── Vagrantfile
├── ansible.cfg
├── bootstrap.sh             # Bootstrap script for Vagrant
├── files
│   ├── example.com.crt
│   └── example.com.key
├── hosts
│   ├── adhoc
│   │   ├── group_vars
│   │   │   └── all.yml
│   │   └── hosts
│   ├── parallels            # Ansible inventory for Parallels provider
│   │   ├── group_vars
│   │   │   └── all.yml
│   │   └── hosts
│   └── virtualbox           # Ansible inventory for VirtualBox provider
│       ├── group_vars
│       │   └── all.yml
│       └── hosts
├── k8s_install.yml          # Ansible playbook to create Kubernetes cluster
├── roles
│   ├── containerd_install
│   │   ├── README.md
│   │   ├── handlers
│   │   │   └── main.yml
│   │   ├── meta
│   │   │   └── main.yml
│   │   └── tasks
│   │       └── main.yml
│   ├── docker_install
│   │   ├── files
│   │   │   └── daemon.json
│   │   ├── handlers
│   │   │   └── main.yml
│   │   └── tasks
│   │       ├── main.yml
│   │       └── ubuntu22.yml
│   ├── hosts_update
│   │   ├── tasks
│   │   │   └── main.yml
│   │   └── templates
│   │       └── hosts.j2
│   └── ipv6_disable
│       ├── files
│       │   └── grub
│       ├── handlers
│       │   └── main.yml
│       ├── meta
│       │   └── main.yml
│       └── tasks
│           ├── main.yml
│           ├── ubuntu22.yml
│           ├── ubuntu24.yml
│           └── ubuntu26.yml
└── vagrant_update.sh        # Script to copy .vagrant dir to WSL2 instance
```

## References

* [How to Install Kubernetes Cluster on Ubuntu 26.04](https://www.linuxtechi.com/install-kubernetes-on-ubuntu-22-04/)
* [How to Install Kubernetes on Ubuntu 20.04](https://phoenixnap.com/kb/install-kubernetes-on-ubuntu)

## Requirements

- VirtualBox (Windows, Linux)
- Parallels (MacOS)
- Vagrant
- Ansible (Windows users, use a WSL2 instance with Ansible installed)

## Usage

### 1. Clone the project

#### MacOS/Linux

1. Open a terminal and clone the project
2. CD into the project directory

#### Windows

Vagrant and Ansible with Windows and WSL [is a hassle](https://developer.hashicorp.com/vagrant/docs/other/wsl). A simpler workaround is to clone the project **twice**. First in a PowerShell, then once more in a WSL2 instance. PowerShell should be used to run any `vagrant` commands including `vagrant up` and `vagrant destroy`. Meanwhile, since Ansible lacks Windows support, the `k8s_install.yml` playbook must be run in a WSL2 instance.

1. In a PowerShell, clone this project to the Desktop or the directory of your choice, e.g.:

```
PS C:\Users\V01dDweller> cd .\projects\
PS C:\Users\V01dDweller\projects> git clone https://github.com/V01dDweller/k8s-cluster.git
```

2. In a WSL2 instance, clone the project again to the WSL **file system**, e.g.:

```sh
$ cd ~/projects
$ git clone https://github.com/V01dDweller/k8s-cluster.git
$ cd k8s-cluster
```

While WSL2 and Windows can access each other's file systems, Ansible will not work properly if the project is cloned to the Windows file system. Ansible must be run from a WSL2 instance and the project must be cloned to the WSL2 file system. Meanwhile, Vagrant must be run from PowerShell and the project must be cloned to the Windows file system.

### 2. Create the Virtual Machines

#### MacOS

```sh
$ vagrant up --provider=parallels
```

#### Linux

```sh
$ vagrant up --provider=virtualbox
```

#### Windows

**NOTE:** Use PowerShell to run vagrant commands. Vagrant will not work in WSL2.


```
Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.
PS C:\Users\V01dDweller> cd .\projects\k8s-cluster\
PS C:\Users\V01dDweller\projects\k8s-cluster> vagrant up --provider=virtualbox
```

### 3. Run the Ansible playbook

#### MacOS/Linux


```sh
cd ~/projects
ansible-playbook -i hosts/parallels k8s_install.yml`
cd k8s-cluster
```

#### Windows/WSL

1. Switch to the WSL2 instance where the project was cloned, and cd to the project directory.

1. Review the `vagrant_update.sh` script to ensure the project paths are correct

1. Run `./vagrant_update.sh`  to copy the `.vagrant` directory created by step 1. The `.vagrant` directory contains ssh keys for each virtual machine. Ansible defaults to ssh connections and will use these keys. **Do no skip this step!**

1. Finally, run the playbook

```sh
ansible-playbook k8s_install.yml
```

<details>
<summary>Sample output: Vagrant</summary>

```
PS C:\Users\V01dDweller\projects\k8s-project> vagrant up
Bringing machine 'k8s-master' up with 'virtualbox' provider...
Bringing machine 'k8s-node-1' up with 'virtualbox' provider...
Bringing machine 'k8s-node-2' up with 'virtualbox' provider...
==> k8s-master: Importing base box 'ubuntu/jammy64'...
==> k8s-master: Matching MAC address for NAT networking...
==> k8s-master: Checking if box 'ubuntu/jammy64' version '20240319.0.0' is up to date...
==> k8s-master: Setting the name of the VM: k8s-project_k8s-master_1717332532832_98069
==> k8s-master: Clearing any previously set network interfaces...
==> k8s-master: Preparing network interfaces based on configuration...
    k8s-master: Adapter 1: nat
    k8s-master: Adapter 2: hostonly
==> k8s-master: Forwarding ports...
    k8s-master: 22 (guest) => 2222 (host) (adapter 1)
==> k8s-master: Running 'pre-boot' VM customizations...
==> k8s-master: Booting VM...
==> k8s-master: Waiting for machine to boot. This may take a few minutes...
    k8s-master: SSH address: 127.0.0.1:2222
    k8s-master: SSH username: vagrant
    k8s-master: SSH auth method: private key
    k8s-master: Warning: Connection reset. Retrying...
    k8s-master: Warning: Connection aborted. Retrying...
    k8s-master:
    k8s-master: Vagrant insecure key detected. Vagrant will automatically replace
    k8s-master: this with a newly generated keypair for better security.
    k8s-master:
    k8s-master: Inserting generated public key within guest...
==> k8s-master: Machine booted and ready!
==> k8s-master: Checking for guest additions in VM...
    k8s-master: The guest additions on this VM do not match the installed version of
    k8s-master: VirtualBox! In most cases this is fine, but in rare cases it can
    k8s-master: prevent things such as shared folders from working properly. If you see
    k8s-master: shared folder errors, please make sure the guest additions within the
    k8s-master: virtual machine match the version of VirtualBox you have installed on
    k8s-master: your host and reload your VM.
    k8s-master:
    k8s-master: Guest Additions Version: 6.0.0 r127566
    k8s-master: VirtualBox Version: 7.0
==> k8s-master: Setting hostname...
==> k8s-master: Configuring and enabling network interfaces...
==> k8s-master: Mounting shared folders...
    k8s-master: /vagrant => C:/Users/V01dDweller/projects/k8s-project
==> k8s-node-1: Importing base box 'ubuntu/jammy64'...
==> k8s-node-1: Matching MAC address for NAT networking...
==> k8s-node-1: Checking if box 'ubuntu/jammy64' version '20240319.0.0' is up to date...
==> k8s-node-1: Setting the name of the VM: k8s-project_k8s-node-1_1717332588859_8420
==> k8s-node-1: Fixed port collision for 22 => 2222. Now on port 2200.
==> k8s-node-1: Clearing any previously set network interfaces...
==> k8s-node-1: Preparing network interfaces based on configuration...
    k8s-node-1: Adapter 1: nat
    k8s-node-1: Adapter 2: hostonly
==> k8s-node-1: Forwarding ports...
    k8s-node-1: 22 (guest) => 2200 (host) (adapter 1)
==> k8s-node-1: Running 'pre-boot' VM customizations...
==> k8s-node-1: Booting VM...
==> k8s-node-1: Waiting for machine to boot. This may take a few minutes...
    k8s-node-1: SSH address: 127.0.0.1:2200
    k8s-node-1: SSH username: vagrant
    k8s-node-1: SSH auth method: private key
    k8s-node-1:
    k8s-node-1: Vagrant insecure key detected. Vagrant will automatically replace
    k8s-node-1: this with a newly generated keypair for better security.
    k8s-node-1:
    k8s-node-1: Inserting generated public key within guest...
==> k8s-node-1: Machine booted and ready!
==> k8s-node-1: Checking for guest additions in VM...
    k8s-node-1: The guest additions on this VM do not match the installed version of
    k8s-node-1: VirtualBox! In most cases this is fine, but in rare cases it can
    k8s-node-1: prevent things such as shared folders from working properly. If you see
    k8s-node-1: shared folder errors, please make sure the guest additions within the
    k8s-node-1: virtual machine match the version of VirtualBox you have installed on
    k8s-node-1: your host and reload your VM.
    k8s-node-1:
    k8s-node-1: Guest Additions Version: 6.0.0 r127566
    k8s-node-1: VirtualBox Version: 7.0
==> k8s-node-1: Setting hostname...
==> k8s-node-1: Configuring and enabling network interfaces...
==> k8s-node-1: Mounting shared folders...
    k8s-node-1: /vagrant => C:/Users/V01dDweller/projects/k8s-project
==> k8s-node-2: Importing base box 'ubuntu/jammy64'...
==> k8s-node-2: Matching MAC address for NAT networking...
==> k8s-node-2: Checking if box 'ubuntu/jammy64' version '20240319.0.0' is up to date...
==> k8s-node-2: Setting the name of the VM: k8s-project_k8s-node-2_1717332654639_98271
==> k8s-node-2: Fixed port collision for 22 => 2222. Now on port 2201.
==> k8s-node-2: Clearing any previously set network interfaces...
==> k8s-node-2: Preparing network interfaces based on configuration...
    k8s-node-2: Adapter 1: nat
    k8s-node-2: Adapter 2: hostonly
==> k8s-node-2: Forwarding ports...
    k8s-node-2: 22 (guest) => 2201 (host) (adapter 1)
==> k8s-node-2: Running 'pre-boot' VM customizations...
==> k8s-node-2: Booting VM...
==> k8s-node-2: Waiting for machine to boot. This may take a few minutes...
    k8s-node-2: SSH address: 127.0.0.1:2201
    k8s-node-2: SSH username: vagrant
    k8s-node-2: SSH auth method: private key
    k8s-node-2: Warning: Connection reset. Retrying...
    k8s-node-2: Warning: Connection aborted. Retrying...
    k8s-node-2:
    k8s-node-2: Vagrant insecure key detected. Vagrant will automatically replace
    k8s-node-2: this with a newly generated keypair for better security.
    k8s-node-2:
    k8s-node-2: Inserting generated public key within guest...
==> k8s-node-2: Machine booted and ready!
==> k8s-node-2: Checking for guest additions in VM...
    k8s-node-2: The guest additions on this VM do not match the installed version of
    k8s-node-2: VirtualBox! In most cases this is fine, but in rare cases it can
    k8s-node-2: prevent things such as shared folders from working properly. If you see
    k8s-node-2: shared folder errors, please make sure the guest additions within the
    k8s-node-2: virtual machine match the version of VirtualBox you have installed on
    k8s-node-2: your host and reload your VM.
    k8s-node-2:
    k8s-node-2: Guest Additions Version: 6.0.0 r127566
    k8s-node-2: VirtualBox Version: 7.0
==> k8s-node-2: Setting hostname...
==> k8s-node-2: Configuring and enabling network interfaces...
==> k8s-node-2: Mounting shared folders...
    k8s-node-2: /vagrant => C:/Users/V01dDweller/projects/k8s-project
```

</details>

<details>
<summary>Sample output: Ansible</summary>

```
bash-5.1$ ansible-playbook k8s_install.yml

PLAY [Install kubectl locally] *************************************************************************

PLAY [Trust example.com TLS certificate] ***************************************************************

TASK [Installing ca-certificates package] **************************************************************
ok: [k8s-node-1]
ok: [k8s-node-2]
ok: [k8s-master]

TASK [Copying example.com.crt to /usr/local/share/ca-certificates/] ************************************
changed: [k8s-node-1]
changed: [k8s-node-2]
changed: [k8s-master]

RUNNING HANDLER [Update CA certificates] ***************************************************************
changed: [k8s-master]
changed: [k8s-node-1]
changed: [k8s-node-2]

PLAY [Installing Containerd, Docker and Kubernetes tools] **********************************************

TASK [hosts_update : Checking hostname] ****************************************************************
ok: [k8s-master]
ok: [k8s-node-1]
ok: [k8s-node-2]

TASK [hosts_update : Displaying my_hosname] ************************************************************
ok: [k8s-master] =>
    my_hostname.stdout: k8s-master
ok: [k8s-node-1] =>
    my_hostname.stdout: k8s-node-1
ok: [k8s-node-2] =>
    my_hostname.stdout: k8s-node-2

TASK [hosts_update : Update /etc/hosts] ****************************************************************
changed: [k8s-node-1]
changed: [k8s-node-2]
changed: [k8s-master]

TASK [ipv6_disable : Disabling IPv6 in Ubuntu 22.04] ***************************************************
skipping: [k8s-master]
skipping: [k8s-node-1]
skipping: [k8s-node-2]

TASK [ipv6_disable : Disabling IPv6 in Ubuntu 24.04] ***************************************************
skipping: [k8s-master]
skipping: [k8s-node-1]
skipping: [k8s-node-2]

TASK [ipv6_disable : Disabling IPv6 in Ubuntu 26.04] ***************************************************
included: /Users/karlsimpson/projects/k8s-cluster/roles/ipv6_disable/tasks/ubuntu26.yml for k8s-master, k8s-node-1, k8s-node-2

TASK [ipv6_disable : Adding GRUB_CMDLINE_LINUX_DEFAULT] ************************************************
changed: [k8s-master]
changed: [k8s-node-1]
changed: [k8s-node-2]

TASK [containerd_install : Installing dependencies] ****************************************************
changed: [k8s-node-1]
changed: [k8s-node-2]
changed: [k8s-master]

TASK [containerd_install : Installing containerd] ******************************************************
changed: [k8s-node-1]
changed: [k8s-master]
changed: [k8s-node-2]

TASK [containerd_install : Creating /etc/modules-load.d/containerd.conf] *******************************
changed: [k8s-master]
changed: [k8s-node-1]
changed: [k8s-node-2]

TASK [containerd_install : Creating  /etc/containerd] **************************************************
changed: [k8s-node-1]
changed: [k8s-master]
changed: [k8s-node-2]

TASK [containerd_install : Updating /etc/containerd/config.toml] ***************************************
changed: [k8s-master]
changed: [k8s-node-2]
changed: [k8s-node-1]

TASK [containerd_install : Enabling and restarting containerd] *****************************************
ok: [k8s-node-2]
ok: [k8s-master]
ok: [k8s-node-1]

TASK [containerd_install : Flushing handlers now to restart containerd] ********************************

TASK [containerd_install : Flushing handlers now to restart containerd] ********************************

TASK [containerd_install : Flushing handlers now to restart containerd] ********************************

RUNNING HANDLER [ipv6_disable : Update grub.cfg] *******************************************************
changed: [k8s-node-2]
changed: [k8s-node-1]
changed: [k8s-master]

RUNNING HANDLER [ipv6_disable : IPv6 Reboot] ***********************************************************
changed: [k8s-master]
changed: [k8s-node-2]
changed: [k8s-node-1]

RUNNING HANDLER [containerd_install : Restart containerd] **********************************************
changed: [k8s-node-1]
changed: [k8s-node-2]
changed: [k8s-master]

RUNNING HANDLER [Issue modprobe overlay] ***************************************************************
ok: [k8s-master]
ok: [k8s-node-1]
ok: [k8s-node-2]

TASK [Setting time zone Americas/New_York] *************************************************************
changed: [k8s-node-1]
changed: [k8s-node-2]
changed: [k8s-master]

TASK [Restarting chrony] *******************************************************************************
ok: [k8s-master]
ok: [k8s-node-1]
ok: [k8s-node-2]

TASK [Disable swap for current session] ****************************************************************
changed: [k8s-master]
changed: [k8s-node-1]
changed: [k8s-node-2]

TASK [Disable swap permanently, persist reboots] *******************************************************
changed: [k8s-node-1]
changed: [k8s-master]
changed: [k8s-node-2]

TASK [Installing python3-debian] ***********************************************************************
changed: [k8s-node-1]
changed: [k8s-node-2]
changed: [k8s-master]

TASK [Adding Kubernetes signing key] *******************************************************************
changed: [k8s-node-2]
changed: [k8s-master]
changed: [k8s-node-1]

TASK [Adding Kubernetes repository] ********************************************************************
changed: [k8s-master]
changed: [k8s-node-2]
changed: [k8s-node-1]

TASK [Setting kubernetes_packages fact] ****************************************************************
ok: [k8s-master]
ok: [k8s-node-1]
ok: [k8s-node-2]

TASK [Installing kubeadm kubelet and kubectl] **********************************************************
changed: [k8s-master]
changed: [k8s-node-1]
changed: [k8s-node-2]

TASK [Issuing apt-mark hold on kubeadm kubelet and kubectl] ********************************************
changed: [k8s-node-2] => (item=Holding kubelet package)
changed: [k8s-node-1] => (item=Holding kubelet package)
changed: [k8s-master] => (item=Holding kubelet package)
changed: [k8s-master] => (item=Holding kubeadm package)
changed: [k8s-node-2] => (item=Holding kubeadm package)
changed: [k8s-node-1] => (item=Holding kubeadm package)
changed: [k8s-master] => (item=Holding kubectl package)
changed: [k8s-node-1] => (item=Holding kubectl package)
changed: [k8s-node-2] => (item=Holding kubectl package)

TASK [Creating /etc/sysctl.d/kubernetes.conf] **********************************************************
changed: [k8s-master]
changed: [k8s-node-2]
changed: [k8s-node-1]

RUNNING HANDLER [Reload sysctl] ************************************************************************
ok: [k8s-node-1]
ok: [k8s-master]
ok: [k8s-node-2]

PLAY [Configure the master] ****************************************************************************

TASK [Installing Python Kubernetes client] *************************************************************
changed: [k8s-master]

TASK [Creating /etc/default/kubelet] *******************************************************************
changed: [k8s-master]

TASK [Flushing handlers now to create /etc/systemd/system/kubelet.service.d/10-kubeadm.conf] ***********

RUNNING HANDLER [Restart kubelet] **********************************************************************
changed: [k8s-master]

TASK [Saving the master hostname from the inventory] ***************************************************
ok: [k8s-master]

TASK [Who's da master?] ********************************************************************************
ok: [k8s-master] =>
    msg: The master is 192.168.56.10

TASK [Initializing the cluster via kubeadmin (this may take some time)] ********************************
changed: [k8s-master]

TASK [Displaying kubeadm init output] ******************************************************************
ok: [k8s-master] =>
    msg: |-
        [init] Using Kubernetes version: v1.37.4
        [preflight] Running pre-flight checks
        [preflight] Pulling images required for setting up a Kubernetes cluster
        [preflight] This might take a minute or two, depending on the speed of your internet connection
        [preflight] You can also perform this action beforehand using 'kubeadm config images pull'
        [certs] Using certificateDir folder "/etc/kubernetes/pki"
        [certs] Generating "ca" certificate and key
        [certs] Generating "apiserver" certificate and key
        [certs] apiserver serving cert is signed for DNS names [k8s-master kubernetes kubernetes.default kubernetes.default.svc kubernetes.default.svc.cluster.local] and IPs [10.96.0.1 192.168.56.10]
        [certs] Generating "apiserver-kubelet-client" certificate and key
        [certs] Generating "front-proxy-ca" certificate and key
        [certs] Generating "front-proxy-client" certificate and key
        [certs] Generating "etcd/ca" certificate and key
        [certs] Generating "etcd/server" certificate and key
        [certs] etcd/server serving cert is signed for DNS names [k8s-master localhost] and IPs [192.168.56.10 127.0.0.1 ::1]
        [certs] Generating "etcd/peer" certificate and key
        [certs] etcd/peer serving cert is signed for DNS names [k8s-master localhost] and IPs [192.168.56.10 127.0.0.1 ::1]
        [certs] Generating "etcd/healthcheck-client" certificate and key
        [certs] Generating "apiserver-etcd-client" certificate and key
        [certs] Generating "sa" key and public key
        [kubeconfig] Using kubeconfig folder "/etc/kubernetes"
        [kubeconfig] Writing "admin.conf" kubeconfig file
        [kubeconfig] Writing "super-admin.conf" kubeconfig file
        [kubeconfig] Writing "kubelet.conf" kubeconfig file
        [kubeconfig] Writing "controller-manager.conf" kubeconfig file
        [kubeconfig] Writing "scheduler.conf" kubeconfig file
        [etcd] Creating static Pod manifest for local etcd in "/etc/kubernetes/manifests"
        [control-plane] Using manifest folder "/etc/kubernetes/manifests"
        [control-plane] Creating static Pod manifest for "kube-apiserver"
        [control-plane] Creating static Pod manifest for "kube-controller-manager"
        [control-plane] Creating static Pod manifest for "kube-scheduler"
        [kubelet-start] Writing kubelet environment file with flags to file "/var/lib/kubelet/kubeadm-flags.env"
        [kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/instance-config.yaml"
        [patches] Applied patch of type "application/strategic-merge-patch+json" to target "kubeletconfiguration"
        [kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
        [kubelet-start] Starting the kubelet
        [wait-control-plane] Waiting for the kubelet to boot up the control plane as static Pods from directory "/etc/kubernetes/manifests"
        [kubelet-check] Waiting for a healthy kubelet at http://127.0.0.1:10248/healthz. This can take up to 4m0s
        [kubelet-check] The kubelet is healthy after 264.128µs
        [control-plane-check] Waiting for healthy control plane components. This can take up to 4m0s
        [control-plane-check] Checking kube-apiserver at https://192.168.56.10:6443/livez
        [control-plane-check] Checking kube-controller-manager at https://127.0.0.1:10257/healthz
        [control-plane-check] Checking kube-scheduler at https://127.0.0.1:10259/livez
        [control-plane-check] kube-scheduler is healthy after 2.0521ms
        [control-plane-check] kube-controller-manager is healthy after 4.53123ms
        [control-plane-check] kube-apiserver is healthy after 1.502342424s
        [upload-config] Storing the configuration used in ConfigMap "kubeadm-config" in the "kube-system" Namespace
        [kubelet] Creating a ConfigMap "kubelet-config" in namespace kube-system with the configuration for the kubelets in the cluster
        [upload-certs] Skipping phase. Please see --upload-certs
        [mark-control-plane] Marking the node k8s-master as control-plane by adding the labels: [node-role.kubernetes.io/control-plane node.kubernetes.io/exclude-from-external-load-balancers]
        [mark-control-plane] Marking the node k8s-master as control-plane by adding the taints [node-role.kubernetes.io/control-plane:NoSchedule]
        [bootstrap-token] Using token: 3lavm8.x4e0pfrft6kksvjt
        [bootstrap-token] Configuring bootstrap tokens, cluster-info ConfigMap, RBAC Roles
        [bootstrap-token] Configured RBAC rules to allow Node Bootstrap tokens to get nodes
        [bootstrap-token] Configured RBAC rules to allow Node Bootstrap tokens to post CSRs in order for nodes to get long term certificate credentials
        [bootstrap-token] Configured RBAC rules to allow the csrapprover controller automatically approve CSRs from a Node Bootstrap Token
        [bootstrap-token] Configured RBAC rules to allow certificate rotation for all node client certificates in the cluster
        [bootstrap-token] Configured RBAC rules to allow the API server kubelet client certificate to access the kubelet API
        [bootstrap-token] Creating the "cluster-info" ConfigMap in the "kube-public" namespace
        [kubelet-finalize] Updating "/etc/kubernetes/kubelet.conf" to point to a rotatable kubelet client certificate and key
        [addons] Applied essential addon: CoreDNS
        [addons] Applied essential addon: kube-proxy

        Your Kubernetes control-plane has initialized successfully!

        To start using your cluster, you need to run the following as a regular user:

          mkdir -p $HOME/.kube
          sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
          sudo chown $(id -u):$(id -g) $HOME/.kube/config

        Alternatively, if you are the root user, you can run:

          export KUBECONFIG=/etc/kubernetes/admin.conf

        You should now deploy a pod network to the cluster.
        Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
          https://kubernetes.io/docs/concepts/cluster-administration/addons/

        You can now join any number of control-plane nodes by copying certificate authorities
        and service account keys on each node and then running the following as root:

          kubeadm join 192.168.56.10:6443 --token 3lavm8.x4e0pfrft6kksvjt \
                --discovery-token-ca-cert-hash sha256:641611323db484c30e9088b5cdfd80dcadad24657ae2402078588f586d90690b \
                --control-plane

        Then you can join any number of worker nodes by running the following on each as root:

        kubeadm join 192.168.56.10:6443 --token 3lavm8.x4e0pfrft6kksvjt \
                --discovery-token-ca-cert-hash sha256:641611323db484c30e9088b5cdfd80dcadad24657ae2402078588f586d90690b

TASK [Creating $HOME/.kube] ****************************************************************************
changed: [k8s-master]

TASK [Creating $HOME/.kube admin.conf] *****************************************************************
changed: [k8s-master]

TASK [Enabling bridging and iptables for flannel] ******************************************************
changed: [k8s-master]

TASK [Downloading flannel manifest] ********************************************************************
changed: [k8s-master]

TASK [Updating kube-flannel.yml with "--iface=eth1"] ***************************************************
changed: [k8s-master]

TASK [Installing Flannel] ******************************************************************************
changed: [k8s-master]

TASK [Displaying flannel install output] ***************************************************************
ok: [k8s-master] =>
    msg: |-
        namespace/kube-flannel created
        serviceaccount/flannel created
        clusterrole.rbac.authorization.k8s.io/flannel created
        clusterrolebinding.rbac.authorization.k8s.io/flannel created
        configmap/kube-flannel-cfg created
        daemonset.apps/kube-flannel-ds created

TASK [Waiting for the cluster to be ready] *************************************************************
ok: [k8s-master]

TASK [Getting cluster status] **************************************************************************
ok: [k8s-master]

TASK [Displaying cluster info] *************************************************************************
ok: [k8s-master] =>
    msg: |-
        Kubernetes control plane is running at https://192.168.56.10:6443
        CoreDNS is running at https://192.168.56.10:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

        To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
        NAME         STATUS     ROLES           AGE   VERSION
        k8s-master   NotReady   control-plane   5s    v1.37.4

PLAY [Configure the nodes] *****************************************************************************

TASK [Retrieving master name and ip from inventory] ****************************************************
ok: [k8s-node-1 -> localhost]

TASK [Retrieving the join command] *********************************************************************
ok: [k8s-node-1 -> k8s-master(192.168.56.10)]

TASK [Saving the tokens] *******************************************************************************
ok: [k8s-node-1]

TASK [Disabling apparmor service] **********************************************************************
changed: [k8s-node-2]
changed: [k8s-node-1]

TASK [Joining nodes to cluster] ************************************************************************
changed: [k8s-node-2]
changed: [k8s-node-1]

TASK [Displaying node status] **************************************************************************
ok: [k8s-node-1] =>
    node_status.stdout: |-
        [preflight] Running pre-flight checks
        [preflight] Reading configuration from the "kubeadm-config" ConfigMap in namespace "kube-system"...
        [preflight] Use 'kubeadm init phase upload-config kubeadm --config your-config-file' to re-upload it.
        [kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/instance-config.yaml"
        [patches] Applied patch of type "application/strategic-merge-patch+json" to target "kubeletconfiguration"
        [kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
        [kubelet-start] Writing kubelet environment file with flags to file "/var/lib/kubelet/kubeadm-flags.env"
        [kubelet-start] Starting the kubelet
        [kubelet-check] Waiting for a healthy kubelet at http://127.0.0.1:10248/healthz. This can take up to 4m0s
        [kubelet-check] The kubelet is healthy after 501.236833ms
        [kubelet-start] Waiting for the kubelet to perform the TLS Bootstrap

        This node has joined the cluster:
        * Certificate signing request was sent to apiserver and a response was received.
        * The Kubelet was informed of the new secure connection details.

        Run 'kubectl get nodes' on the control-plane to see this node join the cluster.
ok: [k8s-node-2] =>
    node_status.stdout: |-
        [preflight] Running pre-flight checks
        [preflight] Reading configuration from the "kubeadm-config" ConfigMap in namespace "kube-system"...
        [preflight] Use 'kubeadm init phase upload-config kubeadm --config your-config-file' to re-upload it.
        [kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/instance-config.yaml"
        [patches] Applied patch of type "application/strategic-merge-patch+json" to target "kubeletconfiguration"
        [kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
        [kubelet-start] Writing kubelet environment file with flags to file "/var/lib/kubelet/kubeadm-flags.env"
        [kubelet-start] Starting the kubelet
        [kubelet-check] Waiting for a healthy kubelet at http://127.0.0.1:10248/healthz. This can take up to 4m0s
        [kubelet-check] The kubelet is healthy after 501.565917ms
        [kubelet-start] Waiting for the kubelet to perform the TLS Bootstrap

        This node has joined the cluster:
        * Certificate signing request was sent to apiserver and a response was received.
        * The Kubelet was informed of the new secure connection details.

        Run 'kubectl get nodes' on the control-plane to see this node join the cluster.

PLAY [Install Helm] ************************************************************************************

TASK [Downloading Helm latest version] *****************************************************************
changed: [k8s-master]

TASK [Installing Helm] *********************************************************************************
changed: [k8s-master]

TASK [Installing Helm diff plugin] *********************************************************************
changed: [k8s-master]

PLAY [Install MetalLB] *********************************************************************************

TASK [Installing MetalLB] ******************************************************************************
changed: [k8s-master]

TASK [Creating MetalLB IP Address pool] ****************************************************************
changed: [k8s-master]

TASK [Creating MetaLB L2Advertisement] *****************************************************************
changed: [k8s-master]

PLAY [Install Traefik Ingress Controller] **************************************************************

TASK [Creating traefik namespace] **********************************************************************
changed: [k8s-master]

TASK [Creating TLS certficate default secret] **********************************************************
changed: [k8s-master]

TASK [Adding Helm repo for Traefik] ********************************************************************
changed: [k8s-master]

TASK [Installing Traefik via Helm] *********************************************************************
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: The 'status.values' return value is deprecated and will be removed in version 8.0.0. Use 'status.release_values' instead. This feature will be removed from collection 'kubernetes.core' version 8.0.0.
changed: [k8s-master]

PLAY [Cluster test] ************************************************************************************

TASK [Creating a whoami deployment] ********************************************************************
changed: [k8s-master]

TASK [Creating a whoami service] ***********************************************************************
changed: [k8s-master]

TASK [Creating a whoami ingress] ***********************************************************************
changed: [k8s-master]

TASK [Retrieving load balancer IP for Traefik] *********************************************************
ok: [k8s-master]

TASK [Saving IP as a fact] *****************************************************************************
ok: [k8s-master]

TASK [Displaying load balancer IP] *********************************************************************
ok: [k8s-master] =>
    msg: Traefik load balancer IP is 192.168.56.200

TASK [Retrieving wildcard TLS certificate] *************************************************************
FAILED - RETRYING: [k8s-master]: Retrieving wildcard TLS certificate (4 retries left).
FAILED - RETRYING: [k8s-master]: Retrieving wildcard TLS certificate (3 retries left).
ok: [k8s-master]

TASK [Displaying wildcard TLS certificate] *************************************************************
ok: [k8s-master] =>
    msg: |-
        subject=CN=*.example.com
        issuer=CN=*.example.com
        X509v3 Subject Alternative Name:
            DNS:*.example.com, DNS:example.com

TASK [Retrieving whoami page] **************************************************************************
changed: [k8s-master]

TASK [Displaying whoami page] **************************************************************************
ok: [k8s-master] =>
    msg: |-
        Hostname: whoami-8f4cfb89f-9ht4k
        IP: 127.0.0.1
        IP: 10.244.2.3
        RemoteAddr: 10.244.1.2:45054
        GET / HTTP/1.1
        Host: whoami.example.com
        User-Agent: curl/8.18.0
        Accept: */*
        Accept-Encoding: gzip
        X-Forwarded-For: 10.244.0.0
        X-Forwarded-Host: whoami.example.com
        X-Forwarded-Port: 443
        X-Forwarded-Proto: https
        X-Forwarded-Server: traefik-769fd894-dmdqs
        X-Real-Ip: 10.244.0.0

TASK [Checking redirect to HTTPS] **********************************************************************
ok: [k8s-master]

TASK [Displaying redirect check] ***********************************************************************
ok: [k8s-master] =>
    msg: |-
        HTTP/1.1 308 Permanent Redirect
        Location: https://whoami.example.com/
        Date: Thu, 31 Dec 2026 17:22:29 GMT
        Content-Length: 18

TASK [Deleting whoami deployment] **********************************************************************
changed: [k8s-master]

TASK [Deleting whoami service] *************************************************************************
changed: [k8s-master]

TASK [Deleting whoami ingress] *************************************************************************
changed: [k8s-master]

PLAY RECAP *********************************************************************************************
k8s-master                 : ok=72   changed=48   unreachable=0    failed=0    skipped=2    rescued=0    ignored=0
k8s-node-1                 : ok=36   changed=23   unreachable=0    failed=0    skipped=2    rescued=0    ignored=0
k8s-node-2                 : ok=33   changed=23   unreachable=0    failed=0    skipped=2    rescued=0    ignored=0

```

</details>

[modeline]: # ( vim: set number colorcolumn=80 foldcolumn=2  nowrap: )
