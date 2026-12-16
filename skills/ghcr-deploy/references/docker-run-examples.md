# Linux and Windows `docker run` Templates

Always adapt these templates with the target project's real image path, container name, ports, volume mounts, and environment variables from its `Dockerfile` and `docker-compose.yml`.

Never leave `<owner>`, `<repo>`, `<app>`, or placeholder ports/volumes in user-facing output. Always write the image name in lowercase (`ghcr.io/urza/yap`, not `ghcr.io/urza/Yap`).

## Key Shell Differences

- **Linux (`bash`):** Use `\` for line breaks, `./data` (or `"$PWD/data"`) for bind mounts, and `&&` to chain commands.
- **Windows (`PowerShell`):** Use backtick `` ` `` for line breaks with **no trailing space** after the backtick. Use `"${PWD}\data"` for bind mounts. Separate sequential commands with `;` or newlines so commands work in both Windows PowerShell 5.1 and PowerShell 7+ (`&&` fails in PowerShell 5.1).
- **Windows (`cmd.exe`):** If the user asks for Command Prompt, give a single-line command with `"%cd%\data"` instead of PowerShell backticks.
- **Non-root containers:** If the `Dockerfile` uses a non-root `USER` (for example `USER app`), note whether the host bind directory needs write permissions or a named Docker volume (`-v <app>-data:/data`) instead of a host path.

---

## Linux (`bash`)

### Run latest (`main`)

```bash
docker run -d \
  --name <app> \
  --restart unless-stopped \
  -p <host_port>:<container_port> \
  -v ./data:/app/Data \
  ghcr.io/<owner>/<image>:latest
```

### Update to the newest `main` image

```bash
docker pull ghcr.io/<owner>/<image>:latest && \
docker stop <app> && \
docker rm <app> && \
docker run -d \
  --name <app> \
  --restart unless-stopped \
  -p <host_port>:<container_port> \
  -v ./data:/app/Data \
  ghcr.io/<owner>/<image>:latest
```

### Test a PR preview (`:pr<number>`)

Replace `:latest` with `:pr<number>` (for example `:pr42`). To return to `main`, run the update command above with `:latest`.

```bash
docker pull ghcr.io/<owner>/<image>:pr<number> && \
docker stop <app> && \
docker rm <app> && \
docker run -d \
  --name <app> \
  --restart unless-stopped \
  -p <host_port>:<container_port> \
  -v ./data:/app/Data \
  ghcr.io/<owner>/<image>:pr<number>
```

---

## Windows (`PowerShell`)

### Run latest (`main`)

```powershell
docker run -d `
  --name <app> `
  --restart unless-stopped `
  -p <host_port>:<container_port> `
  -v "${PWD}\data:/app/Data" `
  ghcr.io/<owner>/<image>:latest
```

Single-line form (works in both PowerShell and Command Prompt if you replace `${PWD}` with `%cd%` in `cmd.exe`):

```powershell
docker run -d --name <app> --restart unless-stopped -p <host_port>:<container_port> -v "${PWD}\data:/app/Data" ghcr.io/<owner>/<image>:latest
```

### Update to the newest `main` image

```powershell
docker pull ghcr.io/<owner>/<image>:latest
docker stop <app>
docker rm <app>
docker run -d `
  --name <app> `
  --restart unless-stopped `
  -p <host_port>:<container_port> `
  -v "${PWD}\data:/app/Data" `
  ghcr.io/<owner>/<image>:latest
```

### Test a PR preview (`:pr<number>`)

Replace `:latest` with `:pr<number>` (for example `:pr42`). To return to `main`, run the update block above with `:latest`.

```powershell
docker pull ghcr.io/<owner>/<image>:pr<number>
docker stop <app>
docker rm <app>
docker run -d `
  --name <app> `
  --restart unless-stopped `
  -p <host_port>:<container_port> `
  -v "${PWD}\data:/app/Data" `
  ghcr.io/<owner>/<image>:pr<number>
```
