# clams-install-tester

Smoke-tests the [Clams](https://clams.tech) installers on fresh GitHub Actions runners (`windows-latest` and `ubuntu-latest`).

## What it runs

- **Windows:** `powershell -c "irm https://clams.tech/install.ps1 | iex"` then `clams --version`
- **Linux:** `curl -fsSL https://clams.tech/install.sh | sh` then `clams --version`

## Run it

Trigger **Test Clams Install** from the GitHub Actions tab, or run:

```sh
gh workflow run test.yml
```
