# Virtual-Machine-Manager-on-Artix-dinit-KDE-Plasma

Virtual Machine Manager on Artix Linux (dinit + KDE Plasma)

Host reference: ASUS TUF Gaming A16 FA607NU · Ryzen 5 7535HS (AMD-V) · 16 GB RAM
Init system: Artix Linux dinit 0.23.0
Desktop: KDE Plasma
## 1. Install packages

    sudo pacman -S qemu-full virt-manager libvirt libvirt-dinit dnsmasq edk2-ovmf bind

## 2. Fix the libvirt dinit service
Artix's libvirt-dinit service script has two problems that prevent virt-manager from connecting: it's missing the --config parameter, and it depends on early-modules.target, which can cause startup failure.

    sudo nano /etc/dinit.d/libvirtd

## Make two changes:

    Line 2 — change:
    text

    command = /usr/bin/libvirtd

    to:
    text

    command = /usr/bin/libvirtd --config /etc/libvirt/libvirtd.conf

    Line 8 — comment out the early-modules dependency:
    text

    # depends-on = early-modules.target

## 3. Enable and start libvirtd

    sudo dinitctl enable libvirtd
    sudo dinitctl start libvirtd


## Verify the socket exists (you should see libvirt-sock):

    ls -l /var/run/libvirt/

## 4. Add your user to the libvirt group

    sudo usermod -aG libvirt $USER

## Log out and log back in (or reboot) for this to take effect. Confirm with:

    groups

You should see libvirt in the output.

## 5. Configure the default virtual network

    sudo virsh net-autostart default
    sudo virsh net-start default

## Verify:

    sudo virsh net-list --all

default should show State: active, Autostart: yes, Persistent: yes.

## 6. Firewall rules (if using ufw)

    sudo ufw allow in on virbr0 to any port 67 proto udp
    sudo ufw route allow in on virbr0 out on eth0
    sudo ufw allow in on virbr0 to any port 53 proto udp
    sudo ufw allow in on virbr0 to any port 53 proto tcp

## 7. Verify the connection

As a regular user (no sudo):

    virsh -c qemu:///system list --all

An empty list with no errors means the connection works. Open virt-manager and it should connect to QEMU/KVM automatically.

## 8. DNS forwarding (only if VM DNS resolution fails)

My original playbook forwarded libvirt DNS to 127.0.0.1 (ConnMan) for Mint 23. Under KDE Plasma with NetworkManager, nothing is typically listening on 127.0.0.1:53, so do not add that forwarder unless you actually need it. Check first:

    ss -ulnp | grep :53

If there's no output, and VMs later fail DNS resolution, edit the network and point the forwarder at a real upstream:
bash

sudo EDITOR=nano virsh net-edit default

Inside <network>, before <bridge>, add:
xml

<dns>
  <forwarder addr='8.8.8.8'/>
</dns>

Then restart the network:

    sudo virsh net-destroy default
    sudo virsh net-start default

Post-reboot verification

After the next reboot, confirm everything persisted:

    sudo dinitctl status libvirtd
    sudo virsh net-list --all
    virsh -c qemu:///system list --all

If libvirtd is STARTED, the network is active with autostart, and virsh returns without errors, the setup is complete.
