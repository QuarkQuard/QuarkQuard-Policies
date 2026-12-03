# Contributing to [PROJECT_NAME]

Thank you for your interest in contributing.

## Before you start

- Review open issues and pull requests to avoid duplicating existing work.
- For substantial changes, open an issue first to discuss the proposed approach.
- Do not publish secrets, access tokens, passwords, private keys, or personal data.
- Report undisclosed security vulnerabilities according to `SECURITY.md`, not through a public issue.

## Contribution workflow

1. Fork the repository.
2. Create a dedicated branch, such as `feature/short-description`.
3. Follow the project's existing conventions and style.
4. Add or update tests when a change affects behavior.
5. Run the relevant local checks.
6. If the project requires DCO sign-off, sign each commit:

   ```bash
   git commit -s -m "Describe the change"
   ```

7. Open a pull request explaining what changed and why.

## Developer Certificate of Origin

A project uses the Developer Certificate of Origin (DCO) only if its repository explicitly requires it. When required, every submitted commit must contain a valid `Signed-off-by` line. See the project's `DCO.md` or linked DCO policy for details.

The DCO does not replace the project's license. Refer to the `LICENSE` file in the specific repository.

## Checks

For Rust projects, common checks include:

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```

If the project defines different CI checks or workflows, follow the instructions in its README and workflow configuration.

## Style

- Rust code should be formatted with `cargo fmt` and checked with `cargo clippy`.
- Commit messages and code comments should preferably be written in English for accessibility to an international community, unless the project documents another convention.

## Code of Conduct

By participating in the project, you agree to follow its published Code of Conduct.
