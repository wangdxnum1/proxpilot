# AGENTS.md

## Git push fails in AI agent sandbox with Schannel/credential errors

If `git push` (or `git ls-remote`) fails with `schannel: AcquireCredentialsHandle failed: SEC_E_NO_CREDENTIALS (0x8009030e)` or `could not read Username for 'https://github.com'` from an AI agent session in this sandbox, use the Windows-installed Git with OpenSSL instead of the sandbox's git on `PATH`.

- Sandbox git (`.../winuxcmd/usr/bin/git.exe`, niugit 2.56) is compiled without an OpenSSL backend: `-c http.sslBackend=openssl` is ignored, and shell-spawned credential helpers fail with `couldn't create signal pipe, Win32 error 5`. It cannot push over HTTPS here.
- `GIT_SSL_BACKEND=openssl` alone is also ignored (global config forces `http.sslbackend=schannel`).

Verified recipe (tested on this project, `main` branch):

```bash
TOKEN=$(gh auth token)
GIT_TERMINAL_PROMPT=0 "/c/Program Files/Git/cmd/git.exe" -C "$(pwd)" \
  -c http.sslBackend=openssl -c credential.helper= \
  push "https://wangdxnum1:${TOKEN}@github.com/wangdxnum1/proxpilot.git" main:main
```

`/c/Users/Tim/AppData/Local/UGit/app-5.55.1/resources/app/git/cmd/git.exe` works too. Embed the token only via `$(gh auth token)` — never print or commit it. Use an explicit `local:remote` refspec with a URL remote. For details see the Hindsight memory note "Git push in AI agent sandbox: Schannel failure and Windows Git + OpenSSL workaround".
