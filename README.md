# secuority-templates

Template files used by [secuority-cli](https://github.com/scottlz0310/secuority-cli) –
GitHub Actions workflows, pre-commit hooks, and config files for multi-language projects.

## Structure

```
<language>/
  base/          # default templates
    workflows/   # GitHub Actions workflows
  strict/        # stricter variant (where available)
common/
  base/          # language-agnostic files (.gitignore, ISSUE_TEMPLATE, etc.)
```

## Supported Languages

| Language   | Workflows | Config files |
|------------|-----------|-------------|
| Python     | ✅ | pyproject.toml, .pre-commit-config.yaml |
| Node/TS    | ✅ | biome.json, tsconfig.json |
| Rust       | ✅ | Cargo.toml, rustfmt.toml, deny.toml |
| Go         | ✅ | .golangci.yml |
| C#         | ✅ | .editorconfig, Directory.Build.props |
| C++        | ✅ | .clang-format, .clang-tidy, CMakeLists.txt |
| Java       | 🚧 | (coming soon) |

## Usage

Templates are fetched automatically by `secuority-cli` at runtime.
You can also browse and copy them manually.
