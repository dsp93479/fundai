# FundAI - AI-Powered Crowdfunding Platform

FundAI is a modern crowdfunding platform that leverages AI to help campaign creators optimize their campaigns and predict success probability. Built with FastAPI, React, Supabase, and integrated with Gemini AI and Stripe payments.

## 🚀 Features

### Core Features
- **User Authentication**: Email/password and Google OAuth via Supabase
- **Campaign Management**: Create, view, update, and delete crowdfunding campaigns
- **Payment Processing**: Secure payments through Stripe integration
- **Comments & Engagement**: Community interaction on campaigns
- **Admin Dashboard**: Comprehensive admin controls and analytics

### AI-Powered Features (Gemini API)
- **Success Prediction**: AI analysis of campaign success probability
- **Title Optimization**: Generate compelling campaign titles
- **Description Enhancement**: Improve campaign descriptions
- **Marketing Strategy**: Get AI-generated marketing recommendations
- **AI Chatbot**: Interactive assistant for platform guidance
- **Competitor Analysis**: Market insights and competitive landscape
- **Monte Carlo Simulation**: Financial projections and forecasting

## 📁 Project Structure

```
/fundai/
├── backend/
│   ├── .env                    # Backend environment variables
│   ├── server.py               # FastAPI application (main backend)
│   └── requirements.txt        # Python dependencies
│
├── frontend/
│   ├── .env                    # Frontend environment variables
│   ├── public/                 # Static assets
│   ├── src/
│   │   ├── components/         # React components
│   │   │   ├── Analytics/      # Analytics components
│   │   │   ├── CreateCampaign/ # Campaign creation components
│   │   │   ├── ui/             # UI component library
│   │   │   ├── AIChatWidget.js
│   │   │   ├── AuthModal.js
│   │   │   ├── Navigation.js
│   │   │   └── ProfileModal.js
│   │   ├── pages/              # Page components
│   │   │   ├── AdminDashboard.js
│   │   │   ├── AnalyticsPage.js
│   │   │   ├── CampaignDetailPage.js
│   │   │   ├── CreateCampaignPage.js
│   │   │   ├── DiscoverPage.js
│   │   │   ├── HomePage.js
│   │   │   ├── MyCampaignsPage.js
│   │   │   ├── ResetPasswordPage.js
│   │   │   ├── UserDashboard.js
│   │   │   └── VerifyEmailPage.js
│   │   ├── lib/                # Utility libraries
│   │   ├── hooks/              # Custom React hooks
│   │   ├── utils/              # Helper functions
│   │   ├── App.js              # Main React component
│   │   └── index.js            # Application entry point
│   ├── package.json            # Node dependencies
│   ├── tailwind.config.js      # Tailwind CSS configuration
│   └── craco.config.js         # Create React App configuration
│
└── .gitignore                  # Git ignore rules
```

## 🛠️ Technology Stack

### Backend
- **FastAPI**: Modern Python web framework
- **Supabase**: PostgreSQL database and authentication
- **Gemini AI**: Google's generative AI for campaign optimization
- **Stripe**: Payment processing
- **Bcrypt**: Password hashing

### Frontend
- **React 19**: UI library
- **React Router**: Navigation
- **Supabase Client**: Authentication and real-time features
- **Axios**: HTTP client
- **Tailwind CSS**: Utility-first CSS framework
- **Radix UI**: Accessible component primitives
- **Recharts**: Data visualization
- **Framer Motion**: Animations

## 📋 Prerequisites

- **Node.js** (v16 or higher)
- **Python** (v3.9 or higher)
- **Yarn** package manager
- **Supabase Account** (Database already configured)
- **Gemini API Key** (Already provided)
- **Stripe Account** (Already provided)

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd fundai
```

### 2. Backend Setup

```bash
cd backend

# Install Python dependencies
pip install -r requirements.txt

# Environment variables are already configured in .env file
# Verify the following are set:
# - SUPABASE_URL
# - SUPABASE_KEY
# - GEMINI_API_KEY
# - STRIPE_API_KEY
# - REACT_APP_BACKEND_URL

# Start the backend server
uvicorn server:app --host 0.0.0.0 --port 8001 --reload
```

The backend will be available at `http://localhost:8001`

### 3. Frontend Setup

