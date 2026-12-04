# JangoFeetV2

A local DevOps lab: several Ubuntu 18.04 VirtualBox VMs defined in one `Vagrantfile` and provisioned with Ansible, used to practice CI/CD tooling and a small Kubernetes setup.

## What is in the lab

| Directory | Contents |
|---|---|
| `jenkins/` | Jenkins VM (Ansible roles: OS update, Docker, Ansible, Jenkins) |
| `gitlab/` | GitLab VM (roles: Docker, Ansible, GitLab, PostgreSQL, Redis; also a `docker-compose.yml`) |
| `sonar/`, `endor/` | SonarQube VMs (roles: OS update, Docker, Ansible, SonarQube) |
| `c3po/` | Base VM with Docker and Ansible |
| `r2d2/` | Kubernetes node setup (disable swap, join/cluster roles, sample `deployment.yml` and `pod.yml`) |
| `bb8/`, `xwings/` | NGINX proxy / Docker VMs; `xwings/` includes a `Jenkinsfile` |
| `Jenkinsfile.groovy` | Example Jenkins pipeline |
| `APLICACOES/` | Application examples, including a copy of the third-party `ansible-vagrant-examples` collection |

## Stack

Vagrant, VirtualBox, Ansible, Jenkins, GitLab, SonarQube, Docker, Kubernetes, NGINX, Groovy.

## Usage

Prerequisites: Vagrant, VirtualBox and Ansible.

```bash
vagrant up jenkins      # or gitlab, c3po, r2d2, bb8, ...
vagrant ssh jenkins
```

VM names and private IPs (`172.17.177.x`) are defined in `Vagrantfile` and the `provisioning/inventory` file of each VM.

## Notes

This is a personal learning lab, last updated in 2021. Local Vagrant state, IDE files, SSH helper files and logs are not tracked (see `.gitignore`).
