# Security Policy

## Reporting a Vulnerability

Do not open a public GitHub issue for security vulnerabilities.

Please report vulnerabilities privately to the maintainers of `bloody-checks`.

Include as much of the following as you can:

- A description of the issue and its potential impact
- Affected package(s), file path(s), and commit or version
- Steps to reproduce or a minimal proof of concept
- Any suggested fix or mitigation

## Security Notes

- **Pure core (`bloody_checks`):** `packages/core` declares `caps: []` and performs no ambient host I/O on its own; filesystem, process, and task effects are passed explicitly by callers via Blood's effect system.
- **CLI (`bloody_checks.cli`):** `packages/cli` declares minimal explicit capabilities: `caps: [.Env, .Fs, .Process, .Stdio, .Scheduler]`. It requests no network (`.Net`), database (`.Db`), or FFI access.
- **Check execution:** `[[check]]` commands in `bloody-checks.toml` execute local shell commands configured by the repository owner. Only run `bloody-checks` on trusted repositories and configs.
