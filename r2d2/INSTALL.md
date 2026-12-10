# Ubuntu Server 26.04 LTS on MacPro6,1

Following [Installing Ubuntu on a Mac Pro 6,1](https://enotacoes.wordpress.com/2016/07/15/installing-ubuntu-on-a-mac-pro-61-late-2013/) but use Ubuntu 26.04 LTS Server Edition.

Example disk partition options:
- 1 GB EFI boot partition
- 200 GB volume group and logical volume for root "/" partition
- 50 GB swap partition

For Wi-Fi to work, will need to install broadcom driver and load the kernel module:

```bash
tmux
sudo -i
apt update
apt search broadcom-sta-dkms
apt install broadcom-sta-dkms
apt install wpasupplicant
modprobe -r b43 bcma brcmsmac ssb
modprobe wl
ip link
vi /etc/netplan/00-installer-config.yaml
netplan try
# check ip
ip a
apt list --upgradable
apt full-upgrade
```

Example file contents for `/etc/netplan/00-installer-config.yaml`

```yml
network:
  ethernets:
    enp1:
      dhcp4: true
      optional: true
    enp2:
      dhcp4: true
      optional: true
  version: 2
  wifis:
    wlp3:
      access-points:
        "WIFI_NAME":
          password: "WIFI_PASSWORD"
      dhcp4: true
```

## mDNS / Bonjour

```bash
tmux
sudo -i
apt update
apt install avahi-daemon libnss-mdns
systemctl enable --now avahi-daemon
systemctl status avahi-daemon
```

## OpenStack

- Install https://canonical.com/openstack/docs/latest/tutorial/get-started-with-openstack/
- Secrets service https://canonical.com/openstack/docs/latest/how-to/features/secrets/
- Encrypted storage with secrets service
  - https://docs.openstack.org/security-guide/tenant-data/data-encryption.html
  - https://docs.redhat.com/en/documentation/red_hat_openstack_platform/17.1/html/managing_secrets_with_the_key_manager_service/assembly-encrypting-validating-openstack-services_rhosp

## Virtual Machines

- Linux worker with hermes / pi
- Linux CI / Github Runner
- Kubernetes simple test cluster
