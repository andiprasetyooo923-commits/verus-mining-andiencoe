# ⛏️ VERUSC - Verus Coin Mining for Android / Termux

Easy Verus Coin (VRSC) CPU Mining on **Android / Termux** using PRIMO ARM Miner.

✅ **Created by:** ANDI ENCOE  
✅ **Telegram:** https://t.me/AndiENCOE

---

## 📌 DEVELOPER INFORMATION

- **Project:** VERUSC
- **Version:** 2.2
- **Algorithm:** VerusHash
- **Mining Software:** PRIMO ARM Miner
- **Platform:** Android / Termux
- **Main Script:** Bash
- **Manager:** C Language
- **Compiler:** Clang
- **Interface:** Interactive Terminal Menu
- **Language:** Indonesian / English

---

## ✨ FEATURES

- Automatic installation of required packages.
- Automatic installation of PRIMO ARM Miner.
- Automatic C manager compilation.
- First-time verification system.
- Save mining configuration automatically.
- Change VRSC wallet address.
- Change worker name.
- Select mining pool presets.
- Add custom mining pool.
- Adjust CPU core usage.
- Display user and device information.
- Display Verus Coin price in USD and IDR.
- Display 24-hour price change.
- Indonesian and English language support.
- Auto Running when Termux opens.
- Automatic menu selection number 1 to start mining.

---

## 📥 DOWNLOAD TERMUX

Download Termux:

https://sfile.co/qs62rLpT8d4

---

## 📦 INSTALLATION

Follow the steps below one by one.

### STEP 1 - UPDATE TERMUX

```bash
yes | pkg update && yes | pkg upgrade -y
```

### STEP 2 - INSTALL REQUIRED PACKAGES

```bash
pkg install git curl clang nano -y
```

### STEP 3 - DOWNLOAD VERUSC

```bash
git clone https://github.com/andiprasetyooo923-commits/verus-mining-andiencoe.git
```

### STEP 4 - OPEN VERUSC FOLDER

```bash
cd ~/verus-mining-andiencoe/VERUSC
```

### STEP 5 - GIVE EXECUTE PERMISSION

```bash
chmod +x verus
```

### STEP 6 - START VERUSC

```bash
./verus
```

### FIRST RUN

On the first run:

1. Complete the verification process.
2. Enter your verification code.
3. Enter your VRSC wallet address.
4. Enter your worker name.
5. Configure your mining pool.

Your configuration will be saved automatically.

Required packages and PRIMO ARM Miner will be installed automatically when needed.

---

## 🚀 RUN MINER AGAIN

To open VERUSC again manually:

```bash
cd ~/verus-mining-andiencoe/VERUSC
./verus
```

---

## ⚡ AUTO RUNNING + AUTO START MINING

VERUSC supports automatic startup whenever Termux is opened.

With this feature:

- VERUSC starts automatically.
- Menu option number **1 - MULAI MINING** is selected automatically.
- Mining starts using the saved configuration.

### ENABLE AUTO RUNNING

Add this command to `.bashrc`:

```bash

cat << 'EOF' > ~/.bashrc
if [ -z "$VERUS_AUTO" ]; then
  export VERUS_AUTO=1
  cd ~/verus-mining-andiencoe/VERUSC && ./verus auto
fi
EOF
source ~/.bashrc


```

After that, close Termux completely and open it again.

### IMPORTANT

- Run this command only once.
- Make sure your wallet and mining pool configuration are correct.
- Automatic input sends the number 1 to the program.
- Complete first-time verification and configuration before enabling Auto Running.
- If the program asks for another input before showing the menu, automatic selection may need adjustment.

### DISABLE AUTO RUNNING

Open `.bashrc`:

```bash
nano ~/.bashrc
```

Delete the Auto Running command, then save the file.

Restart Termux to apply the changes.

---

## 🎛️ MAIN MENU

VERUSC provides 8 menu options:

