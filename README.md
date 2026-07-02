# KeePassXC SSH Agent Setup

This repository provides guidance for enabling KeePassXC SSH agent integration on Ubuntu and Windows.

## Overview

KeePassXC can act as an SSH agent to manage private keys and provide secure SSH authentication. Follow the platform-specific steps below to enable SSH agent support and handle common issues.

## Ubuntu

### Prerequisites

- Ubuntu 20.04 or later.
- KeePassXC installed from the official repository or package manager.
- `openssh-client` installed.

### 1. KeePassXC is installed via Snap (Sandboxing Issue)

The Snap version of KeePassXC is isolated from the system. It cannot communicate with your user session's `ssh-agent` socket by default.

The Fix: The simplest and cleanest solution is to switch to the official PPA (Ubuntu APT package), which does not have sandboxing restrictions. Run the following commands:

```bash
sudo snap remove keepassxc
sudo add-apt-repository ppa:phoerious/keepassxc
sudo apt update
sudo apt install keepassxc
```

If you already have KeePassXC installed from a different source, this will update it to the PPA version.

### 2. Launch KeePassXC

Open KeePassXC from the application menu:

### 3. Enable SSH Agent Support in KeePassXC

1. Go to `Tools` → `Settings`.
2. Select `SSH Agent`.
3. Check `Enable SSH Agent integration`.
4. Save settings.

![KeePassXC SSH Agent settings](./images/keepassxc-ssh-agent-settings-ubuntu.png)

### 4. Configure SSH Key Entry

1. Open or create an entry for your SSH key.
2. In the entry details, go to the `SSH Agent` tab.
3. Enter the `Key file` path or attach a key file.
4. Enable `Use SSH Agent` for that entry.
5. Save the entry.

![KeePassXC SSH key entry placeholder](./images/keepassxc-ssh-entry-ubuntu.png)

### 5. Start KeePassXC and Confirm Agent

After enabling SSH Agent integration:

- Ensure KeePassXC remains running.
- Unlock the database.
- Add or unlock the SSH key entry.

In a terminal, check the agent socket:

```bash
echo "$SSH_AUTH_SOCK"
ssh-add -L
```

If the key is loaded, `ssh-add -L` will list the public key.

## Known Ubuntu Issues

### `GNOME Keyring` is overriding the socket

- Ubuntu’s default desktop environment uses `GNOME Keyring`, which often intercepts the `SSH_AUTH_SOCK` variable and breaks KeePassXC's agent injection.
- The Fix: Force KeePassXC to override the socket with a static, dedicated path.
- Open KeePassXC and go to `Tools` → `Settings` → `SSH Agent`.
- Check `Enable SSH Agent integration`.
- Select `Use a customized socket path` and paste: `~/.ssh/ssh-agent.sock`
- Open your shell configuration file `(~/.bashrc or ~/.zshrc)` and add the following line at the bottom:
- GNOME Keyring may start as the default SSH agent and override `SSH_AUTH_SOCK`.
- Disable the SSH component of GNOME Keyring by editing `~/.config/autostart/gnome-keyring-ssh.desktop` and setting `X-GNOME-Autostart-enabled=false`, or remove the `ssh` autostart entry.
- Log out and back in, then restart KeePassXC.

```bash
export SSH_AUTH_SOCK="$HOME/.ssh/ssh-agent.sock"
```

- Save the file, restart KeePassXC, and reload your terminal with `source ~/.bashrc`

### `SSH_AUTH_SOCK` is empty or not exported

- Ensure KeePassXC is started from the desktop environment session if using graphical login.
- If KeePassXC is started from a terminal, export the socket path in that shell session.

### Multiple SSH agents running

- Confirm no other SSH agent is conflicting by running `ps -e | grep ssh-agent`.
- Kill redundant agents and restart KeePassXC.

### WSL-specific issues

- KeePassXC on Windows does not automatically share the SSH agent socket with WSL.
- Use an external SSH agent within WSL or configure `SSH_AUTH_SOCK` manually.

### Force a Static Socket in Your Shell

- Ubuntu's default desktop environment frequently resets or conflicts with the `SSH_AUTH_SOCK` variable.
- Setting a permanent, static path ensures your terminal always points to the correct location.
- Open your terminal's configuration file:

```bash
nano ~/.bashrc
```

- Scroll to the absolute bottom of the file and add this exact block:

```bash
# Ensure a local SSH agent socket exists
export SSH_AUTH_SOCK="$HOME/.ssh/ssh-agent.sock"
if [ ! -S "$SSH_AUTH_SOCK" ]; then
    eval "$(ssh-agent -a "$SSH_AUTH_SOCK")" > /dev/null
fi
```

- Save and close the file (Press Ctrl+O, Enter, then Ctrl+X).
- Reload your terminal configuration:

```bash
source ~/.bashrc
```

### Troubleshooting

