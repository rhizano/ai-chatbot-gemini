# 🤖## 📖 Documentation Quick Links

- 🚀 **[Quick Start Guide](QUICKSTART.md)** - Get started in 5 minutes
- 🔑 **[API Key Setup](API_KEY_SETUP.md)** - How to configure your Gemini API key
- 🪟 **[Windows Setup Guide](WINDOWS_SETUP.md)** - Detailed Windows installation steps
- 📁 **[Project Structure](STRUCTURE.md)** - Complete file structure and architecture
- 📇 **[Quick Reference](QUICK_REFERENCE.md)** - Commands and configuration cheat sheet
- 📋 **[Project Summary](SUMMARY.md)** - What was built and how it works
- 🎨 **[Design Overview](DESIGN.md)** - UI/UX design and animations
- 🔧 **[Troubleshooting](TROUBLESHOOTING.md)** - Solutions to common problemsbot with Gemini API

A full-stack real-time AI chatbot application powered by Google's Gemini API. Built with React (Vite + TypeScript) for the frontend and Node.js/Express for the backend.

## � Documentation Quick Links

- 🚀 **[Quick Start Guide](QUICKSTART.md)** - Get started in 5 minutes
- 🔑 **[API Key Setup](API_KEY_SETUP.md)** - How to configure your Gemini API key
- 🪟 **[Windows Setup Guide](WINDOWS_SETUP.md)** - Detailed Windows installation steps
- 📁 **[Project Structure](STRUCTURE.md)** - Complete file structure and architecture
- 📇 **[Quick Reference](QUICK_REFERENCE.md)** - Commands and configuration cheat sheet
- 📋 **[Project Summary](SUMMARY.md)** - What was built and how it works

## �📋 Features

- 💬 Real-time AI chat interface
- 🎨 Modern, responsive UI with gradient design
- ⚡ Fast and lightweight (Vite + React)
- 🔒 Secure API key management with environment variables
- 📱 Mobile-friendly responsive design
- ⏳ Loading states and typing indicators
- ❌ Error handling and user feedback
- 🎯 Clean and intuitive user experience

## 🏗️ Project Structure

```
ai-chatbot-gemini/
├── backend/
│   ├── server.js          # Express server with Gemini API integration
│   ├── package.json       # Backend dependencies
│   ├── .env              # Environment variables (API keys)
│   ├── .env.example      # Environment variables template
│   └── .gitignore        # Git ignore rules
│
└── frontend/
    ├── src/
    │   ├── App.tsx       # Main chat component
    │   ├── App.css       # Chat styling
    │   ├── main.tsx      # React entry point
    │   └── index.css     # Global styles
    ├── index.html        # HTML template
    ├── vite.config.js    # Vite configuration
    ├── tsconfig.json     # TypeScript configuration
    └── package.json      # Frontend dependencies
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Google Gemini API key

### 1️⃣ Get Your Gemini API Key

1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy your API key

### 2️⃣ Backend Setup

```powershell
# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Create .env file and add your API key
# Copy .env.example to .env
Copy-Item .env.example .env

# Edit .env and add your Gemini API key:
# GEMINI_API_KEY=your_actual_api_key_here
# PORT=5000
```

**Edit the `.env` file and replace `your_actual_api_key_here` with your actual Gemini API key.**

### 3️⃣ Frontend Setup

```powershell
# Navigate to frontend directory (from project root)
cd frontend

# Install dependencies
npm install
```

## 🎮 Running the Application

You'll need two terminal windows:

### Terminal 1: Start Backend Server

```powershell
cd backend
npm start
```

The backend server will start on `http://localhost:5000`

### Terminal 2: Start Frontend Development Server

```powershell
cd frontend
npm run dev
```

The frontend will start on `http://localhost:3000`

### 🌐 Access the Application

Open your browser and navigate to:
```
http://localhost:3000
```

## 📡 API Endpoints

### Backend API

- **Health Check**
  - `GET /api/health`
  - Returns server status

- **Chat**
  - `POST /api/chat`
  - Body: `{ "message": "Your message here" }`
  - Returns: `{ "response": "AI response" }`

- **Chat Streaming** (Optional)
  - `POST /api/chat/stream`
  - Body: `{ "message": "Your message here" }`
  - Returns: Server-Sent Events stream

## 🔧 Configuration

### Backend Configuration (`.env`)

```env
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-2.0-flash-exp
PORT=5000
```

**Available Gemini Models:**
- `gemini-2.0-flash-exp` - Latest Gemini 2.0 Flash (recommended, default)
- `gemini-1.5-flash` - Fast and efficient
- `gemini-1.5-flash-8b` - Smaller, faster model
- `gemini-1.5-pro` - Most capable model

### Frontend Proxy Configuration

The frontend is configured to proxy API requests to the backend. This is set in `vite.config.js`:

```javascript
server: {
  port: 3000,
  proxy: {
    '/api': {
      target: 'http://localhost:5000',
      changeOrigin: true,
    }
  }
}
```

## 🎨 Customization

### Styling

- **App.css**: Contains all chat interface styles
- **index.css**: Global styles
- Colors use a purple gradient theme (`#667eea` to `#764ba2`)

### Gemini Model

To change the Gemini model, edit `backend/.env`:

```env
GEMINI_MODEL=gemini-2.0-flash-exp
```

Available models:
- `gemini-2.0-flash-exp` - Latest Gemini 2.0 Flash (default, recommended)
- `gemini-1.5-flash` - Fast and efficient  
- `gemini-1.5-flash-8b` - Smaller, faster model
- `gemini-1.5-pro` - Most capable model for complex tasks

## 🛠️ Development

### Backend Development

```powershell
cd backend
npm run dev  # Uses Node's --watch flag for auto-reload
```

### Frontend Development

```powershell
cd frontend
npm run dev  # Vite dev server with hot module replacement
```

## 📦 Building for Production

### Build Frontend

```powershell
cd frontend
npm run build
```

This creates an optimized production build in the `dist` folder.

### Serve Production Build

```powershell
cd frontend
npm run preview
```

## 🐛 Troubleshooting

### Issue: "Gemini API key not configured"

**Solution**: Make sure you've created the `.env` file in the backend directory and added your API key:
```env
GEMINI_API_KEY=your_actual_api_key_here
```

### Issue: Backend connection error

**Solution**: 
1. Ensure the backend server is running on port 5000
2. Check if another application is using port 5000
3. Try changing the port in `.env` and `vite.config.js`

### Issue: CORS errors

**Solution**: The backend already includes CORS middleware. If you still see errors, make sure you're accessing the frontend through the Vite dev server (port 3000), not by opening the HTML file directly.

### Issue: Module not found errors

**Solution**: Make sure you've installed dependencies in both directories:
```powershell
cd backend && npm install
cd ../frontend && npm install
```

## 🔐 Security Notes

- ⚠️ **Never commit your `.env` file** to version control
- The `.env` file is already in `.gitignore`
- Keep your Gemini API key confidential
- In production, use proper environment variable management

## 📚 Technologies Used

### Frontend
- **React 18**: UI library
- **TypeScript**: Type-safe development
- **Vite**: Fast build tool and dev server
- **Axios**: HTTP client for API requests
- **CSS3**: Modern styling with gradients and animations

### Backend
- **Node.js**: JavaScript runtime
- **Express**: Web application framework
- **@google/generative-ai**: Official Gemini API client
- **dotenv**: Environment variable management
- **cors**: Cross-Origin Resource Sharing middleware

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 📧 Support

If you have any questions or need help, please open an issue on the repository.

---

**Enjoy chatting with your AI assistant! 🚀**
