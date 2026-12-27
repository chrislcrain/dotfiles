# dotfiles

Platform specific dotfile configurations by way of [chezmoi](https://chezmoi.io)

## Quickstart :rocket:

### :warning: Please be aware that running the command below will trigger a script which installs platform specific binaries. Be sure you have the appropriate permissions and proceed at your own risk. You can analyze this script in the `/bin` folder for the relevant operating systems.

```sh
sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init --apply <github-username>
```

## MacOS Requirements

- `git`
- `homebrew`
- `chezmoi`
- `zsh`

_The recommended terminal editor for this configuration is [WezTerm](https://wezterm.org/) but you may use your preferred editor as well. If you do choose to use another terminal please be aware that you will be responsible for setting up your own multiplexer keybinds and you will need to ignore the file at `/dot_config/wezterm`_

## Ubuntu Requirements

_Under Construction_

## Private values

Nothing in this repo names a person, a host or an account. The values that do
(git email, SSH hosts, the OpenBao address and role) come from a secret backend
through chezmoi's generic [`secret`](https://www.chezmoi.io/reference/templates/secret-functions/)
function. With no backend configured, the files that need them are skipped and
the rest applies as is.

To use one, set a command in `~/.config/chezmoi/chezmoi.toml` so that
`<command> <args...> dotfiles` prints one JSON object. Any store works; for
OpenBao or Vault KV v2:

```toml
[secret]
command = "sh"
args = ["-c", "bao read -format=json -field=data secret/data/$0"]
```

| Key | Used for |
| --- | --- |
| `git_email`, `git_name` | `~/.config/git/config` (name defaults to the local username) |
| `ssh_hosts` | Host blocks added to `~/.ssh/config` |
| `ssh_identity_pub` | `~/.ssh/identity.pub`, the public key those hosts are pinned to |
| `bao_addr` | `BAO_ADDR` in the shell and the OpenBao agent's server address |
| `bao_role_id` | The agent's AppRole role id |
| `bao_secret_id_path` | Where the AppRole secret id lives, relative to home (default `.config/bao-agent/secret-id`) |
| `bao_agent_extra` | Extra agent config, such as `template` stanzas; `$HOME` is expanded |

Every key is optional.
