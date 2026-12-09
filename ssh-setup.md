This walkthrough assumes **Windows running the ChatGPT desktop app** and a **Raspberry Pi running 64-bit Raspberry Pi OS** on the same network. It uses `codex-pi` as the SSH alias, `codex` as the Pi user, and `/home/codex/projects/smoke-test` as the first remote project. The `codex` user will run without administrator privileges.

## 1. Create an SSH key on Windows

Open PowerShell and check that OpenSSH is available.

```powershell
ssh -V
```

If Windows can’t find `ssh`, open **Settings**, search for **Optional features**, and install **OpenSSH Client**. Then reopen PowerShell.

Create a dedicated key for this host. If the key file already exists, reuse it or choose a new name when prompted. Keep the key passphrase.

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.ssh" | Out-Null
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\id_ed25519_codex_pi" -C "codex-pi"
Get-Content "$env:USERPROFILE\.ssh\id_ed25519_codex_pi.pub"
```

Copy the single line starting with `ssh-ed25519`. That’s the **public** key you’ll put on the Pi. The file without `.pub` is the private key and stays on Windows. [Microsoft’s OpenSSH key guide](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement)

## 2. Prepare the Pi and enable SSH

**If Raspberry Pi OS is already installed**, keep your installation. Open a terminal on the Pi as your existing administrator and run:

```bash
sudo systemctl enable --now ssh
getconf LONG_BIT
uname -m
hostname -I
```

Expect `64` and `aarch64`. Note the Pi’s LAN address from `hostname -I`.

**If you’re starting from a blank card**, use [Raspberry Pi Imager](https://www.raspberrypi.com/software/). Select your Pi model and **Raspberry Pi OS Lite (64-bit)**. Select the intended storage device carefully since Imager erases it. In **Customisation**, set the hostname to `codex-pi`, create an initial administrator such as `piadmin`, and configure Wi-Fi if needed. Under **Remote access**, enable SSH, choose **public key authentication**, and add the `.pub` key from step 1. Write the image and boot the Pi. You can then administer it at the console or SSH in as the initial administrator:

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519_codex_pi" piadmin@codex-pi.local
```

