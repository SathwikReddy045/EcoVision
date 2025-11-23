# EcoVision - Quick Start Guide

## 📋 Prerequisites
- Python 3.8+ installed
- Node.js 16+ installed
- Dataset in `DataSet/` folder

## 🚀 Step-by-Step Setup

### Step 1: Install Backend Dependencies

```bash
cd backend
python -m venv venv

# On Windows (Command Prompt)
venv\Scripts\activate.bat
pip install -r requirements.txt

# On Windows (PowerShell) - if execution policy allows
.\venv\Scripts\activate.ps1
pip install -r requirements.txt
```

### Step 2: Analyze Your Dataset

Before training, let's analyze the dataset:

```bash
# Make sure you're in backend directory with venv activated
python scripts/prepare_dataset.py
```

This will:
- Count images in each category
- Check for corrupted images
- Show class distribution
- Generate visualization plots

### Step 3: Train the Model

```bash
# Make sure you're in backend directory with venv activated
python scripts/train_model.py
```

This will:
- Load and preprocess images
- Train MobileNetV2 model
- Fine-tune for better accuracy
- Convert to TensorFlow Lite
- Save models in `backend/models/`

**Expected time**: 30-60 minutes depending on dataset size and hardware

### Step 4: Start Backend Server

```bash
# Make sure you're in backend directory with venv activated
python app/main.py
```

Backend will run on: `http://localhost:8000`
API docs: `http://localhost:8000/docs`

### Step 5: Install Frontend Dependencies

Open a NEW terminal:

```bash
cd frontend
npm install
```

### Step 6: Start Frontend Server

```bash
# In frontend directory
npm run dev
```

Frontend will run on: `http://localhost:5173`

## 🎉 You're Done!

Open your browser to `http://localhost:5173` and start classifying waste!

## 🐛 Troubleshooting

### PowerShell Execution Policy Error

If you get "scripts is disabled" error:
1. Use Command Prompt instead of PowerShell, OR
2. Run: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

### TensorFlow Installation Issues

If TensorFlow fails to install:
1. Make sure Python is 64-bit: `python -c "import platform; print(platform.architecture())"`
2. Try: `pip install tensorflow --upgrade`
3. For CPU-only: `pip install tensorflow-cpu`

### Model Not Found Error

If backend says "Model not found":
1. Make sure you ran `python scripts/train_model.py`
2. Check if `backend/models/waste_classifier.tflite` exists

### Port Already in Use

If port 8000 or 5173 is busy:
- Backend: Change port in `backend/.env` (PORT=8001)
- Frontend: Change port in `frontend/vite.config.js`

### Dataset Issues

If training fails:
1. Check dataset structure:
   ```
   DataSet/
   ├── Recyclable/
   ├── Non-Recyclable/
   ├── Hazardous/
   └── Organic/
   ```
2. Each folder should contain image files (.jpg, .png)
3. Run `python scripts/prepare_dataset.py` to verify

## 📊 Expected Results

- **Training Accuracy**: 85-95% (depends on dataset)
- **Model Size**: 8-12 MB
- **Inference Time**: 100-300ms per image on CPU

## 🔄 Workflow Summary

1. **Prepare** → Run `prepare_dataset.py`
2. **Train** → Run `train_model.py` (wait 30-60 min)
3. **Backend** → Run `python app/main.py`
4. **Frontend** → Run `npm run dev`
5. **Use** → Open browser to `localhost:5173`

## 💡 Tips

- Use good quality images for better results
- Ensure proper lighting when capturing photos
- Clean the lens before using camera
- Try different angles if classification is uncertain
