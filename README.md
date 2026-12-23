# Azure VM Lab

Screenshots and notes from an introductory lab: create an Ubuntu virtual machine in Microsoft Azure, connect over SSH, attach and mount a data disk, and serve the default Apache page through the VM's public IP.

I completed this exercise in the Azure for Students subscription as part of coursework. The screenshots in `screenshot-lab/` are from my own run. The portal screenshots show my account name in the top bar and the VM's public IP in the browser address bar.

## What the screenshots show

1. **Marketplace selection.** Choosing a Virtual machine in Azure for Students (`marketplace-virtual-machine.png`).
2. **Empty VM list before creation** (`virtual-machines-empty.png`) and the **created VM** (`virtual-machine-creation.png`).
3. **SSH access.** Connecting to the Ubuntu VM from a terminal (`ssh-access-to-vm.png`).
4. **Data disk.** In the portal, attaching a 4 GiB Standard SSD LRS data disk (`D1`) to the VM. In the SSH session, the disk appears as `/dev/sdb`. Commands used:
   ```bash
   lsblk
   sudo fdisk /dev/sdb
   sudo mkfs.ext4 /dev/sdb1
   sudo mkdir /mnt/mondisque
   sudo mount /dev/sdb1 /mnt/mondisque
   sudo nano /etc/fstab
   sudo mount -a
   df -h
   ```
   In the screenshot, the partition table confirms `/dev/sdb1` and the shell history shows the formatting, mount and fstab steps (`disk-config-for-vm-using-ssh.png`).
5. **Public web access.** Installing `apache2`, allowing HTTP port 80 in the network security group, and opening the VM's public IP in a browser. The Ubuntu Apache2 default page loads (`hosting-apache2-on-vm-access-from-public.png`).

## Commands from the lab

Create the VM in the portal, then connect:

```bash
ssh <username>@<vm-public-ip>
```

Install Apache on Ubuntu:

```bash
sudo apt update
sudo apt install -y apache2
sudo systemctl status apache2
```

Add an inbound network security group rule for TCP port 80, then visit `http://<vm-public-ip>/`.

## Cleanup

The virtual machine, public IP and attached disk bill while they exist. Delete the resource group or the VM, disk and public IP in the portal when finished.

## Notes

- The create form shows `Ubuntu Server 24.04 LTS - x64 Gen2`, size `Standard_D2s_v3`, region France Central, resource group `vnet-startup`, and SSH public key authentication.
- The screenshots show the resource names I used (`1st-vm` and the `/mnt/mondisque` mount point); the README keeps those names so the commands match the screenshots.
- An instructor-provided PDF that was uploaded with the original commit was removed. The steps above come from the screenshots and my own notes.

## License

MIT. See `LICENSE`.
