# Minecraft Java Server on AWS (EC2 + Windows Server)

A step-by-step project documenting how I deployed and ran a **Minecraft Java Edition multiplayer server** in the cloud on **Amazon Web Services (AWS)**, using an EC2 instance running Windows Server 2025.

> **Author:** Makram Al Busaidi  
> **Date:** December 2026  
> **Region:** Europe (Stockholm) `eu-north-1`

---

## Project Summary

| Item | Details |
|---|---|
| Cloud provider | Amazon Web Services (AWS) |
| Service | EC2 (Elastic Compute Cloud) |
| Operating system | Microsoft Windows Server 2025 Base |
| Instance type | `m7i-flex.large` (2 vCPU, 8 GiB RAM) |
| Storage | 30 GiB gp3 |
| Game server | Minecraft Java Edition server, version 26.4 |
| Java | Microsoft Build of OpenJDK 25 |
| Network port | TCP `25565` (Minecraft), TCP `3389` (RDP, admin only) |
| Remote access | Remote Desktop Protocol (RDP) |
| Static address | AWS Elastic IP |

## Architecture

```
 Player (Minecraft Java client)
        |
        |  TCP 25565
        v
 Internet --> AWS Security Group --> EC2 instance (Windows Server 2025)
                                          |
                                          +--> Minecraft server (Java, 6 GB RAM)

 Admin (me) --RDP 3389, my IP only--> EC2 instance
```

## What I Learned

- Launching and configuring an EC2 instance
- Controlling network access with Security Groups (inbound rules)
- Assigning a fixed public address with an Elastic IP
- Connecting to a Windows cloud server with RDP
- Installing Java and running a game server from the command line
- Troubleshooting real problems (EULA, whitelist, firewall rules)

---

## Step-by-Step Guide

### Step 1: Open the EC2 dashboard

Sign in to the AWS Console, select your region (I used Europe/Stockholm), and open **EC2**.

![EC2 dashboard](screenshots/01-ec2-dashboard.png)

### Step 2: Choose the operating system and instance type

Click **Launch instance**, name it, and choose the **Microsoft Windows Server 2025 Base** image. I selected the `m7i-flex.large` instance type, which has 2 vCPUs and 8 GiB of memory and is marked as free tier eligible on my account.

![Windows Server AMI and instance type](screenshots/02-windows-server-ami-and-instance-type.png)

### Step 3: Create a key pair

Create (or select) a key pair so you can retrieve the Windows administrator password later. Download the `.pem` file and **keep it private**. Never upload it to GitHub (see the Security section).

### Step 4: Configure the Security Group

Create a new security group with two inbound rules:

| Type | Port | Source | Purpose |
|---|---|---|---|
| RDP | 3389 | My IP | Remote administration (only from my own connection) |
| Custom TCP | 25565 | My IP (later `0.0.0.0/0`) | Minecraft Java |

AWS shows a warning when a rule is open to `0.0.0.0/0`, because it allows every IP address.

![Security group rules at launch](screenshots/03-security-group-rules-at-launch.png)

### Step 5: Configure storage and launch

I kept the default 30 GiB `gp3` root volume, then clicked **Launch instance**.

![Storage configuration](screenshots/04-storage-configuration.png)

### Step 6: Allocate and attach an Elastic IP

A normal public IP changes every time the instance is stopped and started. An **Elastic IP** gives the server a fixed address, so players do not need a new address each time.

1. Go to **EC2, Elastic IPs, Allocate Elastic IP address**.

   ![Allocate Elastic IP](screenshots/05-allocate-elastic-ip.png)

2. Choose **Associate** and select the instance.

   ![Associate Elastic IP](screenshots/06-associate-elastic-ip.png)

3. Confirm it was associated successfully.

   ![Elastic IP associated](screenshots/07-elastic-ip-associated.png)

### Step 7: Check the instance is running

Wait until the instance state is **Running** and the status checks show **3/3 checks passed**.

![Instance running](screenshots/08-instance-running.png)

### Step 8: Connect with Remote Desktop (RDP)

Select the instance and click **Connect, RDP client**. Download the RDP shortcut file, then use **Get Windows password** and upload your `.pem` key pair file to decrypt the Administrator password. AWS recommends changing this default password after the first login.

![Connect via RDP](screenshots/09-connect-via-rdp.png)

Open the downloaded `.rdp` file, accept the security prompt, and sign in as `Administrator`.

![Remote desktop session](screenshots/10-remote-desktop-session.png)

### Step 9: Download the Minecraft server

