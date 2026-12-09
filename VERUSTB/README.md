# ⛏️ VERUSTB - Verus Coin Mining

A Verus Coin mining launcher for ARM-based devices running Armbian STB, powered by PRIMO ARM Miner.

**Developer:** ANDI ENCOE  
**Telegram:** https://t.me/AndiENCOE  
**Miner:** https://primolab.dev/

## 📌 FEATURES

- Powered by PRIMO ARM Miner.
- Easy configuration through `config.json`.
- Supports Single-Pool and Multi-Pool configurations.
- Supports Shared, Solo, and Hybrid pool settings.
- Displays verification and mining configuration status.
- Automatically installs PRIMO ARM Miner if not found.
- Automatic mining startup when the STB boots using systemd.

## 📦 INSTALLATION

### STEP 1 - UPDATE SYSTEM

```bash
apt update && sudo apt upgrade -y
```

### STEP 2 - INSTALL REQUIREMENTS

```bash
apt install git curl python3 nano -y
```

### STEP 3 - DOWNLOAD PROJECT

```bash
git clone https://github.com/andiprasetyooo923-commits/verus-mining-andiencoe.git
```

### STEP 4 - OPEN VERUSTB FOLDER

```bash
cd ~/verus-mining-andiencoe/VERUSTB
```

### STEP 5 - SET PERMISSIONS

```bash
chmod +x mine.sh
```
### STEP 6 - RUNING

```bash
./mine.sh
```





## ⚙️ CONFIGURATION

Open the configuration file:

```bash
nano config.json
```

### SINGLE-POOL CONFIGURATION

Example configuration for a single pool:

```json
{
  "algo": "verus",
  "url": "stratum+tcp://ap.luckpool.net:3960",
  "user": "YOUR_VRSC_WALLET.WORKER",
  "pass": "x",
  "threads": 4,
  "api-bind": "127.0.0.1:4068"
}
```

### MULTI-POOL CONFIGURATION

Example configuration with multiple pools:

```json
{
  "algo": "verus",
  "user": "YOUR_VRSC_WALLET.WORKER",
  "pass": "x",
  "threads": 4,
  "api-bind": "127.0.0.1:4068",
  "pools": [
    {
      "name": "Shared",
      "url": "stratum+tcp://ap.luckpool.net:3960",
      "pass": "x"
    },
    {
      "name": "Hybrid",
      "url": "stratum+tcp://ap.luckpool.net:3960",
      "pass": "hybrid",
      "disabled": 1
    }
  ]
}
```

### CONFIGURATION GUIDE

| Setting | Description |
|---|---|
| `algo` | Mining algorithm |
| `url` | Pool server address |
| `user` | Wallet address and worker name |
| `pass` | Pool password or mining mode |
| `threads` | CPU thread setting |
| `api-bind` | Miner API address |
| `pools` | Multiple pool entries |
| `name` | Pool name |
| `disabled` | 1 = disabled, 0 = enabled |

### MINING MODES

- **Shared:** Use the password specified by the Shared pool, commonly `x`.
- **Solo:** Use a dedicated Solo pool endpoint and the password specified by the pool.
- **Hybrid:** For LuckPool Hybrid, use the password `hybrid`.

To change the mining mode, update the pool configuration and password. Make sure the pool endpoint and settings match the pool provider's instructions.

For Multi-Pool configurations, `"disabled": 1` means the pool is inactive. Change it to `0` to enable it.

Save the file using `CTRL + O`, press `ENTER`, and exit with `CTRL + X`.

## 🚀 START MINING

Enter the VERUSTB folder:

```bash
cd ~/verus-mining-andiencoe/VERUSTB
```

Start the miner:

```bash
./mine.sh
```

PRIMO ARM Miner will be installed automatically if it is not already available.

## 🛠️ COMMANDS

### CHECK STATUS

Display verification, miner, and configuration status:

```bash
./mine.sh --status
```

### RESET VERIFICATION

Reset the local verification status:

```bash
./mine.sh --reset
```

### SHOW HELP

Display available commands:

```bash
./mine.sh --help
```

### START MINING

Run the miner again:

```bash
./mine.sh
```

## 🔄 AUTO RUNNING

Configure systemd to automatically start mining when the Armbian STB boots.

### STEP 1 - COMPLETE VERIFICATION

Run the miner manually first:

```bash
./mine.sh
```

Complete the verification process successfully. This allows the systemd service to start without requesting a verification code.

### STEP 2 - CHECK USERNAME AND PROJECT PATH

Check your Linux username:

```bash
whoami
```

Check the VERUSTB folder location:

```bash
pwd
```

### STEP 3 - CREATE SYSTEMD SERVICE

```bash
sudo nano /etc/systemd/system/verustb.service
```

Add the following configuration. Replace `YOUR_USERNAME` and `YOUR_PROJECT_PATH` with your actual username and project folder path.

```ini
[Unit]
Description=VERUSTB Automatic Mining
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=YOUR_USERNAME
WorkingDirectory=YOUR_PROJECT_PATH
ExecStart=YOUR_PROJECT_PATH/mine.sh
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### STEP 4 - ENABLE AUTO RUNNING

```bash
sudo systemctl daemon-reload
sudo systemctl enable verustb
sudo systemctl start verustb
```

### STEP 5 - CHECK MINING STATUS

```bash
sudo systemctl status verustb
```

View mining logs:

```bash
sudo journalctl -u verustb -f
```

### STOP MINING

```bash
sudo systemctl stop verustb
```

### DISABLE AUTO RUNNING

```bash
sudo systemctl disable verustb
```

## 📌 DEVELOPER INFORMATION

**Project:** VERUSTB  
**Developer:** ANDI ENCOE  
**Telegram:** https://t.me/AndiENCOE

**Powered by PRIMO ARM Miner**

Website: https://primolab.dev/  
GitHub: https://github.com/PrimoLab/primo-arm-miner
