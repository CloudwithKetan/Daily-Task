# Connecting to an AWS EC2 Instance in 3 Ways

**Author:** Ketan Dhadve
**Task:** Launch an EC2 instance and connect to it using (1) the browser, (2) local SSH from PowerShell, and (3) the VS Code Remote-SSH extension.

---

## 1. Overview

| # | Method | Tool |
|---|--------|------|
| 1 | Browser | AWS Console, EC2 Instance Connect |
| 2 | Local terminal | PowerShell with OpenSSH |
| 3 | Code editor | VS Code with the Remote - SSH extension |

All three methods end at the same place: a shell on the Linux instance. Methods 2 and 3 use the same SSH client and the same `.pem` key, so if one works the other should too.

---

## 2. Prerequisites

- An AWS account (sandbox or free tier)
- Windows with PowerShell and OpenSSH Client (check with `ssh -V`)
- VS Code with the **Remote - SSH** extension (Microsoft)
- A key pair `.pem` file (here: `user.pem`)

---

## 3. Step 1: Launch the EC2 instance

1. AWS Console → **EC2 → Launch instance**.
2. **Name:** `task-ec2`
3. **AMI:** Ubuntu Server 24.04 LTS (default username: `ubuntu`)
4. **Instance type:** `t3.micro` (free tier). `t3.small` is recommended if VS Code is slow.
5. **Key pair:** create or select a key pair (RSA, `.pem`). Save the file safely; AWS shows it only once.
6. **Network settings:**
   - Auto-assign public IP: **Enable**
   - Security group: allow **SSH (port 22)** from **My IP**
7. Launch the instance, wait for **Running** and **2/2 status checks passed**, and note the **Public IPv4 address**.

---

## 4. Step 2: Prepare the key on Windows

