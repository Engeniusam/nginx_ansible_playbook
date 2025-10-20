# Install Nginx - Ansible Playbook

Purpose
This repository contains a simple Ansible playbook to install nginx on hosts in the `webservers` group.

Prerequisites
- Ansible installed on the control machine (Ansible 2.9+ recommended).
- SSH access to target hosts.
- Sudo/privilege escalation configured for the connecting user.

Repository contents
- install-nginx.yml — Playbook that ensures the `nginx` package is present.

Example inventory (hosts.ini)
```
[webservers]
web1.example.com
web2.example.com
```

Usage
Run the playbook against your inventory:
```
ansible-playbook -i hosts.ini d:\Downloads\Ansible\install-nginx.yml
```
Add `-u <user>` or `--private-key` as needed. Use `-K` if sudo password is required.

Notes
- The playbook uses the system package manager via ansible.builtin.package for portability.
- Ensure the `webservers` group in your inventory contains the target hosts.

Troubleshooting
- "Permission denied": verify SSH keys/user and sudo configuration.
- "Could not find or access 'install-nginx.yml'": run the command from the correct path or provide the full path.
- Package installation fails: check target host package manager state and network access.

License
MIT
