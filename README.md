# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for dgibbs64 repositories.

| Preset                                   | Use                                                                                                                                                                  |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `github>dgibbs64/renovate-config:base`   | Shared settings: recommended config, non-major updates grouped into one weekly PR, automerge for non-major updates and for GitHub Actions majors at least 7 days old |
| `github>dgibbs64/renovate-config:bash`   | Repos that receive shared workflow templates: extends `base` and skips the template files, which are updated at their source                                         |
| `github>dgibbs64/renovate-config:docker` | Repos that receive the Docker templates: like `bash`, and also leaves GameServerManagers image tags alone and never automerges changes to the image publish workflow |

Add a `renovate.json` to a repository:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>dgibbs64/renovate-config:bash"]
}
```

Presets live in a public repository so that public repositories can use them.
