# FundAI - Quick Start Guide

## 🚀 Quick Setup (5 Minutes)

### Step 1: Install Backend Dependencies
```bash
cd /fundai/backend
pip install -r requirements.txt
```

### Step 2: Install Frontend Dependencies
```bash
cd /fundai/frontend
yarn install
```

### Step 3: Verify Environment Variables

**Backend** (`/fundai/backend/.env`):
```
✓ SUPABASE_URL - Already configured
✓ SUPABASE_KEY - Already configured
✓ GEMINI_API_KEY - Already configured
✓ STRIPE_API_KEY - Already configured
✓ REACT_APP_BACKEND_URL - Set to http://localhost:8001
```

**Frontend** (`/fundai/frontend/.env`):
```
✓ REACT_APP_BACKEND_URL - Set to http://localhost:8001/api
✓ REACT_APP_SUPABASE_URL - Already configured
✓ REACT_APP_SUPABASE_ANON_KEY - Already configured
✓ REACT_APP_STRIPE_PUBLISHABLE_KEY - Already configured
```

### Step 4: Start the Backend Server
```bash
cd /fundai/backend
uvicorn server:app --host 0.0.0.0 --port 8001 --reload
```

Backend will be running at: http://localhost:8001
API documentation: http://localhost:8001/docs

### Step 5: Start the Frontend (In a New Terminal)
```bash
cd /fundai/frontend
yarn start
```

Frontend will be running at: http://localhost:3000

## ✅ Verify Everything Works

1. **Open** http://localhost:3000
2. **Click** "Get Started" to register/login
3. **Create** a test campaign
4. **Test** AI features (title optimization, description enhancement, chatbot)
5. **Test** payment flow with Stripe test cards

## 🧪 Test Stripe Payments

Use these test card numbers:
- **Success**: 4242 4242 4242 4242
- **Decline**: 4000 0000 0000 0002

Any future expiry date (e.g., 12/34), any CVC (e.g., 123), any ZIP code

## 📊 Database

Your Supabase database is already configured at:
- **Project**: owiswasjugljbntqeuad
- **URL**: https://owiswasjugljbntqeuad.supabase.co

All tables are set up and ready to use.

## 🔧 Common Issues & Solutions

### Backend won't start?
```bash
# Make sure you're in the backend directory
cd /fundai/backend

# Check if dependencies are installed
pip list | grep fastapi
pip list | grep supabase

# Reinstall if needed
pip install -r requirements.txt
```

### Frontend won't start?
```bash
# Make sure you're in the frontend directory
cd /fundai/frontend

# Clear cache and reinstall
rm -rf node_modules yarn.lock
yarn install
```

### API calls fail?
1. Check backend is running on port 8001
2. Verify REACT_APP_BACKEND_URL in frontend/.env is correct
3. Check browser console for CORS errors

### Supabase connection issues?
1. Verify SUPABASE_URL and SUPABASE_KEY in backend/.env
2. Check your Supabase project is active
3. Test connection: http://localhost:8001/docs

## 🎯 Next Steps

1. **Create an Admin User**: Register normally, then update the user in Supabase dashboard to set `is_admin: true`
2. **Test All Features**: Campaign creation, AI optimization, payments, comments
3. **Customize**: Update branding, colors, and content
4. **Deploy**: Follow deployment guide in README.md

## 📁 Project Structure Summary

```
/fundai/
├── backend/
│   ├── .env              ← Environment variables (configured)
│   ├── server.py         ← Main FastAPI application
│   └── requirements.txt  ← Python dependencies (minimal)
│
└── frontend/
    ├── .env              ← Environment variables (configured)
    ├── src/              ← React source code
    ├── public/           ← Static assets
    └── package.json      ← Node dependencies
```

## 🔐 Security Checklist

- ✅ .env files are in .gitignore
- ✅ Passwords are hashed with bcrypt
- ✅ Supabase handles auth securely
- ✅ Stripe test mode enabled
- ✅ CORS configured for localhost

## 💡 Pro Tips

- Use Google Chrome DevTools to debug API calls
- Check backend logs for detailed error messages
- Supabase dashboard has real-time database viewer
- FastAPI docs at /docs are interactive for testing APIs

## 📞 Need Help?

- Backend logs: Check the terminal where uvicorn is running
- Frontend logs: Open browser DevTools console (F12)
- Supabase logs: Check your Supabase dashboard
- API testing: Use http://localhost:8001/docs

---

**You're all set! 🎉 Start building amazing crowdfunding campaigns with AI!**
