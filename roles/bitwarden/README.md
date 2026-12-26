# kpsinghchouhan.developer_roles.bitwarden

Installs the [Bitwarden](https://bitwarden.com/download/) password manager desktop app on macOS.

## Supported platforms

| Platform | Package installation                             |
| -------- | ------------------------------------------------ |
| macOS    | `community.general.homebrew_cask` (runs as user) |

The role fails on any other platform.

The `bitwarden` cask installs `/Applications/Bitwarden.app`. It needs macOS 13 or later and no sudo.

## Requirements

- `community.general` collection (declared as a collection dependency), for Homebrew.
- Homebrew already installed.
- Facts gathered for the play (`gather_facts: true`, the default). The role uses `os_family`.

## Role Variables

| Variable                  | Default     | Description                                                         |
| ------------------------- | ----------- | ------------------------------------------------------------------- |
| `bitwarden_package_state` | `"present"` | `present` or `latest`. Use `latest` to upgrade an existing install. |

All variables are validated by `meta/argument_specs.yml`.

## Updates

Bitwarden updates itself, so `present` is enough for most hosts. Homebrew marks the cask as
`auto_updates` and skips it when it checks for upgrades. With `bitwarden_package_state: latest`
the role passes `greedy: true`, so Homebrew upgrades Bitwarden when its cask has a newer version.

## First launch

The role does not sign in or configure the vault. Open Bitwarden and log in with your account.
To use the Safari autofill extension or unlock with Touch ID, turn them on in the app's settings.

## Dependencies

None.

## Example Playbook

```yaml
- name: Install desktop apps
  hosts: workstations
  roles:
    - role: kpsinghchouhan.developer_roles.bitwarden
      when: ansible_facts['os_family'] == 'Darwin'
```

## Role Idempotency

True. A second run with the same variables reports no changes, unless
`bitwarden_package_state: latest` and Homebrew has a newer version. Check mode is supported.

## Role Atomicity

True. The role installs one cask.

## Roll-back capabilities

None. To remove Bitwarden, run `brew uninstall --cask bitwarden`. Local data in
`~/Library/Application Support/Bitwarden` is left in place. To remove that too, run
`brew uninstall --zap --cask bitwarden`.

## License

GPL-2.0-or-later

## Author Information

Krishana Pal Singh Chouhan
