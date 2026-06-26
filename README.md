# Ansible AWS Website Deployment

## Project Overview

This project demonstrates automated website deployment to an AWS EC2 Ubuntu server using Ansible.

## Technologies Used

- AWS EC2
- Ubuntu Server
- Ansible
- Nginx
- SSH
- Git
- GitHub

## Project Structure

```
ansible-aws-deploy/
├── inventory
├── deploy.yml
├── index.html
├── README.md
└── .gitignore
```

## Deployment Steps

1. Launch an Ubuntu EC2 instance.
2. Configure SSH access using a private key.
3. Update the inventory with the EC2 IP address.
4. Run:

```bash
ansible-playbook -i inventory deploy.yml
```

Ansible will:

- Install Nginx
- Start and enable the Nginx service
- Copy the website
- Deploy it to the EC2 server

## Learning Objectives

- Infrastructure Automation
- Configuration Management
- AWS EC2
- SSH Authentication
- Ansible Playbooks
