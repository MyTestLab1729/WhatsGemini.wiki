# 🚀 WhatsaAI Termux Setup Guide

Welcome to the **WhatsaAI** setup tutorial! Follow these steps carefully to set up your WhatsApp + Gemini-powered bot on Termux. This guide assumes you have Termux installed on your Android device.

---

## 🛠️ Step-by-Step Instructions

### 📁 Step 0: Create and Enter Project Directory
```bash
mkdir WhatsaAI
cd WhatsaAI
```

---

### 📦 Step 1: Install Required System Packages
```bash
pkg install git golang clang make wget pkg-config openssl ndk-sysroot libc++ -y
```

---

### 🧹 Step 2: Update Termux and Grant Storage Permissions
```bash
pkg update -y && pkg upgrade -y
termux-setup-storage
```

---

### 🔁 Step 3: Clone the Repository
Replace `your_repo_link` with the actual GitHub repo URL.

```bash
git clone https://github.com/MyTestLab1729/WhatsGemini.git .
ls -a
```
Make sure you see files like `main.py`, `main.go`, and `.env`.

---
### Step 3.1: Install Python and pip
```bash
pkg install python3 -y
```
### Step3.2: Install pip
```bash
pkg install python3-pip -y
```


### 🐍 Step 4: Install Python Dependencies
```bash
pip3 install aiohttp asyncio
```

---

### 📦 Step 5: Install Go Dependencies
```bash
go mod tidy
```

---

### ▶️ Step 6: Run the Go Server
```bash
go run main.go --debug
```

- A QR code will appear. Scan it using the WhatsApp account you want to connect.
- From a different WhatsApp number, send a message to the connected number.
- Check if the terminal shows the received message.

---

### ✅ Step 7: Build the Go Binary
If everything is working fine:

```bash
CTRL+C   # to stop the running server
go build -o anynameyouwant main.go
```

---

### 🧠 Step 8: Run the Go Server in Background
```bash
nohup ./anynameyouwant &
```

---

### 📝 Step 9: Configure Gemini API Key
Open `.env` file and add your Gemini API key:

```bash
nano .env
```

- Add this line:
  ```
  GEMINI_API_KEY=your_key_here
  ```
- Save using `CTRL+X`, then `Y`, then `ENTER`.

---

### 🧠 Step 10: Run Python Script
```bash
python3 main.py
```

- Send a message to your WhatsApp bot.
- You should see the Gemini response.

If everything works, stop with `CTRL+C`.

---

### 🚀 Step 11: Run Python Script in Background
```bash
nohup python3 main.py &
```

✅ You're done! Now close Termux **from the home screen** without killing the background processes.

> 🟢 Your WhatsGemini bot is now live and accessible to anyone messaging your WhatsApp number!

---

### 🎉 Enjoy Your Personal WhatsApp + Gemini AI Bot!
Keep it running, explore, and feel free to contribute or customize further.

---