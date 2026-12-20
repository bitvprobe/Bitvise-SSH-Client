# Bitvise SSH Client 9.69 Download for Windows (x64)

![version](https://img.shields.io/badge/version-9.69-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4) ![installer](https://img.shields.io/badge/installer-27.9_MB_EXE_installer-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Introduction

**Bitvise SSH Client** is an SSH2 client for Windows with a terminal, a graphical SFTP pane, command-line SFTP for scripts, port forwarding and a key manager, packaged as one signed installer that is free to use in any environment.

<p align="center">
  <a href="https://github.com/bitvixa/BitviseSSHClient/releases/tag/9.69" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-Bitvise_SSH_Client_9.69_%C2%B7_27.9_MB_EXE_installer-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download Bitvise SSH Client">
  </a>
</p>

| | |
|---|---|
| **Version** | 9.69 (16 November 2026) |
| **OS** | Windows 11, Windows 10, Windows 8.1, Windows 7 |
| **License** | Free of charge, including commercial use; paid licence optional |
| **Size** | 27.9 MB (EXE installer) |
| **SHA-256** | published in the release assets |

## Key Features

The client opens an SSH2 connection and gives you three things at once: a terminal, a file browser and a forwarding panel. The terminal emulates xterm, VT100 and several other types, handles UTF-8 and 256 colours, and keeps a scrollback buffer that can be searched. The SFTP pane sits next to it in the same window, so a config file can be edited in the terminal and uploaded without switching applications.

Port forwarding covers local, remote and dynamic modes. A local forward maps a remote database port to `localhost`, a remote forward exposes a service on your machine to the server, and a dynamic forward turns the connection into a SOCKS proxy for a browser or a tool that has no proxy support of its own. Profiles store all of it, per host, and can be launched from the command line.

The command-line tool `sftpc` runs SFTP transfers from scripts and scheduled tasks. It reads the same `.bscp` profile the GUI uses, so credentials and host keys are configured once:

```
sftpc profile=C:\Scripts\daily.bscp
cd /var/backups
lcd D:\incoming
get *.tar.gz
```

Client keys live in the Client Key Manager, which generates, imports and exports key pairs in OpenSSH and PuTTY formats. Public key authentication works against OpenSSH servers, network appliances and Git servers; the client can also act as an SFTP bridge in front of an FTP-only server.

Version 9.69 fixes SFTP compatibility with servers that enforced stricter checks after 9.67, including AIX and Diplomat MFT, and changes protocol error handling so a bad SFTP response closes only that channel instead of the whole SSH session.

Licensing is the part people ask about. The client is free of charge in all environments, commercial included, without a connection limit. A paid licence adds support commitments and indemnification; it is not required to use the software at work. The SSH Server is a separate product with its own licence.

## Works with

| | |
|---|---|
| OS | Windows 11, Windows 10, Windows 8.1, Windows 7 |
| Architecture | x86 installer, runs on x64 and ARM64 Windows |
| RAM | 128 MB free |
| Disk | ~90 MB installed |
| Protocols | SSH2, SFTP, SCP, port forwarding, SOCKS |
| Rights | Administrator to install; standard user to connect |

## Install

1. Run `BvSshClient-Inst.exe`.
2. Accept the licence terms. The installer asks whether to install for all users or the current one; all users is the usual choice on a shared machine.
3. Keep the default folder unless a policy says otherwise.
4. Finish the wizard. A Start menu entry and, optionally, a desktop shortcut are created.
5. Start **Bitvise SSH Client**, enter host and port, choose password or public key, and press **Log in**.

## Silent install

The installer accepts the licence and runs without a wizard when `-acceptEULA` is passed:

```cmd
BvSshClient-Inst.exe -acceptEULA
```

That installs to `C:\Program Files\Bitvise SSH Client` for all users and returns to the prompt. For a scripted rollout, run it from an elevated shell and check the exit code; a non-zero value means the installer could not write to Program Files or the policy blocked it.

## Verify the download

```powershell
Get-FileHash .\BvSshClient-Inst.exe -Algorithm SHA256
Get-AuthenticodeSignature .\BvSshClient-Inst.exe | Select-Object Status, SignerCertificate
```

The hash must match `SHA256SUMS.txt` from the release assets, and the signature must be valid and issued to Bitvise. A repacked SSH client is a serious risk: it sees every credential typed into it.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Connection refused on port 22 | Server firewall or SSH not running | Test with `Test-NetConnection host -Port 22` |
| Host key mismatch warning | Server was reinstalled or the key changed | Verify the fingerprint out of band, then update the profile |
| Public key rejected | Key not in `authorized_keys`, or wrong format | Export as OpenSSH and re-upload |
| Terminal shows boxes instead of characters | Encoding mismatch | Set UTF-8 in the terminal settings and in the server locale |
| `sftpc` fails in Task Scheduler | Profile path or key not accessible to the service account | Store the profile under a path the account can read |
| Dynamic forward does not proxy | Application ignores SOCKS | Configure the app explicitly for `localhost:1080` |

## FAQ

**Can we use it at work for free?** Yes. The client is free of charge in all environments, including commercial ones; a paid licence adds support and indemnification, not permission.

**Does it include the SSH server?** No. Bitvise SSH Server is a separate product with separate licensing.

**Can it script file transfers?** Yes, through `sftpc` and the same profile files the GUI saves.

**Does it support OpenSSH keys?** It imports and exports OpenSSH and PuTTY key formats through the Client Key Manager.

Run the installer with `-acceptEULA`, open the Client Key Manager to import the key, and connect to the first host.
