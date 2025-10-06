# 🔧 Troubleshooting Guide

## 🚨 Common Problems & Solutions

### Problem: "API key not configured"

**Symptoms:**
- Error message in chat: "Gemini API key not configured"
- Backend console shows API key error

**Solutions:**
1. Check if `backend/.env` file exists
2. Verify the file contains: `GEMINI_API_KEY=your_actual_key`
3. Make sure there are no quotes around the key
4. No spaces around the `=` sign
5. Restart the backend server after adding the key

**Test:**
```powershell
cd backend
Get-Content .env
# Should show: GEMINI_API_KEY=AIzaSyC...
```

---

### Problem: "models/gemini-pro is not found" or 404 Model Error

**Symptoms:**
- Error: `models/gemini-pro is not found for API version v1beta`
- 404 Not Found error
- Model not supported error

**Solution:**
The `gemini-pro` model is deprecated. Update to the latest model:

1. Edit `backend/.env`:
   ```env
   GEMINI_MODEL=gemini-2.0-flash-exp
   ```

2. Restart backend server

**Available Models:**
- `gemini-2.0-flash-exp` (latest, recommended)
- `gemini-1.5-flash` (fast)
- `gemini-1.5-flash-8b` (faster)
- `gemini-1.5-pro` (most capable)

---

### Problem: "Port 5000 is already in use"

**Symptoms:**
- Error: `EADDRINUSE: address already in use :::5000`
- Backend won't start

**Solutions:**

**Option 1: Change the port**
1. Edit `backend/.env`:
   ```env
   PORT=5001
   ```
2. Edit `frontend/vite.config.js`:
   ```javascript
   target: 'http://localhost:5001'
   ```
3. Restart both servers

**Option 2: Find and kill the process**
```powershell
# Find what's using port 5000
netstat -ano | findstr :5000

# Kill the process (replace PID with actual number)
taskkill /PID <PID> /F
```

---

### Problem: "Cannot connect to backend" / "Network Error"

**Symptoms:**
- Frontend shows "Failed to get response"
- Browser console: "Failed to fetch"
- No response from API calls

**Solutions:**
1. **Check if backend is running:**
   ```powershell
   curl http://localhost:5000/api/health
   ```
   Should return: `{"status":"ok","message":"Server is running"}`

2. **Verify backend started successfully:**
   - Check backend terminal for errors
   - Should show: "Server is running on http://localhost:5000"

3. **Check proxy configuration:**
   - Open `frontend/vite.config.js`
   - Verify: `target: 'http://localhost:5000'`

4. **Restart both servers:**
   ```powershell
   # Stop both (Ctrl+C)
   # Start backend
   cd backend && npm start
   # Start frontend
   cd frontend && npm run dev
   ```

---

### Problem: "Module not found" errors

**Symptoms:**
- Error: `Cannot find module 'express'`
- Error: `Cannot find module 'react'`
- Import errors in console

**Solutions:**

**For backend:**
```powershell
cd backend
Remove-Item node_modules -Recurse -Force
Remove-Item package-lock.json -Force
npm install
```

**For frontend:**
```powershell
cd frontend
Remove-Item node_modules -Recurse -Force
Remove-Item package-lock.json -Force
npm install
```

---

### Problem: "npm is not recognized"

**Symptoms:**
- Error: `npm : The term 'npm' is not recognized`

**Solutions:**
1. **Install Node.js:**
   - Download from https://nodejs.org/
   - Install LTS version
   - Restart PowerShell

2. **Check installation:**
   ```powershell
   node --version
   npm --version
   ```

3. **Add to PATH (if needed):**
   - Search "Environment Variables" in Windows
   - Edit PATH
   - Add: `C:\Program Files\nodejs\`

---

### Problem: TypeScript errors / Red underlines

**Symptoms:**
- Errors in VS Code
- Red squiggly lines in `.tsx` files
- "Cannot find module 'react'"

**Solutions:**
1. **Install dependencies:**
   ```powershell
   cd frontend
   npm install
   ```

2. **Restart VS Code:**
   - Close and reopen VS Code
   - Or: Ctrl+Shift+P → "Reload Window"

3. **Check tsconfig.json:**
   - Should have `"jsx": "react-jsx"`
   - Should include `"src"` in includes

---

### Problem: "Cannot GET /" in browser

**Symptoms:**
- Browser shows "Cannot GET /"
- Blank page at http://localhost:5000

**Solution:**
**You're on the wrong port!**
- Use: `http://localhost:3000` (Frontend) ✅
- Not: `http://localhost:5000` (Backend) ❌

The frontend is the UI, backend is just API!

---

### Problem: PowerShell script won't run

**Symptoms:**
- Error: "script is disabled on this system"
- `./start.ps1` doesn't work

**Solution:**
```powershell
# Allow script execution
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Then try again
./start.ps1
```

---

### Problem: Blank page / White screen

**Symptoms:**
- Frontend loads but shows nothing
- No errors in console

**Solutions:**
1. **Check browser console (F12):**
   - Look for JavaScript errors
   - Check Network tab for failed requests

