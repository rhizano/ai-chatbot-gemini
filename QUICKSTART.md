# 🚀 Quick Start Guide

## Installation & Setup (5 minutes)

### Step 1: Install Backend Dependencies
```powershell
cd backend
npm install
```

### Step 2: Configure Environment Variables
```powershell
# Create .env file from template
Copy-Item .env.example .env
```

**Important:** Edit `backend/.env` and add your Gemini API key:
```env
GEMINI_API_KEY=your_actual_gemini_api_key_here
PORT=5000
```

Get your API key from: https://makersuite.google.com/app/apikey

### Step 3: Install Frontend Dependencies
```powershell
cd ../frontend
npm install
```

## Running the Application

### Option 1: Using Two Terminals (Recommended)

**Terminal 1 - Backend:**
```powershell
cd backend
npm start
```
✅ Backend running on http://localhost:5000

**Terminal 2 - Frontend:**
```powershell
cd frontend
npm run dev
```
✅ Frontend running on http://localhost:3000

### Option 2: PowerShell Script

Create a file `start.ps1` in the project root:
```powershell
# Start backend in background
Start-Process powershell -ArgumentList "-NoExit", "-Command", "cd backend; npm start"

# Wait a moment for backend to start
Start-Sleep -Seconds 3

# Start frontend
cd frontend
npm run dev
```

Run it:
```powershell
./start.ps1
```

## First Time Testing

1. Open browser to http://localhost:3000
2. You should see the chat interface with a welcome message
3. Type a message like "Hello, tell me a joke!"
4. The AI should respond within a few seconds

## Troubleshooting

### "API key not configured" error
- Check that `backend/.env` exists
- Verify the API key is correctly set
- Restart the backend server

### "Cannot connect" error
- Ensure backend is running on port 5000
- Check if another app is using port 5000
- Verify the Vite proxy configuration

### Installation errors
- Make sure you're in the correct directory
- Try deleting `node_modules` and `package-lock.json`, then run `npm install` again
- Ensure you have Node.js v16+ installed: `node --version`

## Next Steps

- Customize the UI in `frontend/src/App.css`
- Modify the chat behavior in `frontend/src/App.tsx`
- Add new API endpoints in `backend/server.js`
- Experiment with different Gemini models

Happy coding! 🎉
