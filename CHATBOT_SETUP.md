# 🤖 EcoBot Chatbot Setup Guide

Your EcoVision app now has an **AI-powered environmental chatbot** using Google Gemini!

---

## 🎯 What EcoBot Can Do

- Answer questions about waste classification
- Provide recycling tips and best practices
- Explain composting and organic waste
- Guide on hazardous waste disposal
- Share sustainability and green living advice
- Educate about environmental conservation

---

## 🔑 Step 1: Get Gemini API Key (FREE)

### 1. Go to Google AI Studio:
Visit: **https://aistudio.google.com/app/apikey**

### 2. Sign in with Google Account

### 3. Click "Get API Key" or "Create API Key"

### 4. Copy your API key
- Looks like: `AIzaSyD...` (long string)
- Keep it safe!

---

## ⚙️ Step 2: Configure Backend

### 1. Create `.env` file in backend folder:

```bash
cd d:\Ecovision\backend
copy .env.example .env
```

### 2. Edit `.env` file and add your Gemini API key:

```env
# Gemini API Configuration (for chatbot)
GEMINI_API_KEY=AIzaSyD...your_actual_key_here...
```

**Important:** Replace `your_gemini_api_key_here` with your actual key!

---

## 📦 Step 3: Install Gemini SDK

```bash
cd d:\Ecovision\backend
venv\Scripts\activate.bat
pip install google-generativeai
```

---

## 🚀 Step 4: Restart Backend

```bash
cd d:\Ecovision\backend
venv\Scripts\activate.bat
python app/main.py
```

You should see:
```
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000
```

---

## 💻 Step 5: Test in Frontend

### 1. Make sure frontend is running:
```bash
cd d:\Ecovision\frontend
npm run dev
```

### 2. Open browser: `http://localhost:5173`

### 3. Click **"EcoBot Chat"** in sidebar

### 4. Try asking:
- "How do I recycle plastic bottles?"
- "What is composting?"
- "How can I reduce waste at home?"
- "What items are hazardous waste?"

---

## ✅ Features

### Chat Interface:
- 💬 Real-time AI responses
- 🌱 Environmental focus
- 📝 Conversation history (last 8 messages)
- ⚡ Quick question buttons
- 🎨 Beautiful UI with avatars

### Backend API:
- `/api/chatbot/chat` - Send messages
- `/api/chatbot/quick-tip` - Get random tips
- `/api/chatbot/health` - Check status

---

## 🎨 UI Features

### Chat Page Includes:
- User/Bot message bubbles
- Loading indicators with animations
- Quick question suggestions
- Error handling
- Auto-scroll to latest message
- Tips section

### Navigation:
- New "EcoBot Chat" menu item
- MessageCircle icon 💬
- Easy access from sidebar

---

## 🧪 Testing the Chatbot

### Test Questions:

**Waste Classification:**
```
- "What types of waste can be recycled?"
- "How do I identify hazardous waste?"
- "Can pizza boxes be recycled?"
```

**Sustainability:**
```
- "How can I reduce my carbon footprint?"
- "What are the best ways to save water?"
- "Tips for zero waste living?"
```

**Composting:**
```
- "How do I start composting at home?"
- "What can go in a compost bin?"
- "How long does composting take?"
```

---

## 🔧 Troubleshooting

### ❌ "Failed to get response"
**Cause:** API key not configured or invalid

**Fix:**
1. Check `.env` file has correct API key
2. Restart backend server
3. Verify key at: https://aistudio.google.com/app/apikey

---

### ❌ "ModuleNotFoundError: No module named 'google.generativeai'"
**Cause:** SDK not installed

**Fix:**
```bash
pip install google-generativeai
```

---

### ❌ Chatbot gives generic errors
**Cause:** API key might be expired or quota exceeded

**Fix:**
1. Generate new API key
2. Update `.env` file
3. Restart backend

---

### ⚠️ Slow responses
**Normal:** Gemini takes 2-5 seconds to respond
**If slower:** Check internet connection

