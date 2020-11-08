# Welcome to the saltkube wiki!

<img src="/images/saltkube.png" width="500" height="400" alt="logo"/>

**saltkube** provides an easy way to deploy a H/A **Kubernetes Cluster** using Salt.

### Features

- [x]  Custom **Vagrant** / **Virtualbox** VM(s) built with Packer.
- [x]  Cloud-provider **agnostic** (Allows for building VMs with different drivers for different environments). 
- [x]  Support **high-available** clusters
- [x]  Use **`Saltstack`** to deploy a **Kubernets Cluster**. 
- [x]  Made for Unix systems. 
- [x]  **Layer 3** networking by default (**`Calico`**)
- [x]  **CoreDNS** as internal DNS resolver
- [x]  Highly **Composable** (CNI, CRI, Add-ons)
- [x]  Integrated **add-ons** (Helm, CoreDNS, MetalLB, Dashboard, Nginx-Ingress, ...)
- [x]  **RBAC** & **TLS** by default
- [x]  Support **IPv6**

### Tools 
- [CentOS-7.8](https://www.centos.org/download/)(CentOS-7-x86_64-Minimal-2003.iso)  
- [Vagrant](https://www.vagrantup.com) (2.2.10)
- [Packer](https://www.packer.io) (v1.6.5)
- [Docker](https://www.docker.com/)(v19.03.13)
- [SaltStack](https://github.com/saltstack)(v2020.02.04)
- [VirtualBox](https://www.virtualbox.org) (6.1.10)
- [Kubernetes](https://kubernetes.io/)(v1.19.1)

### Steps
1. Build a [CentOS-7](https://github.com/miirochristopher/saltkube/wiki/Build-A-CentOS-7-Box) box.
1. Stepup a [Saltstak](https://github.com/miirochristopher/saltkube/wiki/Create-Saltstak-Master-and-Minion) cluster. 

