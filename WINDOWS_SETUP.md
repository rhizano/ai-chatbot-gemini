# 🪟 Windows Installation Guide

## Prerequisites Check

### 1. Check if Node.js is Installed
```powershell
node --version
```

If you see a version number (e.g., `v18.17.0`), Node.js is installed! ✅

If you get an error, install Node.js:
1. Visit https://nodejs.org/
2. Download the LTS (Long Term Support) version
3. Run the installer
4. Restart your terminal
5. Verify: `node --version`

### 2. Check if npm is Installed
```powershell
npm --version
```

npm comes with Node.js, so if Node.js is installed, npm should be too! ✅

## 📥 Installation Steps

### Step 1: Navigate to Project Directory
```powershell
cd c:\VSCode\ai-chatbot-gemini
```

### Step 2: Install Backend Dependencies
```powershell
cd backend
npm install
```

**What this does:**
- Downloads Express, Gemini API client, and other dependencies
- Creates `node_modules` folder
- Takes about 1-2 minutes

**Expected output:**
```
added 150 packages in 45s
```

### Step 3: Configure Environment Variables
```powershell
# Create .env from template
Copy-Item .env.example .env

# Open .env in notepad
notepad .env
```

**Edit the file:**
```env
GEMINI_API_KEY=YOUR_ACTUAL_API_KEY_HERE
PORT=5000
```

**How to get your API key:**
1. Go to https://makersuite.google.com/app/apikey
2. Sign in with Google account
3. Click "Create API Key"
4. Copy the key
5. Paste it in `.env` file
6. Save and close

### Step 4: Install Frontend Dependencies
```powershell
cd ..\frontend
npm install
```

**What this does:**
- Downloads React, Vite, TypeScript, and other dependencies
- Creates `node_modules` folder
- Takes about 1-2 minutes

**Expected output:**
```
added 300 packages in 60s
```

## 🚀 Running the Application

### Option 1: Automated Script (Easiest)
```powershell
cd ..
./start.ps1
```

This will:
- Check installations
- Start backend server
- Start frontend server
- Open in two separate terminal windows

### Option 2: Manual Start (Two Terminals)

**Terminal 1 - Backend:**
```powershell
cd c:\VSCode\ai-chatbot-gemini\backend
npm start
```

Wait until you see:
```
Server is running on http://localhost:5000
```

**Terminal 2 - Frontend:**
```powershell
cd c:\VSCode\ai-chatbot-gemini\frontend
npm run dev
```

Wait until you see:
```
  VITE ready in 450 ms
  ➜  Local:   http://localhost:3000/
```

### Option 3: PowerShell Background Jobs
```powershell
# Start backend
cd backend
Start-Job -ScriptBlock { npm start }

# Start frontend
cd ..\frontend
npm run dev
```

## 🌐 Accessing the Application

1. Open your web browser
2. Go to: **http://localhost:3000**
3. You should see the chat interface! 🎉

## ✅ Testing the Setup

### Test Backend
```powershell
# In a new terminal
curl http://localhost:5000/api/health
```

Expected response:
```json
{"status":"ok","message":"Server is running"}
```

### Test Frontend
Open http://localhost:3000 in browser - you should see the chat interface

### Test Full Flow
1. Type a message in the chat: "Hello, who are you?"
2. Click Send button or press Enter
3. Wait a few seconds
4. You should see an AI response! ✅

## 🐛 Troubleshooting

### Error: "npm is not recognized"

**Solution:** Node.js is not installed or not in PATH
1. Install Node.js from https://nodejs.org/
2. Restart PowerShell
3. Try again

### Error: "Cannot find module"

**Solution:** Dependencies not installed
```powershell
# In backend directory
cd backend
Remove-Item node_modules -Recurse -Force
Remove-Item package-lock.json -Force
npm install

# In frontend directory
cd ..\frontend
Remove-Item node_modules -Recurse -Force
Remove-Item package-lock.json -Force
npm install
```

### Error: "Port 5000 is already in use"

**Solution:** Another app is using port 5000

**Option A:** Stop the other app

**Option B:** Change the port
1. Edit `backend\.env`:
   ```env
   PORT=5001
   ```
2. Edit `frontend\vite.config.js`:
   ```javascript
   target: 'http://localhost:5001'
   ```

### Error: "Gemini API key not configured"

**Solution:** API key not set correctly
1. Check `backend\.env` exists
2. Verify `GEMINI_API_KEY=your_key_here` is set
3. No spaces around the `=` sign
4. No quotes needed
5. Restart backend server

### Error: "Network Error" or "Failed to fetch"

**Solution:** Backend not running
1. Make sure backend is running on port 5000
2. Check backend terminal for errors
3. Verify URL in `vite.config.js`

### Error: PowerShell script execution disabled

**Solution:** Enable script execution
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then try running `./start.ps1` again

### Frontend shows "Cannot GET /"

**Solution:** Using wrong URL
- Use: http://localhost:3000 ✅
- Not: http://localhost:5000 ❌

### Slow installation on Windows

**Solution:** Clear npm cache
```powershell
npm cache clean --force
npm install
```

## 📊 System Requirements

### Minimum
- Windows 10 or 11
- 4 GB RAM
- 500 MB free disk space
- Internet connection (for API calls)

### Recommended
- Windows 11
- 8 GB RAM
- 1 GB free disk space
- Fast internet connection

## 🔄 Updating Dependencies

```powershell
# Update backend
cd backend
npm update

# Update frontend
cd ..\frontend
npm update
```

## 🧹 Cleaning Up

### Remove node_modules (to save space)
```powershell
# Backend
cd backend
Remove-Item node_modules -Recurse -Force

# Frontend
cd ..\frontend
Remove-Item node_modules -Recurse -Force
```

### Reinstall when needed
```powershell
npm install
```

## 📚 Next Steps

Once everything is working:
1. ✅ Read `README.md` for full documentation
2. ✅ Read `QUICKSTART.md` for usage tips
3. ✅ Customize the UI in `frontend\src\App.css`
4. ✅ Modify chat behavior in `frontend\src\App.tsx`
5. ✅ Experiment with different Gemini models

## 🆘 Getting Help

If you're still stuck:
1. Check all files exist as shown in `STRUCTURE.md`
2. Verify Node.js version: `node --version` (should be v16+)
3. Check backend terminal for error messages
4. Check browser console (F12) for errors
5. Make sure `.env` file has valid API key

## 🎉 Success Checklist

- [ ] Node.js installed
- [ ] npm working
- [ ] Backend dependencies installed
- [ ] Frontend dependencies installed
- [ ] `.env` file created with API key
- [ ] Backend starts without errors
- [ ] Frontend starts without errors
- [ ] Browser shows chat interface
- [ ] Can send messages and get responses

Once all checked, you're ready to go! 🚀

---

**Happy coding!** If you run into issues, check the error messages carefully - they usually tell you exactly what's wrong.