On the server, create a folder (I named it `Minecraft server` on the Desktop) and download `server.jar` from the official [Minecraft server download page](https://www.minecraft.net/en-us/download/server).

![server.jar downloaded](screenshots/11-server-jar-downloaded.png)

### Step 10: Install Java

The server needs Java. I installed Microsoft OpenJDK 25 with the Windows package manager, `winget`:

```
winget install --id Microsoft.OpenJDK.25 --source winget
```

![Java installed](screenshots/12-java-installed-with-winget.png)

### Step 11: Run the server once and accept the EULA

Start the server from a terminal in the server folder:

```
java -jar server.jar nogui
```

The first run stops with an error, because the server needs the EULA to be accepted.

![EULA error on first run](screenshots/13-eula-error-on-first-run.png)

Open the generated `eula.txt` and change `eula=false` to `eula=true`, then save.

![Accept the EULA](screenshots/14-accept-eula.png)

### Step 12: Review `server.properties`

The first run generates `server.properties`. Key settings I checked:

- `server-port=25565` (default Minecraft port, must match the Security Group rule)
- `white-list=true` (only approved players can join)

![server.properties](screenshots/15-server-properties.png)

### Step 13: Create a start script

To avoid typing the command every time, I created a batch file (`Start_makram_server.bat`) containing:

```
java -Xmx6G -Xms6G -jar server.jar nogui
```

`-Xmx6G -Xms6G` gives the server 6 GB of RAM (the instance has 8 GiB). Make sure the jar file name in the script matches your actual file.

![Start script](screenshots/16-start-script.png)

### Step 14: Start the server

Run the batch file. When the console shows `Done` and `Starting Minecraft server on *:25565`, the server is up.

![Server running](screenshots/17-server-running.png)

The folder now contains the world and configuration files, including `ops.json` and `whitelist.json`.

![Generated server files](screenshots/18-generated-server-files.png)

### Step 15: Find the server address

In **EC2, Instances**, copy the **Public IPv4 address** (the Elastic IP). This is the address players type into Minecraft.

![Instance public IP](screenshots/19-instance-public-ip.png)

### Step 16: Allow connections in the Security Group

Initially I allowed port 25565 and RDP only from my own IP.

![Security group, my IP only](screenshots/20-security-group-my-ip-only.png)

### Step 17: Join from Minecraft

In Minecraft Java Edition, go to **Multiplayer, Add Server** and enter the server's IP address and port (`ip:25565`).

![Add server in Minecraft](screenshots/21-minecraft-add-server.png)

The server appears in the multiplayer list with a green connection indicator.

![Server listed in multiplayer](screenshots/22-server-listed-in-multiplayer.png)

### Step 18: Open the game port to friends

To let other players join, I changed the **Minecraft rule (port 25565 only)** source to `0.0.0.0/0`, and **kept RDP restricted to my own IP**.

![Security group open for friends](screenshots/23-security-group-open-for-friends.png)

---

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Server exits with "You need to agree to the EULA" | `eula.txt` still says `false` | Set `eula=true` and restart |
| Minecraft says **"You are not whitelisted on this server"** | `white-list=true` in `server.properties` | In the server console: `whitelist add PlayerName` (or `whitelist off` to disable) |
| Whitelist change has no effect | Old server process still running, or `server.properties` edited without restart | Stop the server with `stop`, check for leftover `java.exe` in Task Manager, start again |
| Cannot connect at all | Security Group rule for port 25565 is missing, wrong, or limited to a different IP | Check the inbound rule for TCP 25565 |
| Still cannot connect after the Security Group is correct | Windows Firewall blocks the port | Add an inbound rule for TCP 25565 in Windows Defender Firewall |
| Address stops working after a restart | Public IP changed | Use an Elastic IP |

## Security Notes

- **The `.pem` key pair file is never stored in this repository.** It gives full access to the server, so it is excluded by `.gitignore`.
- **RDP (port 3389) is limited to my own IP** instead of the whole internet, because bots constantly scan for open RDP.
- Only port **25565** is open to the public, and the **whitelist** limits who can actually play.
- Change the default Administrator password after the first login.
- Screenshots in this repository have IP addresses and DNS names blurred. Screenshots showing the private key and password were left out.

## Cost and Cleanup

- Stop the instance when you are not using it to avoid unnecessary charges.
- If you delete the project, also **terminate the instance** and **release the Elastic IP**, since an Elastic IP that is not in use can still be billed.
- Check the AWS Billing dashboard regularly.

## Repository Structure

```
.
├── README.md
├── .gitignore
└── screenshots/
    ├── 01-ec2-dashboard.png
    ├── ...
    └── 23-security-group-open-for-friends.png
```

## Future Improvements

- Automate setup with a script or AWS CloudFormation / Terraform
- Schedule automatic world backups to Amazon S3
- Add monitoring and billing alarms with CloudWatch
- Run the server as a Windows service so it restarts automatically
