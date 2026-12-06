# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for dgibbs64 repositories.

| Preset                                      | Use                                                                                                                                                                                                                            |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `github>dgibbs64/renovate-config:base`      | Shared settings: recommended config without the Dependency Dashboard issue, non-major updates grouped into one weekly PR, automerge for non-major updates and for GitHub Actions majors at least 7 days old                    |
| `github>dgibbs64/renovate-config:bash`      | Repos that receive shared workflow templates: extends `base` and skips the template files, which are updated at their source                                                                                                   |
| `github>dgibbs64/renovate-config:docker`    | Repos that receive the Docker templates: like `bash`, and also leaves GameServerManagers image tags alone and never automerges changes to the image publish workflow                                                           |
| `github>dgibbs64/renovate-config:ansible`   | Repos that receive the Ansible templates: skips the synced template files, leaves GameServerManagers image tags alone and never automerges image updates; keeps the Dependency Dashboard, where image majors wait for approval |
| `github>dgibbs64/renovate-config:go`        | Repos that receive the Go templates: skips the synced template files                                                                                                                                                           |
| `github>dgibbs64/renovate-config:nodejs`    | Repos that receive the Node.js templates: skips the synced template files                                                                                                                                                      |
| `github>dgibbs64/renovate-config:terraform` | Repos that receive the Terraform templates: skips the synced template files and never automerges provider or module updates                                                                                                    |

Add a `renovate.json` to a repository:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>dgibbs64/renovate-config:bash"]
}
```

Presets live in a public repository so that public repositories can use them.
