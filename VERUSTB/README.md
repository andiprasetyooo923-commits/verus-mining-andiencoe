
# ⛏️ VERUS STB - Verus Coin Mining for Linux STB

Easy Verus Coin (VRSC) CPU Mining on Linux STB using PRIMO ARM Miner.

**Created by:** ANDI ENCOE  
**Telegram:** https://t.me/AndiENCOE

---

## 📌 DEVELOPER INFORMATION

- **Project:** VERUS STB
- **Algorithm:** VerusHash
- **Mining Software:** PRIMO ARM Miner
- **Platform:** Linux STB
- **Architecture:** ARM64
- **Programming Language:** C
- **Executable File:** `verustb`

---

## ✨ FEATURES

- Automatic package installation
- PRIMO ARM Miner support
- Ready-to-run executable
- Verification system
- Wallet and worker configuration
- Custom mining pool
- CPU core management
- STB system information
- Verus Coin price in USD and IDR
- 24-hour price change
- Indonesian and English language
- Configuration automatically saved
- Auto-start setup guide

---

## 📱 REQUIREMENTS

- Linux STB
- Compatible ARM64 architecture
- Debian / Ubuntu / Armbian
- `apt-get` package manager
- Internet connection
- Root access or sudo permission

**Note:** The `verustb` executable is already provided in this repository. No need to install Clang or GCC or compile the source code.

---

## 🚀 INSTALLATION GUIDE

### STEP 1 - Install Git

```bash
apt-get update && apt-get install -y git
```

### STEP 2 - Clone Repository

```bash
git clone https://github.com/andiprasetyooo923-commits/verus-mining-andiencoe.git
```

### STEP 3 - Enter Repository

```bash
cd ~/verus-mining-andiencoe
```

### STEP 4 - Enter VERUSTB Folder

```bash
cd VERUSTB
```

### STEP 5 - Give Execute Permission

```bash
chmod +x verustb
```

### STEP 6 - Alternative Permission Fix

If `chmod +x verustb` does not work on your STB, try these alternatives one by one:

**Option 1 - BusyBox**

```bash
busybox chmod 755 verustb
```

**Option 2 - System chmod**

```bash
/bin/chmod 755 verustb
```

**Option 3 - Check file permissions**

```bash
ls -l verustb
```

### STEP 7 - Run Miner

```bash
./verustb
```

**Important:** If all chmod commands fail, check whether the file system is mounted with `noexec`. A `noexec` filesystem does not allow executable files to run, even if their permissions are correct.

---

## 🔐 FIRST RUN VERIFICATION

On the first run:

1. The program will display a verification link.
2. Open the link in your browser.
3. Download the verification file.
4. Enter the verification code into the program.
5. Configure your VRSC wallet and worker name.
6. Save your configuration.

After successful verification, you can start mining.

---

## ▶️ RUN AGAIN

After installation, simply run:

```bash
cd ~/verus-mining-andiencoe/VERUSTB
./verustb
```

---

## 🖥️ MAIN MENU

The program provides the following menu:

```text
1. MULAI MINING
2. UBAH WALLET / WORKER / POOL PRESET
3. TAMBAH MANUAL POOL
4. UBAH INTI CORE CPU
5. INFO STB & AUTO-START
6. HARGA VERUS (COINGECKO)
7. UBAH BAHASA (ID / EN)
8. KELUAR

PILIHANMU :
```

---

## 🌐 DEFAULT MINING POOLS

**Luckpool Asia**

```text
stratum+tcp://ap.luckpool.net:3960
```

**Vipor Asia**

```text
stratum+tcp://sg.vipor.net:5040
```

You can also add a custom mining pool through the program menu.

---

## ⚙️ CONFIGURATION

Configuration files are automatically saved in:

```text
~/.local/share/.vrsc_stb_runtime/
```

Main configuration:

```text
~/.local/share/.vrsc_stb_runtime/config.json
```

Verification session:

```text
~/.local/share/.vrsc_stb_runtime/.verus_session
```

The program stores:

- Wallet address
- Worker name
- Mining pool
- CPU core settings
- Language preferences
- Verification session

---

## 🔄 AUTO START MINING

You can configure the miner to start automatically when Linux boots using cron.

Open the cron editor:

```bash
crontab -e
```

Add this example:

```bash
@reboot /path/to/verustb >> /root/verus_stb.log 2>&1
```

Replace `/path/to/verustb` with the actual executable path.

Check cron service:

```bash
systemctl status cron 2>/dev/null || service cron status 2>/dev/null
```

Auto-start must be configured manually.

---

## ⛏️ MINING ENGINE

VERUS STB uses PRIMO ARM Miner as its mining engine.

**PRIMO ARM Miner:**

- GitHub: https://github.com/PrimoLab/primo-arm-miner
- Website: https://primolab.dev/
- Installer: https://primolab.dev/install.sh

Check miner availability:

```bash
command -v primo-arm-miner
```

Example mining command:

```bash
primo-arm-miner -a verus -o POOL -u WALLET.WORKER -p c=VRSC -t CORE
```

---

## 🛑 STOP MINING

To stop mining, press:

```text
CTRL + C
```

---

## ⚠️ TROUBLESHOOTING

| Problem | Solution |
|---|---|
| Permission denied | Try `busybox chmod 755 verustb` |
| chmod command unavailable | Try `/bin/chmod 755 verustb` |
| Executable not found | Check the executable location |
| Exec format error | Check STB architecture compatibility |
| No such file or directory | Check executable and required libraries |
| Miner not found | Check PRIMO ARM Miner installation |
| Connection failed | Check internet and pool address |
| Verification failed | Check verification code |
| Mining not starting | Check wallet and CPU core settings |

---

## 📌 IMPORTANT NOTES

- Designed for compatible Linux STB devices.
- ARM64 architecture is recommended.
- Internet connection is required.
- No Clang or GCC installation is required to run the provided executable.
- The executable must be compatible with the STB architecture and Linux environment.
- Mining increases CPU temperature and power consumption.
- Monitor device temperature during mining.
- Choose a suitable CPU core count.
- Use a valid Verus mining pool.
- Do not share your wallet configuration or verification session.

---

## 🙏 CREDITS

- **Developer:** ANDI ENCOE
- **Mining Engine:** PRIMO ARM Miner
- **Coin:** Verus (VRSC)
- **Community:** Open Source Community

---

## 💰 DONATION

Support the development of VERUS STB:

**VRSC Wallet:**

```text
RPDY7CtU9kanXYrugZ4a2N8Hr3kF3rzCUw
```

---

## 📞 CONTACT DEVELOPER

**ANDI ENCOE**

Telegram: https://t.me/AndiENCOE

---

## 📄 LICENSE

MIT License

Copyright (c) ANDI ENCOE

Third-party software retains its respective licenses.
