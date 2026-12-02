# gudron.ssh_server

Ansible role for configuring the OpenSSH server (`sshd`). The role
renders `/etc/ssh/sshd_config` from a template, validates it with
`sshd -T` before applying and reloads the ssh service when the
configuration changes.

The role does **not** install `openssh-server` — the package must be
present on the target host.

## Requirements

- ansible-core >= 2.4 (see `meta/main.yml`)
- `openssh-server` installed on the target host
- root privileges on the target host (the role manages
  `/etc/ssh/sshd_config` and the ssh service)

## Supported platforms

- Ubuntu 22.04 (jammy), 24.04 (noble), 26.04 (resolute)
- Debian 10 (buster), 11 (bullseye), 12 (bookworm), 13 (trixie)

Earlier releases (Ubuntu 18.04, Debian 8/9) were dropped consciously:
there are no maintained container images suitable for testing them,
so support for those platforms can no longer be verified.

## Role variables

Variables from `defaults/main.yml` (override them as needed):

| Variable                            | Default | Description                                  |
|-------------------------------------|---------|----------------------------------------------|
| `ssh_port`                          | `1122`  | Port sshd listens on                         |
| `ssh_permit_root_login`             | `"no"`  | Value of `PermitRootLogin`                   |
| `ssh_permit_empty_password`         | `"no"`  | Value of `PermitEmptyPasswords`              |
| `ssh_permit_password_authentication`| `"no"`  | Value of `PasswordAuthentication`            |

Internal variables from `vars/` (normally not overridden):

- `os_distribution` — detected distribution name, selects the
  OS-specific variable file
- `service_name` — name of the ssh service (`ssh` or `sshd`,
  depending on the OS)

## Dependencies

None.

## Example playbook

```yaml
- hosts: servers
  roles:
    - role: gudron.ssh_server
      vars:
        ssh_port: 2222
        ssh_permit_root_login: "no"
```

## Testing

The role is tested with [molecule](https://molecule.readthedocs.io/)
using the docker driver. Each supported platform runs in a
systemd-enabled container, so the service reload path is exercised
for real.

Requirements: docker daemon, `molecule` and
`molecule-plugins[docker]`:

```bash
pip install molecule molecule-plugins[docker]
```

Run the full test cycle (create, prepare, converge, idempotence,
verify, destroy) from the role root:

```bash
molecule test
```

Individual steps can be run separately, e.g.:

```bash
molecule create
molecule converge
molecule verify
molecule destroy
```

## License

Apache

## Author Information

Alex V Kotelnikov