If `.local` doesn’t resolve, use the Pi’s LAN IP from your router’s device list in its place. On first connection, verify the host fingerprint before accepting it. You can display the Pi’s Ed25519 fingerprint from its own console with `sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`. [Raspberry Pi Imager and SSH setup](https://www.raspberrypi.com/documentation/computers/imager.html#remote-access)

## 3. Create the account Codex will use

On the **Pi**, from the administrator’s shell, create the dedicated account and switch into it. If you already have a suitable unprivileged account, use it and substitute its username and home directory in the remaining steps.

```bash
sudo adduser --disabled-password --gecos "" codex
sudo -iu codex
```

Still on the Pi, run the following **as `codex`**. Replace the text inside the single quotes with the entire public key from step 1.

```bash
umask 077
mkdir -p ~/.ssh ~/projects/smoke-test
chmod 700 ~/.ssh
printf '%s\n' 'PASTE YOUR COMPLETE ssh-ed25519 PUBLIC KEY LINE HERE' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
id
```

The `id` output should show the `codex` user without membership in the `sudo` group. Keep your administrator session open until the new login works.

## 4. Add and test the SSH alias on Windows

In **PowerShell**, open your SSH configuration file.

```powershell
notepad "$env:USERPROFILE\.ssh\config"
```

Add this block near the top, above any broad `Host *` block. If you used an existing Pi with a different hostname, substitute its hostname or LAN IP on the `HostName` line. Save the file as `config` without a `.txt` extension.

```sshconfig
Host codex-pi
    HostName codex-pi.local
    User codex
    IdentityFile ~/.ssh/id_ed25519_codex_pi
    IdentitiesOnly yes
```

Test the alias:

```powershell
ssh codex-pi "whoami && hostname && pwd"
```

Expect `codex`, the Pi’s hostname, and `/home/codex`. A password prompt for `codex@...` usually means the key was rejected. A prompt for the **private key passphrase** is normal. [How Codex discovers SSH hosts](https://learn.chatgpt.com/docs/remote-connections#connect-to-an-ssh-host)

If the key has a passphrase, load it into the Windows SSH agent so the app can connect without a terminal prompt. If the service is disabled, run these two lines in **PowerShell as administrator**:

```powershell
Set-Service ssh-agent -StartupType Manual
Start-Service ssh-agent
```

Then use your **regular PowerShell** window:

```powershell
ssh-add "$env:USERPROFILE\.ssh\id_ed25519_codex_pi"
ssh -o BatchMode=yes codex-pi "whoami"
```

The second command should print `codex` without prompting. [Microsoft’s SSH agent setup](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement#user-key-generation)

## 5. Install and sign in to Codex on the Pi

From Windows, run `ssh codex-pi`. In the **Pi shell**, install the official CLI as the `codex` user:

```bash
curl -fsSL https://chatgpt.com/codex/install.sh -o /tmp/codex-pi-install.sh &&
  sh /tmp/codex-pi-install.sh
```

Exit the SSH session and reconnect with `ssh codex-pi` so the login shell picks up any PATH change. Then run:

```bash
codex --version
codex login --device-auth
```

Open the URL it prints in your **Windows browser**, sign in with your ChatGPT account, and enter the displayed one-time code. Device-code sign-in must be enabled in your ChatGPT security settings or allowed by your workspace administrator. [Official Linux installer](https://github.com/openai/codex#installing-and-running-codex-cli) · [Headless sign-in](https://learn.chatgpt.com/docs/auth?surface=cli#login-on-headless-devices)

If device-code sign-in is unavailable, exit to PowerShell and use the browser sign-in flow over an SSH tunnel:

```powershell
ssh -o ExitOnForwardFailure=yes -L 127.0.0.1:1455:localhost:1455 codex-pi
```

In that **Pi shell**, run `codex login`, open the printed URL in your Windows browser, and keep the SSH session open until sign-in completes. [OpenAI’s SSH tunnel sign-in instructions](https://learn.chatgpt.com/docs/auth?surface=cli#fallback-forward-the-localhost-callback-over-ssh)

Before opening the desktop app, verify from **PowerShell** that a fresh remote Bash login can find Codex and that the account is signed in:

```powershell
ssh -o BatchMode=yes codex-pi "bash -lc 'command -v codex && codex --version && codex login status'"
```

If `command -v codex` prints nothing, add `export PATH="$HOME/.local/bin:$PATH"` to the Pi user’s Bash login profile (`~/.profile` on a stock Raspberry Pi OS account, or `~/.bash_profile` if you use one). Then retry the check. The installer uses `~/.local/bin` by default. [Official installer source](https://github.com/openai/codex/blob/main/scripts/install/install.sh)

## 6. Add the remote project and prove it runs on the Pi

1. In the **Windows desktop app**, open **Settings → Connections → SSH**.
2. Add or enable **`codex-pi`**.
3. Choose that host when opening a remote project and select **`/home/codex/projects/smoke-test`**.
4. Start a new Codex chat in that project and give it this test prompt:

   > Run `hostname`, `whoami`, and `pwd`. Then create `codex-ssh-check.txt` in the current project containing the hostname and show me its contents.

5. Verify the result independently from **Windows PowerShell**:

   ```powershell
   ssh codex-pi "hostname && cat /home/codex/projects/smoke-test/codex-ssh-check.txt"
   ```

The chat should report the Pi’s hostname, the `codex` user, and the remote project path. The separate SSH check should show the same hostname from the file. That confirms the desktop chat ran a command and wrote a file on the Pi. You can now open your real project folder on the same host. [OpenAI’s remote project setup](https://learn.chatgpt.com/docs/remote-connections#connect-to-an-ssh-host)