Store the key in `C:\Users\<you>\.ssh\` and restrict its permissions (otherwise SSH refuses it with "UNPROTECTED PRIVATE KEY FILE"):

```powershell
mkdir $HOME\.ssh -Force
Move-Item $HOME\Downloads\user.pem $HOME\.ssh\user.pem
icacls "$HOME\.ssh\user.pem" /inheritance:r
icacls "$HOME\.ssh\user.pem" /grant:r "$($env:USERNAME):(R)"
dir $HOME\.ssh
```

---

## 5. Method 1: Browser (EC2 Instance Connect)

1. **EC2 → Instances** → select the instance.
2. Click **Connect** → **EC2 Instance Connect** tab.
3. Confirm the username (`ubuntu`) and click **Connect**.
4. A browser terminal opens. Verify:
   ```bash
   whoami
   hostname
   ```

> If it times out, the security group must allow port 22 from the EC2 Instance Connect IP range of your region (temporarily `0.0.0.0/0` for testing only; remove it afterwards).

**Screenshot:** _add here_

---

## 6. Method 2: Local SSH (PowerShell)

```powershell
ssh -i "$HOME\.ssh\user.pem" ubuntu@<PUBLIC_IP>
```

Type `yes` at the fingerprint prompt the first time. A prompt like `ubuntu@ip-172-31-x-x:~$` means success. Verify with `whoami` and `hostname`, then type `exit`.

**Screenshot:** _add here_

---

## 7. Method 3: VS Code (Remote-SSH extension)

1. Install **Remote - SSH** from the Extensions panel (`Ctrl+Shift+X`).
2. `Ctrl+Shift+P` → **Remote-SSH: Open SSH Configuration File...** → `C:\Users\<you>\.ssh\config`.
3. Add:
   ```
   Host task-ec2
       HostName <PUBLIC_IP>
       User ubuntu
       IdentityFile C:\Users\<you>\.ssh\user.pem
       ServerAliveInterval 60
       ConnectTimeout 30
   ```
4. `Ctrl+Shift+P` → **Remote-SSH: Connect to Host...** → `task-ec2`.
5. Choose **Linux**, then **Continue** on the fingerprint prompt.
6. Wait 1 to 3 minutes the first time (VS Code installs its server on the instance).
7. The bottom-left corner shows **SSH: task-ec2**. Open **Terminal → New Terminal** and run `whoami` and `hostname`.

**Screenshot:** _add here_

---

## 8. Problems faced and how they were solved

| # | Problem / error message | Cause | Solution |
|---|-------------------------|-------|----------|
| 1 | `ssh -v` printed only the usage/help text | `-v` is the verbose flag and needs a destination. It does not show the version | Use `ssh -V` (capital V) for the version. The help text still confirmed OpenSSH was installed |
| 2 | `Warning: Identity file .\my-key.pem not accessible: No such file or directory` | Key file name was wrong (the real file was `user.pem`) and the command was run from a different folder | Run `dir *.pem` to find the real name and use the full path: `-i "$HOME\.ssh\user.pem"` |
| 3 | `Permission denied (publickey)` | Wrong username for the AMI (`ec2-user` is for Amazon Linux; Ubuntu uses `ubuntu`), or the key does not belong to this instance | Check **Connect → SSH client** tab for the username and **Details → Key pair name** for the key. Use `ubuntu` for Ubuntu AMIs |
| 4 | Key file was moved to `C:\Users\ketan\.ssh` and the old path stopped working | Path in the command and in the VS Code config pointed to the old location | Updated `IdentityFile` in the config and re-ran the `icacls` permission commands on the new location |
| 5 | `Remove-Item : Cannot remove item ...pem: You do not have sufficient access rights` | The `icacls` step gave the file read-only access, so Windows blocked deletion | Grant full control first: `icacls .\file.pem /grant "$($env:USERNAME):(F)"`. If still blocked: close VS Code and ssh sessions, then `takeown /f .\file.pem`, `icacls .\file.pem /reset`, `Remove-Item -Force`, or run PowerShell as Administrator |
| 6 | VS Code / SSH took a very long time to connect | Instance was slow to respond | Tested the port with `Test-NetConnection <IP> -Port 22` to find where it stalls (see next row) |
| 7 | `Connection timed out during banner exchange` while `Test-NetConnection` showed `TcpTestSucceeded : True` | The network and security group were fine, but the SSH server on the instance did not answer. Typically a 1 GB `t2/t3.micro` that is overloaded or hung | Check status checks (2/2), **reboot** the instance (the IP stays the same), retry with `-o ConnectTimeout=30`, add swap, try another network (hotspot), or use `t3.small`, or launch a fresh instance with the same key pair |

---

## 9. Troubleshooting cheat sheet

| Symptom | Check |
|---------|-------|
| Connection timed out | Instance running? Public IP changed after stop/start? Security group allows port 22 from your current IP? |
| Timed out during banner exchange | Instance health (2/2 checks), reboot, bigger instance type |
| Permission denied (publickey) | Username (`ubuntu` / `ec2-user`), correct key pair, correct key file |
| Unprotected private key file | Re-run the `icacls` commands |
| Identity file not accessible | Wrong file name or path: run `dir` |
| VS Code stuck on "Installing server" | **View → Output → Remote - SSH**; check outbound internet access and RAM; run **Kill VS Code Server on Host...** |

Useful diagnostic commands:

```powershell
ssh -V                                                  # SSH version
Test-NetConnection <PUBLIC_IP> -Port 22                 # is port 22 reachable?
ssh -v -i "$HOME\.ssh\user.pem" ubuntu@<PUBLIC_IP>      # verbose login for debugging
```

---

## 10. Key learnings

- The default username depends on the AMI: Ubuntu = `ubuntu`, Amazon Linux = `ec2-user`.
- The `.pem` file is downloaded only once. Keep it safe, and restrict its permissions.
- The public IP changes after a stop/start. Use an Elastic IP or update `HostName`.
- A successful port test does not guarantee a working SSH login; the banner timeout showed the instance itself can be the bottleneck.
- Test plain SSH in PowerShell before trying VS Code, because both use the same connection.

---

## 11. Clean up

To avoid charges, **stop or terminate** the instance when finished. Optionally delete the key pair under **EC2 → Key Pairs** and remove the matching `IdentityFile` line from the SSH config.
