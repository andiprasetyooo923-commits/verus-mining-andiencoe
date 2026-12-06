
# ⛏️ VERUSC - Verus Coin Mining for Android / Termux

Easy Verus Coin (VRSC) CPU Mining on **Android / Termux** using PRIMO ARM Miner.

✅ **Created by:** ANDI ENCOE  
✅ **Telegram:** t.me/AndiENCOE

---

## 📌 DEVELOPER INFORMATION

- **Project:** VERUSC
- **Algorithm:** VerusHash
- **Mining Software:** PRIMO ARM Miner
- **Platform:** Android / Termux
- **Interface:** Bash Script
- **Language:** Indonesian / English

---

## ✨ FEATURES

- ✅ Easy setup and configuration
- ✅ Automatic CPU detection
- ✅ Adjustable CPU core usage
- ✅ Automatic PRIMO ARM Miner installation
- ✅ Multiple mining pool selection
- ✅ Custom mining pool support
- ✅ Wallet and worker configuration
- ✅ Automatic configuration saving
- ✅ Indonesian and English language support
- ✅ Live Verus Coin (VRSC) price in USD and IDR
- ✅ First-time verification system
- ✅ Mining process control
- ✅ Simple and interactive main menu
- ✅ Automatic script startup
- ✅ Lightweight and easy to use

---

# 📥 DOWNLOAD TERMUX

If you don't have **Termux** installed yet, download it here:

**📦 Termux APK**

https://sfile.co/qs62rLpT8d4

After installing Termux, continue with the installation below.

---

# 🚀 INSTALLATION

Open **Termux** and run:

### 1. Update packages

```bash
yes | pkg update && yes | pkg upgrade -y
```

### 2. Install required packages

```bash
pkg install git curl nano jq -y
```

### 3. Clone repository

```bash
git clone https://github.com/andiprasetyooo923-commits/verus-mining-andiencoe.git
```

### 4. Enter VERUSC

```bash
cd ~/verus-mining-andiencoe/VERUSC
```

### 5. Give permission

```bash
chmod +x verus
```

### 6. Start VERUSC

```bash
./verus
```

**Note:** On the first run, VERUSC will request verification and mining configuration. PRIMO ARM Miner will be installed automatically if it is not already available.

---

## ⚡ RUN AGAIN

If the repository has already been downloaded:

```bash
cd ~/verus-mining-andiencoe/VERUSC
./verus
```

---

## 🔄 AUTO RUNNING

Automatically start VERUSC every time Termux is opened.

```bash
echo 'cd ~/verus-mining-andiencoe/VERUSC && printf "1\n" | ./verus' >> ~/.bashrc >> ~/.bashrc
```

Close and reopen Termux.

**Note:** VERUSC will start automatically when Termux is opened. Select option 1 to start mining.

---

## ❌ DISABLE AUTO RUNNING

Edit `.bashrc`:

```bash
nano ~/.bashrc
```

Delete this line:

```bash
cd ~/verus-mining-andiencoe/VERUSC && ./verus
```

Save the file.

Check:

```bash
grep "VERUSC" ~/.bashrc
```

If nothing is displayed, auto running has been successfully disabled.

---

## 🛑 STOP MINING

While mining is running, press:

```text
CTRL + C
```

Press CTRL + C once to stop mining.

Press CTRL + C again to exit VERUSC.

You can also select option 5 from the main menu.

---

## 📋 MAIN MENU

```text
1. START MINING
2. EDIT WALLET + WORKER + POOL
3. CHANGE CPU CORE COUNT
4. CHANGE LANGUAGE
5. EXIT
```

---

## 🌐 DEFAULT POOLS

- Luckpool Asia
- Vipor Asia
- Custom Pool (Host + Port)

### Default Pool Addresses

**Luckpool Asia**

```text
stratum+tcp://ap.luckpool.net:3960
```

**Vipor Asia**

```text
stratum+tcp://sg.vipor.net:5040
```

---

## 💰 LIVE VRSC PRICE

VERUSC displays the latest available Verus Coin price:

- USD (US Dollar)
- IDR (Indonesian Rupiah)

Price data provided by CoinGecko.

https://www.coingecko.com/

---

## ⚙️ CONFIGURATION

Mining configuration is automatically saved in:

```text
~/primo_miner/config.json
```

Language configuration:

```text
~/primo_miner/lang.txt
```

Saved settings include:

- VRSC Wallet Address
- Worker Name
- Mining Pool
- CPU Core Usage

---

## ⛏️ MINING SOFTWARE

VERUSC uses **PRIMO ARM Miner** as its mining engine.

Miner installation:

https://primolab.dev/install.sh

Mining algorithm:

**VerusHash**

All mining operations are handled by PRIMO ARM Miner.

---

## ⚠️ NOTES

- Use a valid VRSC wallet.
- Ensure a stable internet connection.
- Leave at least one CPU core free for better stability.
- Stop mining if the phone becomes excessively hot.
- Monitor battery temperature during mining.
- Disable battery optimization for Termux if necessary.
- Mining performance depends on your device's CPU.

---

## 📚 SOURCE & ACKNOWLEDGEMENTS

VERUSC uses **PRIMO ARM Miner** as its mining engine.

Miner developer:

**PRIMOLAB**

https://primolab.dev/

Special thanks to PrimoLab and all contributors.

This project simplifies the installation and configuration process for Android / Termux.

---

## 💰 SUPPORT THE PROJECT

Donate VRSC:

```text
RPDY7CtU9kanXYrugZ4a2N8Hr3kF3rzCUw
```

Thank you for your support.

---

## ⚠️ DISCLAIMER

Please use this project in accordance with the licenses and terms of the original software.

All third-party software remains the property of its respective authors.

Mining cryptocurrency consumes CPU resources, battery power, and electricity. Use this project at your own risk.

---

## 👤 CREATOR

**ANDI ENCOE**

**Telegram:** t.me/AndiENCOE

⛏️ **Easy Verus Coin Mining on Android / Termux**
