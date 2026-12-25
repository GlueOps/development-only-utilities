# remote-access

`remote-access.sh` opens a temporary, key-only SSH session on a Linux box that only has
outbound internet, using [tailcat](https://github.com/tailscale/tailcat). It needs no
`sshd`, no package manager and no root, and it removes everything it created when you
press Ctrl+C.

It is the remote half of a pair. The connecting side generates an SSH key pair and a
tailcat key for one session, gives you a command to paste on the remote box, and then
connects with `tailcat ssh`:

```bash
curl -fsSL https://raw.githubusercontent.com/GlueOps/development-only-utilities/<commit sha>/tools/remote-access/remote-access.sh \
  | PUBKEY="ssh-ed25519 AAAA..." TAILKEY_B64="..." ALLOW="nodekey:..." sh
```

Always fetch it by **commit SHA**, not from `main` or a tag: the box runs whatever the
URL returns, and only a SHA can never change.

## What it does

1. Downloads a fixed tailcat version for the box's architecture and checks it against
   that release's `checksums.txt` (this catches a bad download, not a replaced release).
2. Starts `tailcat serve ... ssh`, authorizing only the public key in `PUBKEY`.
3. As root, runs the session as a throwaway account that is deleted on exit. Otherwise
   it runs as the current user.

## Environment variables

| Variable | Required | Meaning |
|---|---|---|
| `PUBKEY` | yes | The OpenSSH public key line to authorize. |
| `TAILKEY_B64` | yes | Base64 of a tailcat server key file (`tailcat genkey --fixed-region`), so the address is known in advance. |
| `ALLOW` | no, but recommended | A tailcat client node key (`nodekey:...`); only that client can reach the session. Without it the SSH key is the only gate. |
| `GRANT_SUDO` | no | `1` gives the throwaway account passwordless sudo. Root only. Default: no sudo. |

## Good to know

- Linux only, on x86_64, aarch64 or armv7l. Needs `curl`, `tar`, `sha256sum` and
  `base64`; as root also `useradd` and `runuser`.
- Whoever holds the matching private key (and, with `ALLOW`, the matching tailcat client
  key) gets a shell. Treat the pasted command as a secret: it contains the session's
  tailcat key.
- Cleanup runs on exit and Ctrl+C. It does not run if the script is killed outright or
  the terminal is closed under it. That leaves the temporary directory with the session
  key and, as root, the throwaway account (plus its sudoers file with `GRANT_SUDO=1`),
  so end sessions with Ctrl+C.
- The pasted command, session key included, stays in the remote shell's history.
