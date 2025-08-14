# Ethstorage V1 Trusted Setup Ceremony
Detailed guide to contribute to the ceremony which is conducted for our Groth16 zk-SNARK circuits, which are integral to EthStorage’s proof-of-storage algorithm.

![GyPT4TaXkAA0feN](https://github.com/user-attachments/assets/785e7243-f352-4e7b-a549-89268e1fb0f6)

EthStorage is a Layer 2 that lets you store data on-chain and use it for games, socials, AI. It makes sure no one can fake data or pretend to store stuff they don’t. This ceremony’s all about making sure EthStorage stays secure and decentralized.

Ceremony’s from August 13 to 22, 2025.

# Requirements
Operating System
You need one of these to join the ceremony:
Linux
MacOS system
WSL (linux) on Windows
VPS with Ubuntu OS

# GitHub Account
Your GitHub account must meet the following criteria:

- At least a month old.
- At least one public repository.
- At least following 5 GitHub accounts and have at least 1 follower.
- Must allow the ceremony tools to read and write GitHub Gists on your account.
- Internet Connection
- You need a stable internet connection on your local system or a VPS to stay in the ceremony queue for hours, waiting for your turn.

# Install Dependecies
Packages:

```bash
sudo apt-get update && sudo apt-get upgrade -y
```
```bash 
sudo apt install curl screen iptables build-essential git wget lz4 jq make gcc nano automake autoconf tmux htop nvme-cli libgbm1 pkg-config libssl-dev libleveldb-dev tar clang bsdmainutils ncdu unzip libleveldb-dev ca-certificates  -y
```

# Install NVM
```bash 
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash 
source .bashrc
```

# Install Node.js 18
```bash
nvm install 18 
nvm use 18
``` 

```bash
source ~/.bashrc
```


# Install Ceremony
Step 1. Create a directory in your home folder to run the ceremony from:
```bash
mkdir ~/trusted-setup-tmp && cd ~/trusted-setup-tmp
```

# Step 2: Install CLI:
```bash
npm install -g @p0tion/phase2cli
```

# Step 3: Authenticate with GitHub:
To contribute to the ceremony, you’ll need a legit GitHub account as explained
Run this command in your terminal:
```bash
phase2cli auth
```
- This will prompt you to open a browser and visit https://github.com/login/device
- Copy the provided auth code in terminal and paste in the auth page . Click "Authorize ethstorage" to continue.


# Contribute Ceremony

Open a screen so the ceremony keeps going in the background—might take hours before it’s your turn.
Screen is useful for VPS, not WSL. If you close the terminal in WSL, your screen session is killed
```bash
screen -S ceremony
```

# Contribute to the ceremony
```bash
phase2cli contribute -c ethstorage-v1-trusted-setup-ceremony
``` 
You can either hit enter for randomly, or pick manually and type any letter or number yourself.

<img width="1591" height="783" alt="Screenshot (220)" src="https://github.com/user-attachments/assets/3fd7db04-ff1c-40ed-bf5f-df7e94913578" />

Screen commands
Minimize screen: Ctrl+A+D
Return to screen: screen -r ceremony
Kill ceremony when inside screen: Ctrl+C
Kill screen when inside screen: Ctrl+D
Kill screen when outside screen: screen -XS ceremony quit
screens list: screen -ls

# Notes:
Contributing may take some time, depending on the current queue of contributors.
If your connection is interrupted or an error occurs, simply re-run the same command — it will pick up from where it left off.
After completing your contribution, you will be invited to share a message on X or your preferred social platform! 🎉

# Cleanup & Logout
After completing your contribution to the ceremony, it’s recommended to clean up your local files and revoke GitHub authorization for security:
```bash
phase2cli clean
phase2cli logout
```

Delete the ceremony folder too if you don’t need it:
```bash
rm -rf ~/trusted-setup-tmp
```