```bash
cd frontend

# Install Node dependencies
yarn install

# Environment variables are already configured in .env file
# Verify the following are set:
# - REACT_APP_BACKEND_URL
# - REACT_APP_SUPABASE_URL
# - REACT_APP_SUPABASE_ANON_KEY
# - REACT_APP_STRIPE_PUBLISHABLE_KEY

# Start the frontend development server
yarn start
```

The frontend will be available at `http://localhost:3000`

## 🔑 Environment Variables

### Backend (.env)
```
SUPABASE_URL=https://owiswasjugljbntqeuad.supabase.co
SUPABASE_KEY=your_supabase_anon_key
GEMINI_API_KEY=your_gemini_api_key
STRIPE_API_KEY=your_stripe_secret_key
REACT_APP_BACKEND_URL=http://localhost:8001
```

### Frontend (.env)
```
REACT_APP_BACKEND_URL=http://localhost:8001/api
REACT_APP_SUPABASE_URL=https://owiswasjugljbntqeuad.supabase.co
REACT_APP_SUPABASE_ANON_KEY=your_supabase_anon_key
REACT_APP_STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
```

## 🗄️ Database Schema

The database schema is already configured in your Supabase project with the following tables:
- **users**: User accounts and profiles
- **user_sessions**: Session management
- **campaigns**: Crowdfunding campaigns
- **ai_analyses**: AI-generated campaign analyses
- **comments**: Campaign comments
- **pledges**: User contributions to campaigns
- **payment_transactions**: Stripe payment records
- **chat_messages**: AI chatbot conversation history

## 🎯 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/google-login` - Google OAuth initiation
- `POST /api/auth/google/callback` - Google OAuth callback
- `GET /api/auth/me` - Get current user
- `POST /api/auth/logout` - Logout user

### Campaigns
- `GET /api/campaigns` - List all campaigns
- `GET /api/campaigns/{id}` - Get campaign details
- `POST /api/campaigns` - Create new campaign
- `PUT /api/campaigns/{id}` - Update campaign
- `DELETE /api/campaigns/{id}` - Delete campaign
- `GET /api/my-campaigns` - Get user's campaigns

### AI Features
- `POST /api/ai/chat` - AI chatbot
- `POST /api/ai/optimize-title` - Optimize campaign title
- `POST /api/ai/enhance-description` - Enhance campaign description
- `POST /api/ai/success-prediction` - Predict campaign success
- `POST /api/ai/marketing-strategy` - Generate marketing strategy
- `GET /api/campaigns/{id}/analysis` - Get AI analysis

### Payments
- `POST /api/payments/create-checkout` - Create Stripe checkout session
- `GET /api/payments/status/{session_id}` - Check payment status

### Analytics
- `GET /api/analytics/overview` - User analytics overview
- `GET /api/analytics/monte-carlo/{campaign_id}` - Monte Carlo simulation
- `GET /api/analytics/competitor-analysis/{campaign_id}` - Competitor analysis
- `GET /api/analytics/strategic-recommendations/{campaign_id}` - Strategic recommendations

### Admin
- `GET /api/admin/campaigns` - Get all campaigns (admin only)
- `GET /api/admin/stats` - Platform statistics (admin only)
- `GET /api/admin/users` - Get all users (admin only)

## 🚀 Deployment

### Backend Deployment
1. Set up a Python hosting service (e.g., Heroku, Railway, DigitalOcean)
2. Configure environment variables
3. Deploy with: `uvicorn server:app --host 0.0.0.0 --port $PORT`

### Frontend Deployment
1. Build the production bundle: `yarn build`
2. Deploy the `build/` folder to a static hosting service (e.g., Vercel, Netlify, AWS S3)
3. Update `REACT_APP_BACKEND_URL` to your production backend URL

## 🔒 Security Notes

- All API keys and secrets are stored in `.env` files (not committed to git)
- Passwords are hashed using bcrypt
- Supabase handles authentication securely
- Stripe processes payments securely (test mode credentials provided)

## 📝 Development Notes

- The backend uses FastAPI with async/await for better performance
- Frontend uses React 19 with functional components and hooks
- Supabase is used for both database (PostgreSQL) and authentication
- All database operations use Supabase client (no direct SQL queries in code)
- CORS is configured to allow frontend-backend communication

## 🤝 Contributing

This is a production-ready crowdfunding platform. All development and testing utilities have been removed for a clean deployment-ready structure.

## 📄 License

[Add your license information here]

## 📧 Support

For support and questions, please contact [your contact information].

---

**Built with ❤️ using FastAPI, React, Supabase, Gemini AI, and Stripe**
