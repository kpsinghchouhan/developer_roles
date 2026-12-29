# kpsinghchouhan.developer_roles.rex

Installs [Rex](https://www.superlogical.com/rex), a terminal multiplexer with persistent sessions:
Rex server on Ubuntu, and the Rex client on macOS.

## Supported platforms

| Platform | Component  | Package installation                                                  |
| -------- | ---------- | --------------------------------------------------------------------- |
| Ubuntu   | Rex server | `ansible.builtin.apt` from the Rex apt repository (needs `become`)    |
| macOS    | Rex client | `community.general.homebrew_cask` (runs as user)                      |

On Ubuntu the `rex` package holds the server and the CLI in one binary, `/usr/bin/rex`. The role
adds these files:

- `/etc/apt/sources.list.d/rex.sources`: the Rex apt repository.
- `/etc/apt/keyrings/rex.gpg`: its signing key.
- `/etc/apt/preferences.d/rex`: pins the `rex` package to the Rex repository.

On macOS the `rex-app` cask installs `/Applications/Rex.app` and links its `rex` command into the
Homebrew prefix. The app also bundles a local Rex server.

### The other rex package

Ubuntu ships an unrelated package that is also named `rex`: [(R)?ex](https://www.rexify.org), a
Perl automation framework. Its version number is higher than that of Rex, so the pin stops apt
from installing it. **If (R)?ex is already installed, the role removes it**, because both packages
provide `/usr/bin/rex`.

## Requirements

- `community.general` collection (declared as a collection dependency), for Homebrew on macOS.
- On macOS: macOS 15 or later, with Homebrew already installed.
- On Ubuntu: an x86-64 or ARM64 host, privilege escalation, `python3-debian` (needed by
  `ansible.builtin.deb822_repository`) and internet access to `pkgs.superlogical.com` and
  `dl.superlogical.com`.
- Facts gathered for the play (`gather_facts: true`, the default). The role uses `os_family`.

## Role Variables

| Variable                   | Default                                                               | Description                                                                 |
| -------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `rex_server_package_state` | `"present"`                                                           | `present` or `latest`. Use `latest` to upgrade the server. Ubuntu only.     |
| `rex_apt_keyring_url`      | `"https://pkgs.superlogical.com/rex/keys/rex-archive-keyring.gpg"`    | URL of the apt archive keyring. Ubuntu only.                                |
| `rex_apt_repo_url`         | `"https://pkgs.superlogical.com/rex/apt"`                             | URL of the apt repository. Its host name is used in the pin. Ubuntu only.   |
| `rex_apt_repo_name`        | `"rex"`                                                               | Name of the apt source, keyring and pin files. Ubuntu only.                 |
| `rex_apt_repo_channel`     | `"stable"`                                                            | Release channel: `stable`, `preview` or `snapshot`. Ubuntu only.            |
| `rex_client_package_state` | `"present"`                                                           | `present` or `latest`. Use `latest` to upgrade the client. macOS only.      |

All variables are validated by `meta/argument_specs.yml`.

## Updates

On Ubuntu, Rex is upgraded with the other apt packages, or by this role with
`rex_server_package_state: latest`. On macOS the app updates itself, so `present` is enough for
most hosts. With `rex_client_package_state: latest` the role passes `greedy: true`, because
Homebrew otherwise skips casks that update themselves.

## Tags

| Tag           | Purpose                                  |
| ------------- | ---------------------------------------- |
| `install`     | Run the install tasks.                   |
| `rex_install` | Run the install tasks of this role only. |

## Dependencies

None.

## Example Playbook

```yaml
- name: Install Rex
  hosts: workstations
  roles:
    - role: kpsinghchouhan.developer_roles.rex
```

## After the install

The role installs the server but does not enable a service. To run a personal server that starts
at boot, run this on the Ubuntu host as the user you connect with, without sudo:

```bash
rex server install
```

Then connect from macOS over SSH, or choose **Add Remote Host…** in the Rex app:

```bash
rex -S ssh://alice@build.example.com ls
```

To share one host between several people, see
[Server Modes](https://www.superlogical.com/rex/docs/linux/server-modes).

## Role Idempotency

True. A second run with the same variables reports no changes, unless a package state is `latest`
and a newer release is available. Check mode is supported.

## Role Atomicity

False. On Ubuntu the pin, repository and package are separate steps. Re-running the role completes
a partial install.

## Roll-back capabilities

None. To remove the install on Ubuntu, run `rex server uninstall` if you set up a personal server,
then remove the `rex` package, `/etc/apt/sources.list.d/rex.sources`, `/etc/apt/keyrings/rex.gpg`
and `/etc/apt/preferences.d/rex`. On macOS, run `brew uninstall --cask rex-app`.

## License

GPL-2.0-or-later

## Author Information

Krishana Pal Singh Chouhan