- If KeePassXC is not injecting keys, verify the entry is unlocked and the database is open.
- If `ssh-add -L` returns `The agent has no identities`, reopen the key entry or re-add the key.
- If the agent settings appear disabled after restart, re-enable them under `Tools` → `Settings` → `SSH Agent`.

---

## Windows

### Prerequisites

- Windows 10 or later.
- KeePassXC installed from the official installer.
- OpenSSH client available in Windows Features or via Git for Windows.

### 1. Install KeePassXC

Download KeePassXC from the official site and install it.

### 2. Launch KeePassXC

Open KeePassXC from the Start menu.

### 3. Enable SSH Agent Support in KeePassXC

1. Go to `Tools` → `Settings`.
2. Select `SSH Agent`.
3. Check `Enable SSH Agent integration`.
4. Save and close the dialog.

### 4. Configure SSH Key Entry

1. Open or create the entry for your SSH key.
2. Go to the `SSH Agent` tab.
3. Provide the SSH key file or select the key from the entry.
4. Enable `Use SSH Agent`.
5. Save the entry.

### 5. Use the SSH Agent

- Keep KeePassXC running and your database unlocked.
- Use `ssh` from Windows PowerShell or Command Prompt.
- Confirm the agent is active:

```powershell
ssh-add -L
```

### Known Windows Issues

- Agent path or socket issues:
  - Windows uses a named pipe for SSH agent communication, so `SSH_AUTH_SOCK` may not behave like Linux.
  - Use Windows-native OpenSSH in PowerShell or Command Prompt for best compatibility.
- KeePassXC is not recognized as the SSH agent:
  - Disable other SSH agents such as Pageant or Git Bash agent if they are running.
  - Restart KeePassXC after closing other SSH agent processes.
- SSH keys not loading after reboot:
  - Ensure KeePassXC is launched and the database unlocked after each login.
  - Consider enabling KeePassXC autostart if you want the agent available immediately.

### Troubleshooting

- If `ssh-add -L` returns no identities, re-open the key entry and ensure it is set to use the SSH agent.
- If the key is still not available, restart KeePassXC and verify `Settings` → `SSH Agent` is enabled.
- If using Git Bash, prefer the Windows OpenSSH client rather than the Git Bash agent for KeePassXC integration.

---

## Git SSH

To use a Git SSH key stored inside KeePassXC, you need to configure your SSH client to talk to the KeePassXC agent, and then tell Git to use SSH instead of HTTPS.

### Here is the complete step-by-step setup

### Configure the SSH Key Entry in KeePassXC

1. Open KeePassXC and open your database.
1. Select your existing Git entry (or create a new one).
1. Click the **SSH Agent* tab on the left menu of the entry editor.
1. Check **Enable SSH Agent** for this entry.
1. Choose your private key source (either Attachment if uploaded to the entry, or External file).
1. Under **Key scheduling**, check both:
    - Add key to agent when database is opened/unlocked
    - Remove key from agent when database is closed/locked
1. Save the entry.

### Configure Git to Always Use the Agent Socket

Because you configured a static socket path in the previous steps (`~/.ssh/ssh-agent.sock`), you need to tell SSH to always look for it, even when Git invokes it in the background.

1. Open or create your user SSH config file

```bash
nano ~/.ssh/config
```

2. Add the following lines to the top of the file to force all SSH connections (including GitHub, GitLab, etc.) to use your KeePassXC socket

```text
Host *
    IdentityAgent ~/.ssh/ssh-agent.sock
```

3. Save and close the file (`Ctrl+O`, `Enter`, then `Ctrl+X`).

4. Test the Connection

Ensure your KeePassXC database is unlocked, then test your connection directly to your Git host:

- For GitHub: `ssh -T git@github.com`
- For GitLab: `ssh -T git@gitlab.com`

If successful, you will see a success message like:

`Hi username! You've successfully authenticated, but GitHub does not provide shell access.`

You can now run `git pull`, `git push`, or `git fetch` seamlessly without ever typing your SSH key passphrase.

### Common Git-related issues

- `Permission denied (publickey)`:
  - Ensure KeePassXC is open and the relevant SSH key entry is unlocked.
  - Confirm the remote URL is using `git@github.com` or `git@gitlab.com`.
  - Run `ssh -T git@github.com` or `ssh -T git@gitlab.com` to test connectivity.
- Multiple SSH agents active:
  - Disable or kill other agents such as Pageant or Git Bash agent.
  - Restart KeePassXC so it can provide the active SSH agent.
- Using Windows Git Bash:
  - Prefer Windows OpenSSH and avoid mixing Git Bash's own SSH agent with KeePassXC.

---

## General Notes

- KeePassXC must remain open and the relevant database unlocked for SSH key access.
- If you use browser-based SSH or other external tools, ensure they are pointed to the same SSH agent.

---

## License

This README is intended as setup guidance only.
