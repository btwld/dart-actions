# Private Git dependencies

This action configures Git so `dart pub get` and `flutter pub get` can fetch
private dependencies over HTTPS. It requests a short-lived GitHub App token
with read-only access to the contents of the repositories you list.

## Setup

1. Give your GitHub App read-only access to repository contents and install it
   on the dependency repositories.
2. Store the App ID in an Actions variable and the private key in an Actions
   secret. Limit access to the private repositories that run the workflow.
3. Replace the variable and secret names, owner, and repository names in the
   example with your own values.

## Usage

```yaml
- uses: actions/checkout@v4

- name: Read private dependencies
  uses: btwld/dart-actions/private-deps@main
  with:
    app-id: ${{ vars.DEPENDENCY_APP_ID }}
    private-key: ${{ secrets.DEPENDENCY_APP_PRIVATE_KEY }}
    owner: example-org
    repositories: example-package

- run: dart pub get --enforce-lockfile
```

Include transitive dependencies in the repository list.

```yaml
    repositories: |
      example-package
      shared-library
```

## Limits

- GitHub does not pass secrets to pull requests from forks, so those runs
  cannot read private repositories. The action fails with a clear message.
- Give the secret only to private consumer repositories. A public repository
  that holds it exposes private code to anyone who can change its workflows.
- The token is revoked when the job ends. Before running untrusted code,
  remove both authorization headers from Git's global configuration for each
  dependency repository.

  ```bash
  git config --global --unset-all http.https://github.com/example-org/example-package.extraheader || true
  git config --global --unset-all http.https://github.com/example-org/example-package.git.extraheader || true
  ```
