# Ansible Role: Docker

[![Build Status](https://travis-ci.org/nortoh/ansible-role-docker.svg?branch=master)](https://travis-ci.org/nortoh/ansible-role-docker)

An Ansible role that installs [Docker](https://www.docker.com) on Linux.

See [AGENTS.md](AGENTS.md) for how the role is structured and how to run its tests.

## Requirements

None.

## Role Variables

Available variables are listed below, along with default values (see `defaults/main.yml`):

    # Edition can be one of: 'ce' (Community Edition) or 'ee' (Enterprise Edition).
    docker_edition: 'ce'
    docker_package: "docker-{{ docker_edition }}"
    docker_package_state: present

`docker_edition` should be `ce` or `ee`. You can also pin a specific version using a format
like `docker-{{ docker_edition }}-<VERSION>`, and control whether the package is installed,
uninstalled, or kept at the latest version via `docker_package_state` (`present`, `absent`, or
`latest`). The Docker daemon restarts automatically whenever the Docker package changes, as a
side effect of flushing handlers.

    docker_service_state: started
    docker_service_enabled: yes
    docker_restart_handler_state: restarted

Controls the state of the `docker` service and whether it starts on boot. If you're installing
Docker inside a container without systemd or sysvinit, set these to `stopped` and `no`.

    docker_install_compose: True
    docker_compose_version: "1.22.0"
    docker_compose_path: /usr/local/bin/docker-compose

Docker Compose installation options.

    docker_apt_release_channel: stable
    docker_apt_arch: amd64
    docker_apt_repository: "deb [arch={{ docker_apt_arch }}] https://download.docker.com/linux/{{ ansible_distribution|lower }} {{ ansible_distribution_release }} {{ docker_apt_release_channel }}"
    docker_apt_ignore_key_error: True

Debian/Ubuntu only. Switch the channel to `edge` to use the Edge release.

    docker_yum_repo_url: https://download.docker.com/linux/{{ (ansible_distribution == "Fedora") | ternary("fedora","centos") }}/docker-{{ docker_edition }}.repo
    docker_yum_repo_enable_test: 0

RedHat/CentOS/Fedora only. Set `docker_yum_repo_enable_test` to `1` to enable the Test repo.

    docker_users: []

A list of system users to add to the `docker` group, so they can run Docker without `sudo`.

## Use with Ansible (and the `docker` Python library)

To also use Ansible to build images and manage containers on the host, add the `docker` Python
library with the `geerlingguy.pip` role:

```yaml
- hosts: all

  vars:
    pip_install_packages:
      - name: docker

  roles:
    - geerlingguy.pip
    - geerlingguy.docker
```

## Dependencies

None.

## Example Playbook

```yaml
- hosts: all
  roles:
    - geerlingguy.docker
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to open a PR against this role.

## License

MIT — see [LICENSE](LICENSE).

## Author Information

This role was created in 2017 by [Jeff Geerling](https://www.jeffgeerling.com/), author of
[Ansible for DevOps](https://www.ansiblefordevops.com/). This repository is a fork maintained
for internal use.
