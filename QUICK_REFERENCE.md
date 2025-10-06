# 📇 Quick Reference Card

## 🚀 Start the App

```powershell
./start.ps1
```
**Or manually:**
```powershell
# Terminal 1
cd backend && npm start

# Terminal 2
cd frontend && npm run dev
```

## 🌐 URLs

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Backend | http://localhost:5000 |
| Health Check | http://localhost:5000/api/health |

## 📝 Important Files

| File | Purpose |
|------|---------|
| `backend/.env` | **API key goes here!** |
| `backend/server.js` | Backend server code |
| `frontend/src/App.tsx` | Frontend chat UI |
| `frontend/src/App.css` | Styling |
| `start.ps1` | Startup script |

## 🔑 API Key Setup

1. Get key: https://makersuite.google.com/app/apikey
2. Edit: `backend/.env`
3. Add: `GEMINI_API_KEY=your_key_here`
4. Set model: `GEMINI_MODEL=gemini-2.0-flash-exp`
5. Save & restart backend

## 📦 Installation Commands

```powershell
# Backend
cd backend
npm install

# Frontend
cd frontend
npm install
```

## 🛠️ Development Commands

| Command | What it does |
|---------|-------------|
| `npm start` | Start backend (production) |
| `npm run dev` | Start backend (with auto-reload) |
| `npm run dev` | Start frontend dev server |
| `npm run build` | Build frontend for production |
| `npm run preview` | Preview production build |

## 🐛 Common Issues

| Problem | Solution |
|---------|----------|
| "API key not configured" | Add key to `backend/.env` |
| "Port already in use" | Change port in `.env` and `vite.config.js` |
| "Module not found" | Run `npm install` in that directory |
| "Cannot connect to backend" | Make sure backend is running on port 5000 |

## 📁 Project Structure

```
ai-chatbot-gemini/
├── backend/        # Express server + Gemini API
├── frontend/       # React + Vite app
├── README.md       # Full documentation
├── QUICKSTART.md   # Quick start guide
└── start.ps1       # Startup script
```

## 🔧 Configuration

### Change Backend Port
Edit `backend/.env`:
```env
PORT=5001
```

Edit `frontend/vite.config.js`:
```javascript
target: 'http://localhost:5001'
```

### Change Frontend Port
Edit `frontend/vite.config.js`:
```javascript
server: { port: 3001 }
```

### Change AI Model
Edit `backend/.env`:
```env
GEMINI_MODEL=gemini-2.0-flash-exp
```

**Available models:**
- `gemini-2.0-flash-exp` (default, recommended)
- `gemini-1.5-flash` (fast)
- `gemini-1.5-flash-8b` (faster)
- `gemini-1.5-pro` (most capable)

## 🎨 Customization

| What | Where |
|------|-------|
| Colors | `frontend/src/App.css` (search for `#667eea`, `#764ba2`) |
| Welcome message | `frontend/src/App.tsx` (initial message state) |
| Chat behavior | `frontend/src/App.tsx` (handleSendMessage function) |
| API endpoints | `backend/server.js` |

## 📡 API Endpoints

```javascript
// Health check
GET /api/health

// Send message
POST /api/chat
Body: { "message": "Hello!" }

// Streaming (optional)
POST /api/chat/stream
Body: { "message": "Tell me a story" }
```

## 🧪 Testing

```powershell
# Test backend health
curl http://localhost:5000/api/health

# Test chat endpoint
curl -X POST http://localhost:5000/api/chat `
  -H "Content-Type: application/json" `
  -d '{"message":"Hello"}'
```

## 📚 Documentation

| File | Description |
|------|-------------|
| `README.md` | Complete documentation |
| `QUICKSTART.md` | Quick start guide |
| `API_KEY_SETUP.md` | API key instructions |
| `WINDOWS_SETUP.md` | Windows installation |
| `STRUCTURE.md` | Project structure |
| `SUMMARY.md` | Project summary |

## 🆘 Help & Resources

- [Google Gemini API Docs](https://ai.google.dev/docs)
- [React Documentation](https://react.dev/)
- [Vite Guide](https://vitejs.dev/guide/)
- [Express.js Docs](https://expressjs.com/)

## ✅ Pre-flight Checklist

Before starting:
- [ ] Node.js installed (`node --version`)
- [ ] Dependencies installed (`npm install` in both dirs)
- [ ] API key added to `backend/.env`
- [ ] `.env` file exists in backend folder
- [ ] No other apps using ports 3000 or 5000

## 🎯 Usage Flow

1. Start servers (use `start.ps1`)
2. Open http://localhost:3000
3. Type message in input box
4. Press Enter or click Send button
5. Wait for AI response
6. Continue conversation!

## 🔐 Security Checklist

- [x] API key in `.env` (not in code)
- [x] `.env` in `.gitignore`
- [x] `.env.example` for reference
- [x] CORS configured
- [x] Input validation on backend

## 💡 Pro Tips

1. **Use TypeScript** - Catch errors before runtime
2. **Check browser console** - F12 for debug info
3. **Monitor backend terminal** - See API calls in real-time
4. **Test endpoints individually** - Use curl or Postman
5. **Clear browser cache** - If seeing old version

## 🎉 Quick Win

Fastest way to see it work:
```powershell
cd c:\VSCode\ai-chatbot-gemini
./start.ps1
```
Wait 5 seconds, open http://localhost:3000, type "Hello!" ✨

---

**Print this and keep it handy!** 📌