2. **Hard refresh:**
   ```
   Ctrl + Shift + R (or Ctrl + F5)
   ```

3. **Clear cache:**
   ```
   Ctrl + Shift + Delete
   ```

4. **Check if Vite is running:**
   ```powershell
   cd frontend
   npm run dev
   ```

---

### Problem: Changes not appearing

**Symptoms:**
- Made code changes but don't see them
- Old version still showing

**Solutions:**
1. **Check file was saved** (Ctrl+S)

2. **Check correct file** (frontend vs backend)

3. **Restart dev server:**
   ```powershell
   # Stop with Ctrl+C
   npm run dev
   ```

4. **Clear browser cache** (Ctrl+Shift+R)

---

### Problem: Slow responses from AI

**Symptoms:**
- Takes 10+ seconds to respond
- Typing indicator for a long time

**Possible Causes:**
1. **Slow internet connection**
2. **Complex question** (longer to process)
3. **API rate limiting**
4. **First request** (cold start)

**Solutions:**
- Try shorter questions
- Check internet speed
- Wait a bit between requests
- Check Gemini API status: https://status.cloud.google.com/

---

### Problem: Messages not scrolling

**Symptoms:**
- New messages appear but don't auto-scroll
- Have to manually scroll down

**Solutions:**
1. **Check browser console** for errors

2. **Try refreshing** the page (F5)

3. **Check if `messagesEndRef` is working:**
   - Open `src/App.tsx`
   - Verify `useEffect` for scrolling exists

---

### Problem: Input field not working

**Symptoms:**
- Can't type in input box
- Input is grayed out

**Cause:**
- Input is disabled during message sending

**Solution:**
- Wait for current message to complete
- Check if there's an error (red banner)
- Refresh page if stuck

---

### Problem: CORS errors

**Symptoms:**
- Browser console: "CORS policy blocked"
- "Access-Control-Allow-Origin" error

**Solutions:**
1. **Check backend has CORS enabled:**
   - Open `backend/server.js`
   - Verify: `app.use(cors());`

2. **Make sure using proxy:**
   - Frontend should request `/api/chat`
   - Not `http://localhost:5000/api/chat`

3. **Check Vite proxy config:**
   - Open `frontend/vite.config.js`
   - Verify proxy settings exist

---

### Problem: "Build failed" errors

**Symptoms:**
- `npm run build` fails
- TypeScript errors during build

**Solutions:**
1. **Fix TypeScript errors:**
   - Check all `.tsx` files
   - Fix type errors shown

2. **Update dependencies:**
   ```powershell
   npm update
   ```

3. **Clean and rebuild:**
   ```powershell
   Remove-Item dist -Recurse -Force
   npm run build
   ```

---

## 🔍 Diagnostic Commands

### Check if everything is installed
```powershell
# Check Node.js
node --version

# Check npm
npm --version

# Check backend deps
cd backend
Test-Path node_modules

# Check frontend deps
cd ../frontend
Test-Path node_modules
```

### Check if servers are running
```powershell
# Check backend
curl http://localhost:5000/api/health

# Check frontend
curl http://localhost:3000
```

### Check environment variables
```powershell
cd backend
Get-Content .env
# Should show your API key
```

### View backend logs
```powershell
cd backend
npm start
# Watch for error messages
```

### View frontend logs
```powershell
cd frontend
npm run dev
# Watch for error messages
```

---

## 🆘 Still Having Issues?

### Checklist
- [ ] Node.js v16+ installed
- [ ] Dependencies installed in both folders
- [ ] `.env` file exists in backend
- [ ] API key in `.env` is valid
- [ ] Both servers are running
- [ ] Using correct URL (localhost:3000)
- [ ] No firewall blocking ports
- [ ] Browser console shows no errors

### Clean Install
If nothing works, try a complete reinstall:

```powershell
# Backend
cd backend
Remove-Item node_modules -Recurse -Force
Remove-Item package-lock.json -Force
npm cache clean --force
npm install

# Frontend
cd ../frontend
Remove-Item node_modules -Recurse -Force
Remove-Item package-lock.json -Force
npm cache clean --force
npm install

# Restart servers
cd ../backend && npm start
# New terminal:
cd frontend && npm run dev
```

### Get Help
1. Check browser console (F12)
2. Check backend terminal output
3. Read error messages carefully
4. Search error messages online
5. Check documentation files

---

## 📝 Error Message Decoder

| Error Message | What It Means | Solution |
|---------------|---------------|----------|
| "EADDRINUSE" | Port already in use | Change port or kill process |
| "MODULE_NOT_FOUND" | Dependencies missing | Run `npm install` |
| "API key not configured" | No API key in .env | Add GEMINI_API_KEY to .env |
| "Failed to fetch" | Can't reach backend | Start backend server |
| "CORS policy blocked" | Cross-origin error | Check CORS and proxy config |
| "Cannot find module 'react'" | React not installed | Run `npm install` in frontend |

---

**Remember: Most issues are solved by restarting the servers or reinstalling dependencies!** 🔄
