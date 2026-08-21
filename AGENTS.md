# ansible-role-docker

An Ansible role that installs Docker on Linux.

## Architecture in a paragraph

The role exists so other playbooks can depend on a working `docker` service without
reimplementing Debian/RedHat repository setup each time. `tasks/main.yml` is the single entry
point: it dispatches to `setup-Debian.yml` or `setup-RedHat.yml` based on `ansible_os_family` to
add the correct Docker apt/yum repository and GPG key, installs `docker_package`, ensures the
service is running, flushes handlers immediately (so a restart from installing Docker doesn't
collide with a later handler from another role), then conditionally installs Docker Compose
(`docker-compose.yml`) and adds `docker_users` to the `docker` group (`docker-users.yml`). Every
variable lives in `defaults/main.yml`; `meta/main.yml` declares no role dependencies, so the role
is self-contained and safe to drop into any play.

## File map

```
.travis.yml            # CI matrix (6 distros); downloads an external test shim and runs tests/test.yml in a Docker container
defaults/
  main.yml              # every configurable variable, with defaults
handlers/
  main.yml              # single handler: restart docker
meta/
  main.yml              # Galaxy metadata: supported platforms, tags, no role dependencies
tasks/
  main.yml              # entry point: OS dispatch, install, service, compose, users
  setup-Debian.yml       # apt repository + GPG key setup for Debian/Ubuntu
  setup-RedHat.yml       # yum repository + GPG key setup for RHEL/CentOS/Fedora
  docker-compose.yml     # installs or upgrades the docker-compose binary
  docker-users.yml       # adds docker_users to the docker group
tests/
  README.md              # how to fetch and run the Travis test shim locally
  test.yml               # test playbook: applies this role to `role_under_test`
```

## Task dispatch

```mermaid
flowchart TD
    A[tasks/main.yml] -->|ansible_os_family == RedHat| B[setup-RedHat.yml]
    A -->|ansible_os_family == Debian| C[setup-Debian.yml]
    B --> D[Install docker_package]
    C --> D
    A --> D
    D --> E[Ensure docker service state]
    E --> F[flush_handlers]
    F -->|docker_install_compose| G[docker-compose.yml]
    F -->|docker_users is non-empty| H[docker-users.yml]
```

## Commands

No `.ansible-lint`, `.yamllint`, or `molecule/` scenarios exist in this repo. The only detected
test path is the Travis CI shim, reproducible locally per `tests/README.md`:

```bash
wget -O tests/test.sh https://gist.githubusercontent.com/geerlingguy/73ef1e5ee45d8694570f334be385e181/raw/
chmod +x tests/test.sh
distro=<distro> playbook=test.yml ./tests/test.sh
```

This builds a `<distro>` container, runs `tests/test.yml` against the role, and re-runs it to
check idempotence. `.travis.yml` runs this across `centos7`, `ubuntu1804`, `ubuntu1604`,
`ubuntu1404`, `debian9`, and `fedora27`.

## Conventions

- New distro support belongs in a new or extended `setup-*.yml`, not in `tasks/main.yml` — the
  entry point should stay a plain OS dispatch.
- The `meta: flush_handlers` call in `tasks/main.yml` runs right after installing Docker,
  before Compose or user-group tasks. Removing it can let the `restart docker` handler fire
  later than expected, alongside handlers from other roles.
- Every variable is declared in `defaults/main.yml`; don't hardcode a value in `tasks/` that a
  user might reasonably want to override.
- This is a fork of the upstream `geerlingguy.docker` Galaxy role. Keep the MIT license and
  original author attribution in `LICENSE` and `README.md` intact.

## See also

- [README.md](README.md) — usage, variables reference, example playbook
- [CONTRIBUTING.md](CONTRIBUTING.md) — how to open a PR against this role
