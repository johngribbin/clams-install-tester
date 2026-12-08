# windows-tester

Smoke-tests the Windows PowerShell installer for [Clams](https://clams.tech) on a fresh GitHub Actions `windows-latest` runner.

## What it runs

1. `powershell -c "irm https://clams.tech/install.ps1 | iex"`
2. Adds `%USERPROFILE%\.clams\bin` to `PATH`
3. Verifies `clams --version`

## Run it

Trigger **Test Windows Install** from the GitHub Actions tab, or run:

```sh
gh workflow run test.yml -R johngribbin/windows-tester
```
