# 🔑 IMPORTANT: Setup Your Gemini API Key

## ⚠️ REQUIRED STEP - The app won't work without this!

### Quick Setup (2 minutes)

#### Step 1: Get Your API Key

1. **Visit Google AI Studio:**
   - Go to: https://makersuite.google.com/app/apikey
   - Or search "Google AI Studio API Key"

2. **Sign in with your Google Account**
   - Any Google account works (Gmail, Workspace, etc.)

3. **Create API Key**
   - Click the "**Create API Key**" button
   - Select "**Create API key in new project**" (or use existing)
   - Copy the key that appears (looks like: `AIzaSyC...`)

4. **Keep it safe!**
   - Save it somewhere temporarily
   - Don't share it publicly
   - Don't commit it to Git

#### Step 2: Add to Your Project

**On Windows (PowerShell):**
```powershell
# Navigate to backend folder
cd c:\VSCode\ai-chatbot-gemini\backend

# Create .env file from template
Copy-Item .env.example .env

# Open in notepad
notepad .env
```

**Edit the `.env` file:**
```env
GEMINI_API_KEY=AIzaSyC_YOUR_ACTUAL_KEY_HERE
GEMINI_MODEL=gemini-2.0-flash-exp
PORT=5000
```

**Replace `AIzaSyC_YOUR_ACTUAL_KEY_HERE` with your real key!**

**Model Options:**
- `gemini-2.0-flash-exp` - Latest Gemini 2.0 (default, recommended)
- `gemini-1.5-flash` - Fast and efficient
- `gemini-1.5-flash-8b` - Smaller, faster
- `gemini-1.5-pro` - Most capable

#### Step 3: Save and Close

- Save the file (Ctrl+S)
- Close notepad
- **Done!** ✅

## 🔍 Verify It's Working

Start the backend server:
```powershell
cd c:\VSCode\ai-chatbot-gemini\backend
npm start
```

You should see:
```
Server is running on http://localhost:5000
```

If you see errors about API key, double-check your `.env` file.

## ❌ Common Mistakes

### ❌ Wrong: Using the example key
```env
GEMINI_API_KEY=your_gemini_api_key_here
```
**This won't work!** Replace with your actual key.

### ❌ Wrong: Adding quotes
```env
GEMINI_API_KEY="AIzaSyC..."
```
**Don't use quotes!** Just the key itself.

### ❌ Wrong: Spaces around equals
```env
GEMINI_API_KEY = AIzaSyC...
```
**No spaces!** Should be `KEY=value`

### ✅ Correct Format
```env
GEMINI_API_KEY=AIzaSyCxxxxxxxxxxxxxxxxxxxxxxxxxxx
GEMINI_MODEL=gemini-2.0-flash-exp
PORT=5000
```

## 🔐 Security Reminders

### DO ✅
- Keep your API key in the `.env` file
- Add `.env` to `.gitignore` (already done)
- Keep your API key secret
- Use `.env.example` to share templates

### DON'T ❌
- Commit `.env` to Git
- Share your API key publicly
- Post it in forums or chat
- Hard-code it in your source files
- Upload it to GitHub

## 💰 API Costs

### Free Tier (Google Gemini)
- **60 requests per minute**
- **Free up to usage limits**
- Perfect for development and testing

Check current limits at: https://ai.google.dev/pricing

## 🔄 What If I Need a New Key?

1. Go back to https://makersuite.google.com/app/apikey
2. Create a new API key
3. Update `backend/.env` with the new key
4. Restart the backend server

## 🧪 Testing Your API Key

Once you've added your key, test it:

```powershell
# Start backend
cd backend
npm start

# In another terminal, test the endpoint
curl -X POST http://localhost:5000/api/chat -H "Content-Type: application/json" -d "{\"message\":\"Hello\"}"
```

You should get a response like:
```json
{"response":"Hello! How can I help you today?"}
```

## 📧 Need Help?

If you're having issues with the API key:

1. **Check the format** - No quotes, no spaces, just the key
2. **Verify it's valid** - Test at https://ai.google.dev/
3. **Check the file location** - Must be `backend/.env`
4. **Restart the server** - Changes require restart
5. **Check for typos** - Key must be exact

## 🎯 Quick Reference

| What | Where |
|------|-------|
| Get API Key | https://makersuite.google.com/app/apikey |
| File Location | `backend/.env` |
| Variable Name | `GEMINI_API_KEY` |
| Format | `GEMINI_API_KEY=your_key_here` |
| Documentation | https://ai.google.dev/docs |

## ✨ You're Ready!

Once you've added your API key:
1. ✅ Start the backend: `cd backend && npm start`
2. ✅ Start the frontend: `cd frontend && npm run dev`
3. ✅ Open http://localhost:3000
4. ✅ Start chatting!

---

**Important:** This is the ONLY setup step that's not automated. Make sure you do this before running the app! 🔑
