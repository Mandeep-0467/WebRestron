# Installing Node.js and npm

## The Issue
You're getting the error because Node.js (which includes npm) is not installed on your system.

## Solution: Install Node.js

### Step 1: Download Node.js
1. Go to **https://nodejs.org/**
2. Download the **LTS (Long Term Support)** version (recommended)
   - This will be a Windows installer (.msi file)
   - The LTS version is stable and recommended for most users

### Step 2: Install Node.js
1. Run the downloaded installer
2. Follow the installation wizard:
   - Click "Next" through the setup
   - Accept the license agreement
   - Keep the default installation path (usually `C:\Program Files\nodejs\`)
   - **IMPORTANT:** Make sure "Add to PATH" is checked (it should be by default)
   - Click "Install"
   - Wait for installation to complete
   - Click "Finish"

### Step 3: Verify Installation
1. **Close and reopen your terminal/PowerShell** (important!)
2. Run these commands to verify:

```powershell
node --version
npm --version
```

You should see version numbers (e.g., `v20.10.0` and `10.2.3`)

### Step 4: Install Project Dependencies
Once Node.js is installed, navigate to your project and run:

```powershell
cd C:\Users\MandeepKumar\.cursor\extensions\blue-lagoon-saloon
npm install
```

### Step 5: Run the Development Server
```powershell
npm run dev
```

## Alternative: Using Chocolatey (Advanced)

If you have Chocolatey package manager installed:

```powershell
choco install nodejs-lts
```

## Troubleshooting

### If npm is still not recognized after installation:
1. **Restart your terminal/PowerShell** (close and reopen)
2. **Restart your computer** if needed
3. Check if Node.js is in your PATH:
   - Open System Properties → Environment Variables
   - Check if `C:\Program Files\nodejs\` is in your PATH variable

### Verify PATH manually:
```powershell
$env:PATH -split ';' | Select-String nodejs
```

If you see the nodejs path, it's configured correctly.

## Quick Download Link
- **Direct Download:** https://nodejs.org/dist/v20.10.0/node-v20.10.0-x64.msi
- Or visit https://nodejs.org/ and download the LTS version

---

**After installing Node.js, come back and run `npm install` in the project directory!**

