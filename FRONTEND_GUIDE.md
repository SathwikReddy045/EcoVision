# EcoVision Frontend Guide

## 🎨 UI Design Overview

The frontend has been completely redesigned with a modern, clean **white and green** theme.

### Key Features

✅ **Login Page** - Simple authentication (accepts any credentials for demo)
✅ **Sidebar Navigation** - Easy access to all features
✅ **Dashboard** - Overview with statistics and quick actions
✅ **Upload Classify** - Upload images for classification
✅ **Live Scanner** - Real-time camera-based classification
✅ **Past Detections** - View and manage classification history
✅ **Local Storage** - Automatic saving of all detections (up to 100)

---

## 📁 New File Structure

```
frontend/src/
├── App.jsx                    # Main app with routing
├── main.jsx                   # Entry point
├── index.css                  # Global styles (white & green theme)
├── pages/
│   ├── Login.jsx             # Login page
│   ├── Dashboard.jsx         # Home dashboard
│   ├── UploadClassify.jsx    # Image upload page
│   ├── LiveScanner.jsx       # Camera scanner page
│   └── PastDetections.jsx    # History page
├── components/
│   ├── Layout.jsx            # Main layout with sidebar
│   ├── ResultCard.jsx        # Classification result display
│   └── ClassInfo.jsx         # Class information modal
├── services/
│   └── api.js                # API calls to backend
└── utils/
    └── storage.js            # LocalStorage utilities
```

---

## 🎨 Design Theme

### Color Palette

- **Primary Green**: `#22c55e` (Green 500)
- **Background**: `#f9fafb` (Gray 50)
- **Text**: `#1f2937` (Gray 800)
- **Borders**: `#e5e7eb` (Gray 200)
- **White**: `#ffffff`

### Category Colors

- 🟢 **Recyclable**: Green (`#22c55e`)
- 🔴 **Non-Recyclable**: Red (`#ef4444`)
- 🟡 **Hazardous**: Yellow (`#eab308`)
- 🔵 **Organic**: Blue (`#3b82f6`)

---

## 🚀 Running the Frontend

### Install Dependencies

```bash
cd d:\Ecovision\frontend
npm install
```

This will install:
- React 18
- React Router DOM (for navigation)
- Vite
- TailwindCSS
- Axios
- React Webcam
- Lucide React (icons)

### Start Development Server

```bash
npm run dev
```

Frontend will run on: `http://localhost:5173`

### Build for Production

```bash
npm run build
```

---

## 🔐 Authentication

The login system uses **localStorage** for demo purposes:

- **Login**: Enter any email and password
- **Logout**: Click logout in sidebar
- **Auto-login**: Stays logged in on page refresh

**Storage Key**: `ecovision_auth`

---

## 💾 Past Detections Storage

All classifications are automatically saved to browser localStorage.

### Storage Features

- **Automatic Saving**: Every classification is saved
- **Limit**: Keeps last 100 detections
- **Data Stored**:
  - Image preview (base64)
  - Classification result
  - Confidence scores
  - Timestamp
  - Source (upload or camera)

### Storage Functions

```javascript
import { 
  saveDetection, 
  getDetections, 
  deleteDetection, 
  clearAllDetections,
  getDetectionStats 
} from './utils/storage'

// Save a detection
saveDetection({
  prediction: { class: 'Recyclable', confidence: 0.95 },
  imageUrl: 'data:image/...',
  source: 'upload'
})

// Get all detections
const detections = getDetections()

// Delete one detection
deleteDetection(detectionId)

// Clear all
clearAllDetections()

// Get statistics
const stats = getDetectionStats()
// Returns: { total, recyclable, nonRecyclable, hazardous, organic }
```

**Storage Key**: `ecovision_detections`

---

## 🧭 Navigation Structure

```
/ (root) → Redirects to /login or /dashboard
│
├── /login → Login page
│
└── (Authenticated Routes)
    ├── /dashboard → Home dashboard
    ├── /upload → Upload & classify
    ├── /live-scan → Live camera scanner
    └── /history → Past detections
```

---

## 📱 Pages Overview

### 1. **Login Page** (`/login`)
- Clean, centered design
- Email and password inputs
- Demo mode notice
- Auto-redirect if already logged in

### 2. **Dashboard** (`/dashboard`)
- Statistics cards (total scans, recyclable, etc.)
- Quick action cards (Upload, Live Scan)
- Info banner with link to history

### 3. **Upload Classify** (`/upload`)
- Drag & drop image upload
- Classification results
- Tips for best results
- Auto-saves to history

### 4. **Live Scanner** (`/live-scan`)
- Real-time camera feed
- Capture button
- Classification results
- Camera tips

### 5. **Past Detections** (`/history`)
- Grid view of all detections
- Filter by category
- Delete individual items
- Clear all button
- Statistics footer

---

## 🎯 Component Details

### Layout Component
- Responsive sidebar (desktop & mobile)
- Navigation menu
- Logout button
- Active route highlighting

### ResultCard Component
- Main classification result
- Confidence bar
- Recommendations
- All predictions breakdown

### ClassInfo Component (Modal)
- Category descriptions
- Example items
- Color-coded display

---

## 📦 Dependencies Added

```json
{
  "react-router-dom": "^6.20.0"  // New for navigation
}
```

---

## ✨ UI Improvements

### Before → After

❌ **Old Design**:
- Dark theme (slate/gray)
- Single page
- No navigation
- No history
- No login

✅ **New Design**:
- Clean white & green theme
- Multi-page with routing
- Sidebar navigation
- Full history with storage
- Login authentication
- Modern card-based layout
- Better typography
- Smooth transitions
- Custom green scrollbar

---

## 🎨 Custom Styling

### Scrollbar
- Custom green scrollbar matching theme
- Smooth hover effects

### Transitions
- Smooth page transitions
- Hover effects on cards
- Button state changes
- Image zoom on hover

### Responsive Design
- Mobile-friendly sidebar
- Responsive grid layouts
- Touch-friendly buttons
- Optimized for all screen sizes

---

## 🔧 Tips for Development

1. **Hot Reload**: Vite provides instant hot reload
2. **Browser DevTools**: Check localStorage in Application tab
3. **API Errors**: Check browser console for detailed errors
4. **Styling**: Use Tailwind classes for consistency

---

## 🐛 Troubleshooting

### CSS Not Loading
- Make sure you ran `npm install`
- Check that TailwindCSS is properly configured

### Navigation Not Working
- Ensure `react-router-dom` is installed
- Check browser console for errors

### Images Not Showing in History
- Images are stored as base64 in localStorage
- Browser localStorage has ~5-10MB limit
- Old detections are auto-removed after 100 items

### Can't Login
- Any email/password works in demo mode
- Check browser console for JavaScript errors

---

## 🎉 Features Checklist

✅ Login page with authentication
✅ Beautiful white & green theme
✅ Sidebar navigation (responsive)
✅ Dashboard with statistics
✅ Upload image option
✅ Live camera scanner option
✅ Past detections page
✅ Filter detections by category
✅ Delete individual detections
✅ Clear all detections
✅ Auto-save to localStorage
✅ Responsive design
✅ Modern icons (Lucide React)
✅ Smooth animations
✅ Custom scrollbar
✅ Professional typography

---

## 🚀 Next Steps

1. Run `npm install` in the frontend directory
2. Run `npm run dev` to start the dev server
3. Open `http://localhost:5173` in your browser
4. Login with any credentials
5. Explore all the new features!

**Note**: Make sure the backend is running on `http://localhost:8000` for full functionality.
