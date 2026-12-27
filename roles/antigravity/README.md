# kpsinghchouhan.developer_roles.antigravity

Installs [Antigravity CLI](https://antigravity.google/) (`agy`) on Ubuntu and macOS, and the
[Antigravity app](https://antigravity.google/download) on macOS.

## Supported platforms

| Platform | Antigravity CLI                                                       | Antigravity app                                  |
| -------- | --------------------------------------------------------------------- | ------------------------------------------------ |
| Ubuntu   | Official install script, into `~/.local/bin/agy` (runs as user)       | Not installed                                    |
| macOS    | `community.general.homebrew_cask` (runs as user)                      | `community.general.homebrew_cask` (runs as user) |

There is no apt repository for Antigravity CLI. On Ubuntu the role downloads the official
install script to `~/.cache/antigravity/install.sh`, runs it with `--dir`, and removes it again.
The script checks the SHA-512 of the download, installs the `agy` binary, then runs `agy install`
to configure the shell environment. The role runs the script only when `agy` is not yet in
`antigravity_cli_install_dir`.

## Requirements

- `community.general` collection (declared as a collection dependency), for Homebrew on macOS.
- Homebrew already installed on macOS hosts.
- On Ubuntu: a 64-bit (x86_64 or arm64) glibc host with `bash`, `curl` or `wget`, `tar` and
  `sha512sum`, and internet access to `antigravity.google` and the download host the script uses.
  No privilege escalation is needed.
- Facts gathered for the play (`gather_facts: true`, the default). The role uses `os_family` and
  `env`.

## Role Variables

| Variable                             | Default                                     | Description                                                                         |
| ------------------------------------ | ------------------------------------------- | ----------------------------------------------------------------------------------- |
| `antigravity_cli_package_state`      | `"present"`                                 | `present` or `latest`. Use `latest` to upgrade an existing CLI. macOS only.         |
| `antigravity_cli_install_script_url` | `"https://antigravity.google/cli/install.sh"` | URL of the official install script. Ubuntu only.                                  |
| `antigravity_cli_install_dir`        | `"{{ ansible_facts['env']['HOME'] }}/.local/bin"` | Directory the script installs `agy` into. Ubuntu only.                        |
| `antigravity_app_install`            | `true`                                      | Install the Antigravity app. macOS only.                                            |
| `antigravity_app_package_state`      | `"present"`                                 | `present` or `latest`. Use `latest` to upgrade an existing app. macOS only.         |

All variables are validated by `meta/argument_specs.yml`.

On macOS the CLI is the `antigravity-cli` cask and the app is the `antigravity` cask. The
Homebrew CLI has its self-update turned off, so set `antigravity_cli_package_state: latest` to
upgrade it on each run. On Ubuntu the CLI updates itself in the background, so the role does not
upgrade it.

The facts are gathered as the connecting user, so with `become: true` on the play the default
`antigravity_cli_install_dir` is root's home. Set it explicitly in that case.

## Tags

| Tag                   | Purpose                                   |
| --------------------- | ----------------------------------------- |
| `install`             | Run the install tasks.                    |
| `antigravity_install` | Run the install tasks of this role only.  |

## Dependencies

None.

## Example Playbook

```yaml
- name: Install developer tools
  hosts: workstations
  roles:
    - role: kpsinghchouhan.developer_roles.gh
    - role: kpsinghchouhan.developer_roles.antigravity
      antigravity_app_install: false
```

The role does not sign in to Antigravity. Run `agy` once on the host and follow the Google
sign-in prompts. On Ubuntu, make sure `~/.local/bin` is on `PATH`.

## Role Idempotency

True. A second run with the same variables reports no changes, unless a package state is
`latest` and a newer release is available. Check mode is supported.

## Role Atomicity

False. On Ubuntu the script download and run are separate steps, and on macOS the CLI and app are
separate casks. Re-running the role completes a partial install.

## Roll-back capabilities

None. To remove the install on Ubuntu, delete `~/.local/bin/agy` and `~/.cache/antigravity`, and
any lines `agy install` added to your shell profile. On macOS, run
`brew uninstall --cask antigravity-cli antigravity`.

## License

GPL-2.0-or-later

## Author Information

Krishana Pal Singh Chouhan