---

## 💡 API Key Safety

### ✅ DO:
- Keep API key in `.env` file (backend only)
- Add `.env` to `.gitignore`
- Never commit API keys to Git
- Regenerate if accidentally exposed

### ❌ DON'T:
- Hardcode in source files
- Share publicly
- Commit to GitHub
- Use in frontend code

---

## 📊 Free Tier Limits

**Gemini 1.5 Flash (Free):**
- 15 requests per minute
- 1 million tokens per minute
- 1,500 requests per day

**Should be enough for:**
- Personal use ✅
- Testing ✅
- Small demos ✅
- Multiple users at once ⚠️ (might hit limits)

---

## 🎯 Model Details

**Using:** `gemini-1.5-flash`
- Fast responses (1-3 seconds)
- Good quality
- Free tier available
- Optimized for chat

**Configuration:**
- Temperature: 0.7 (balanced creativity)
- Max tokens: 1024 (medium responses)
- Context: Last 8 messages

---

## 🌟 Customization

### Change Personality:
Edit `backend/app/services/chatbot.py` → `system_context`

### Adjust Response Length:
```python
'max_output_tokens': 1024,  # Increase for longer responses
```

### Change Temperature:
```python
'temperature': 0.7,  # 0.0 = factual, 1.0 = creative
```

---

## 📁 File Structure

```
backend/
├── app/
│   ├── services/
│   │   └── chatbot.py              ← Gemini integration
│   ├── api/
│   │   └── chatbot_routes.py       ← Chat endpoints
│   └── main.py                     ← Updated with routes
└── .env                            ← API key here!

frontend/
└── src/
    ├── pages/
    │   └── Chatbot.jsx             ← Chat UI
    ├── components/
    │   └── Layout.jsx              ← Updated nav
    └── App.jsx                     ← Updated routes
```

---

## 🔄 Backend Routes

### POST `/api/chatbot/chat`
Send a message and get AI response

**Request:**
```json
{
  "message": "How do I recycle plastic?",
  "history": [
    {"role": "user", "content": "Hello"},
    {"role": "assistant", "content": "Hi! How can I help?"}
  ]
}
```

**Response:**
```json
{
  "response": "To recycle plastic...",
  "success": true
}
```

### GET `/api/chatbot/quick-tip`
Get random environmental tip

**Response:**
```json
{
  "tip": "Remember to clean containers before recycling!",
  "success": true
}
```

### GET `/api/chatbot/health`
Check chatbot status

**Response:**
```json
{
  "status": "available",
  "model": "gemini-1.5-flash"
}
```

---

## ✅ Quick Start Checklist

- [ ] Get Gemini API key from Google AI Studio
- [ ] Create `backend/.env` file
- [ ] Add `GEMINI_API_KEY=...` to `.env`
- [ ] Install: `pip install google-generativeai`
- [ ] Restart backend server
- [ ] Test chatbot in frontend
- [ ] Ask environmental questions!

---

## 🎉 Summary

**You now have:**
- ✅ AI-powered environmental chatbot
- ✅ Beautiful chat interface
- ✅ Integration with Gemini 1.5 Flash
- ✅ Environmental knowledge base
- ✅ Quick question suggestions
- ✅ Conversation history
- ✅ Error handling

**EcoBot is ready to help users learn about sustainability!** 🌱🤖

---

## 📝 Example Conversation

**User:** "How do I recycle plastic bottles?"

**EcoBot:** "🔄 Great question! Here's how to recycle plastic bottles properly:

1. **Empty & Rinse**: Remove all liquid and rinse the bottle
2. **Remove caps**: Some facilities require caps removed
3. **Check the number**: Look for recycling number (usually #1 or #2)
4. **Place in recycling bin**: Put with other recyclables

💡 Tip: Crushing bottles saves space in your recycling bin! Most plastic bottles are #1 (PETE) and are highly recyclable. ♻️"

---

Need help? Check the troubleshooting section or ask in EcoBot itself! 😄