```text
================================
          VERUSC MINER
================================

1. MULAI MINING
2. UBAH WALLET + WORKER + POOL PRESET
3. TAMBAH MANUAL POOL
4. UBAH INTI CORE CPU
5. TAMPIL INFO USER
6. HARGA VERUS (COINGECKO)
7. UBAH BAHASA (ID / EN)
8. KELUAR

PILIH MENU :
```

### MENU DESCRIPTION

**1. MULAI MINING**

Start Verus Coin mining using the saved wallet, worker, pool, and CPU core settings.

**2. UBAH WALLET + WORKER + POOL PRESET**

Change your VRSC wallet address, worker name, and select a pool preset.

Available presets:

- Luckpool Asia
- Vipor Asia

**3. TAMBAH MANUAL POOL**

Add a custom mining pool address.

Supports:

- `stratum+tcp://`
- `stratum+ssl://`

**4. UBAH INTI CORE CPU**

Adjust the number of CPU cores used for mining.

**5. TAMPIL INFO USER**

Display:

- Username
- Device hostname
- CPU architecture
- VRSC wallet
- Worker name
- Mining pool
- CPU core usage
- Selected language
- Verification status

**6. HARGA VERUS (COINGECKO)**

Display the latest available Verus Coin price:

- USD price
- IDR price
- 24-hour price change

Requires an internet connection and CoinGecko API availability.

**7. UBAH BAHASA (ID / EN)**

Change the interface language:

- Indonesian
- English

**8. KELUAR**

Exit VERUSC.

---

## 🌐 DEFAULT MINING POOLS

### LUCKPOOL ASIA

```text
stratum+tcp://ap.luckpool.net:3960
```

### VIPOR ASIA

```text
stratum+tcp://sg.vipor.net:5040
```

---

## ⚙️ CONFIGURATION STORAGE

Mining configuration is saved automatically.

Main directory:

```text
~/primo_miner/
```

Configuration file:

```text
~/primo_miner/config.json
```

Verification session:

```text
~/primo_miner/.verus_session
```

Saved configuration includes:

- VRSC Wallet Address
- Worker Name
- Mining Pool
- CPU Core Usage
- Language Selection

---

## ⛏️ MINING ENGINE

VERUSC uses **PRIMO ARM Miner** as its mining engine.

Official project:

https://github.com/PrimoLab/primo-arm-miner

Website:

https://primolab.dev/

Installer:

https://primolab.dev/install.sh

VERUSC provides the installation, configuration, and management interface for mining.

---

## 🛑 STOP MINING

Press:

```text
CTRL + C
```

The script handles the stop signal, terminates the mining process, and exits.

To start again, open Termux and run:

```bash
cd ~/verus-mining-andiencoe/VERUSC
./verus
```

---

## ⚠️ IMPORTANT NOTES

- Mining performance depends on your Android device and CPU.
- Mining may increase device temperature.
- Use an appropriate CPU core setting.
- Keep your internet connection stable.
- Monitor battery temperature and device condition.
- CoinGecko price information requires internet access.
- Custom pools must use a valid Stratum address.

---

## 👨‍💻 CREDITS

Special thanks to:

- **PrimoLab** - PRIMO ARM Miner.
- **Verus Developers** - Verus Coin and VerusHash ecosystem.
- **Open Source Community** - Contributions and development.

---

## 📜 LICENSE

This project may contain or use third-party software.

Each third-party component remains subject to its own license.

The license of VERUSC does not override the licenses of its dependencies.

---

## 💰 DONATION

Support the development of VERUSC:

**VRSC Wallet:**

```text
RRDjJvaLV67QT3Aopp3w1ty8bf2Zdjf8et
```

---

## ❤️ DEVELOPER

**ANDI ENCOE**

Telegram:

https://t.me/AndiENCOE

Thank you for supporting this project!

**HAPPY MINING! ⛏️**
