# Must Have Self Hosted Services For 2026

Whether you’re building a new lab or looking for some new things to build, here is a list of must have services or projects to run in your lab in 2026.

## Getting Started

This guide will reference services but also may use the Proxmox Helper Scripts for install/setup. I will also link to videos that go over the service as well as how to set it up.

This will mostly focus on a Proxmox based setup but some services can also be run on their own or in Docker (I will only be linking my guides of how I installed them).

### 1. Ad Blocker

Whether you choose to run PiHole or Adguard or another service, a must have for any homelab and home network is an ad blocker.

Setting Up PiHole with Unbound: https://youtu.be/FUF64UPBq00?si=bn51l3DXhG4lbAHn

Setting Up Adguard in Docker: https://youtu.be/ac-jqX1-X1E?si=hBmPVdJq1UHZ9RjZ

PiHole vs Adguard: https://youtu.be/O15RD_gPz-s?si=SHUxHCmyp99ZNNsP

### 2. VPN

Whether you choose to run Wireguard, Tailscale, OpenVPN, Netbird or any other VPN option, having a vpn connection back to your home network from a remote location is a must have 

Setting up Wireguard in Docker: https://youtu.be/zWK5fvhIedc?si=Z4s3CPBFN-ROxAxV

Setting up Wireguard with Proxmox Helper Scripts: https://youtu.be/hF9QQiqYRDI?si=8vBylDvRHFhNtbbb
(Script has been updated since video, configurations may not mach video fully)

### 3. Network Monitor

Having a network monitor is crucial to any homelab and home network to monitor for any outages or downtime of hardware and services. You can monitor for uptime or if the host is talking on certain ports or even monitor for performance of the system.


Uptime Kuma in Docker: https://youtu.be/39Qd7rRDIrY?si=0uazJALY42CnrqNC <br>
also available on Proxmox: https://community-scripts.github.io/ProxmoxVE/scripts?id=uptimekuma

Beszel: https://youtu.be/6LhbZk2f2eo?si=fHtMhfgpe9vKZdYk

### 4. Password Manager

Using a password manager is always best practice and what will make it even better is self-hosting it. By self-hosting it you get to keep everything internal and fully under your control and don’t have to pay anything! 

Vaultwarden: https://youtu.be/cym-wN9yACU?si=uvdoaUqJe-kZeCao

### 5. Self Hosted Cloud

Whether you want to get away from paying for cloud services or just want to internalize it all, Services such as Immich and NextCloud are great options. 

Next Cloud: https://youtu.be/HuS04ymPF9k?si=mzrjHSRHfqdAhpRq

Immich: https://youtu.be/62Ep21lMSCU?si=sO4LjQjx-3cqCFEu
