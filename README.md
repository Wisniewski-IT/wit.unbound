# Ansible Role: wit.unbound

This role manages an Unbound DNS resolver on Ubuntu. The role installs Unbound, writes a validated config, and optionally disables systemd-resolved on systemd hosts. You can define local DNS A records via `unbound_local_data`.

## Requirements

- Ubuntu host (tested on 22.04+ and 24.04+). The Molecule scenario uses Docker Ubuntu image.
- The role uses `unbound-checkconf` to validate config before applying.

## Key Variables

Defined in `roles/wit.unbound/defaults/main.yml` and can be overridden in `group_vars/` or `host_vars/`.

- `unbound_interface`: IP to listen on (default: `"0.0.0.0"`).
- `unbound_port`: DNS port (default: `53`).
- `unbound_local_data`: map of domain ➜ ipv4 definition for local A and PTR records.
  - Example structure:
    ```yaml
    unbound_local_data:
      host1.home:
        ipv4_address: 192.168.2.10
      svc.wit:
        ipv4_address: 10.0.0.5
    ```
- Control interface options (see defaults): `unbound_control_enable`, `unbound_control_interface`, `unbound_control_port`.

## Example: Add domains via playbook vars

Group vars (e.g. `group_vars/all.yml`):

```yaml
unbound_interface: "0.0.0.0"
unbound_port: 53

unbound_local_data:
  unittest.home:
    ipv4_address: 10.1.2.3
  nas.home:
    ipv4_address: 192.168.2.20
```

Playbook:

```yaml
---
- name: Configure Unbound DNS
  hosts: dns_servers
  become: true
  roles:
    - wit.unbound
```

After converge, you can test from the host:

```bash
dig +short @127.0.0.1 unittest.home A
dig +short @127.0.0.1 nas.home A
```

## Notes

- On systemd hosts, the role stops/disables `systemd-resolved` when `ansible_service_mgr == 'systemd'`. Ensure `/etc/resolv.conf` points to a valid resolver (e.g. 127.0.0.1) if you intend to use Unbound locally.
- The template guards `unbound_local_data`; leaving it undefined is allowed.

## License

BSD

## Author Information

WIT Solutions

#t2todL:

- name: Set hostname
  ansible.builtin.hostname:
  name: "{{ common_hostname }}"
  when: common_hostname is not none

  - name: "Ping hosts"
    action: ping

## Supported OS

- Ubuntu

## Role Variables

## Dependencies

## Preparations

### ansible configuration

/etc/ansible/ansible.cfg
depreciation_warnings: False
remote_tmp = ~/.ansible/tmp
local_tmp = ~/.ansible/tmp

### install python & ansible

````sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get install -y python3.8 python3-pip virtualenv

sudo apt-add-repository ppa:ansible/ansible
sudo apt-get update
sudo apt-get install ansible -y```
````
