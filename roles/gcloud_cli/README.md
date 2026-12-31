# kpsinghchouhan.developer_roles.gcloud_cli

Installs [Google Cloud CLI](https://cloud.google.com/sdk/docs/install) (`gcloud`).

## Supported platforms

| Platform | Package installation                                                          |
| -------- | ----------------------------------------------------------------------------- |
| Ubuntu   | `ansible.builtin.apt` from the Google Cloud apt repository (needs `become`)   |
| macOS    | `community.general.homebrew_cask` (`gcloud-cli`, runs as user)                |

On Ubuntu the role uses `ansible.builtin.deb822_repository` to add the Google Cloud apt repository
as `/etc/apt/sources.list.d/google-cloud-cli.sources` and its ASCII-armored signing key as
`/etc/apt/keyrings/google-cloud-cli.asc`, then installs the `google-cloud-cli` package.

On macOS the `gcloud-cli` Homebrew cask installs `gcloud`, `gsutil`, `bq`,
`docker-credential-gcloud`, and `git-credential-gcloud` into the Homebrew prefix, along with shell
completions.

## Requirements

- `community.general` collection (declared as a collection dependency), for Homebrew on macOS.
- On macOS: Homebrew already installed.
- On Ubuntu: privilege escalation, `python3-debian` (needed by `ansible.builtin.deb822_repository`),
  and internet access to `packages.cloud.google.com`.
- Facts gathered for the play (`gather_facts: true`, the default). The role uses `os_family`.

## Role Variables

| Variable                      | Default                                                   | Description                                                         |
| ----------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------- |
| `gcloud_cli_package_state`    | `"present"`                                               | `present` or `latest`. Use `latest` to upgrade an existing install. |
| `gcloud_cli_apt_keyring_url`  | `"https://packages.cloud.google.com/apt/doc/apt-key.gpg"` | URL of the apt signing key. Ubuntu only.                            |
| `gcloud_cli_apt_repo_url`     | `"https://packages.cloud.google.com/apt"`                 | URL of the apt repository. Ubuntu only.                             |
| `gcloud_cli_apt_repo_name`    | `"google-cloud-cli"`                                      | Name of the apt source and keyring files. Ubuntu only.              |
| `gcloud_cli_apt_repo_channel` | `"cloud-sdk"`                                             | Suite of the apt repository. Ubuntu only.                           |

All variables are validated by `meta/argument_specs.yml`.

## Updates

On Ubuntu, Google Cloud CLI is upgraded with the other apt packages, or by this role with
`gcloud_cli_package_state: latest`. On macOS the cask is marked `auto_updates`, so when
`gcloud_cli_package_state: latest` the role passes `greedy: true` to Homebrew.

## Tags

| Tag                  | Purpose                                  |
| -------------------- | ---------------------------------------- |
| `install`            | Run the install tasks.                   |
| `gcloud_cli_install` | Run the install tasks of this role only. |

## Dependencies

None.

## Example Playbook

```yaml
- name: Install Google Cloud CLI
  hosts: workstations
  roles:
    - role: kpsinghchouhan.developer_roles.gcloud_cli
```

## After the install

The role does not authenticate with Google Cloud. Run `gcloud init` once on the host to sign in
and configure a default project.

On macOS, to use additional binary components installed via `gcloud`, add
`"$HOMEBREW_PREFIX/share/google-cloud-sdk/bin"` to your `PATH`:

```bash
export PATH="$HOMEBREW_PREFIX/share/google-cloud-sdk/bin:$PATH"
```

## Role Idempotency

True. A second run with the same variables reports no changes, unless
`gcloud_cli_package_state: latest` and a newer release is available. Check mode is supported.

## Role Atomicity

False. On Ubuntu the signing key, repository, and package are separate steps. A failed run can
leave the repository configured without the package installed; re-running the role completes it.

## Roll-back capabilities

None. To remove the install on Ubuntu, remove the `google-cloud-cli` package,
`/etc/apt/sources.list.d/google-cloud-cli.sources`, and `/etc/apt/keyrings/google-cloud-cli.asc`.
On macOS, run `brew uninstall --cask gcloud-cli`.

## License

GPL-2.0-or-later

## Author Information

Krishana Pal Singh Chouhan
