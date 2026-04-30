# Financial Aadhaar - Complete Financial Identity Platform

A comprehensive AI-powered financial identity and credit assessment platform with explainable machine learning, real-time risk analysis, and personalized financial guidance.

## 🚀 Features

- **AI-Powered Credit Scoring**: Advanced machine learning models for credit risk assessment
- **Explainable AI (XAI)**: SHAP-based feature importance and counterfactual explanations
- **Real-time Risk Analysis**: Blockchain-auditable risk signal detection
- **Financial Dashboard**: Comprehensive KYC profiles and financial metrics
- **Score Booster**: Personalized recommendations to improve credit scores
- **Loan Simulator**: Interactive loan eligibility checker and EMI calculator
- **Chat Advisor**: AI-powered financial guidance and decision support
- **Responsive UI**: Modern React + Vite frontend with Tailwind CSS

## 📋 Prerequisites

- Python 3.8+
- Node.js 16+
- npm/yarn package manager
- Git

## 📦 Installation

### Backend Setup

```bash
# Navigate to backend directory
cd BACKEND/financial_aadhaar

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install
```

## 🏃 Running the Application

### Start Backend Server

```bash
cd BACKEND/financial_aadhaar
python main.py
# Server runs on http://localhost:8000
```

### Start Frontend Development Server

```bash
cd frontend
npm run dev
# Frontend runs on http://localhost:3000
```

### Access the Application

- **Web Interface**: http://localhost:3000
- **API Documentation**: http://localhost:8000/docs
- **Default Credentials**: Auto-login with demo user (FA-ID: FA-2026-3164-AP)

## 📁 Project Structure

```
Financial Aadhaar/
├── BACKEND/
│   └── financial_aadhaar/
│       ├── main.py                 # FastAPI application entry point
│       ├── requirements.txt         # Python dependencies
│       ├── models/
│       │   ├── explainable_engine.py    # XAI & ML engine
│       │   ├── blockchain_audit.py      # Audit trail system
│       │   ├── train_model.py           # Model training
│       │   └── financial_aadhaar_node.py
│       ├── data/
│       │   ├── generate_data.py         # Data generation utilities
│       │   └── nodes_db.json           # Financial profile database
│       └── static/                 # Static assets
├── frontend/
│   ├── src/
│   │   ├── App.jsx                 # Main application component
│   │   ├── main.jsx                # Entry point
│   │   ├── api/
│   │   │   └── client.js           # API client
│   │   ├── components/             # Reusable UI components
│   │   │   ├── ScoreRing.jsx
│   │   │   ├── RiskGauge.jsx
│   │   │   ├── ShapWaterfall.jsx
│   │   │   └── ...
│   │   └── pages/                  # Page components
│   │       ├── DashboardPage.jsx
│   │       ├── ScoreBoosterPage.jsx
│   │       ├── LoanSimulatorPage.jsx
│   │       └── ChatDecisionPage.jsx
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
└── README.md
```

## 🔧 Technology Stack

### Backend
- **Framework**: FastAPI / Python
- **ML Libraries**: Scikit-learn, XGBoost, SHAP
- **Database**: JSON-based nodes database
- **Blockchain**: Audit trail system
- **API**: RESTful API with Swagger/OpenAPI

### Frontend
- **Framework**: React 18
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Charts**: Recharts
- **State Management**: React Context API
- **Routing**: React Router v6
- **HTTP Client**: Axios

## 📊 Key API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/dashboard/{fa_id}` | GET | Get financial profile & dashboard data |
| `/predict/{fa_id}` | POST | Get credit prediction & risk assessment |
| `/evaluate/{fa_id}` | POST | Get explainable evaluation with SHAP |
| `/improve/{fa_id}` | POST | Get improvement recommendations |
| `/loan-check` | POST | Check loan eligibility |
| `/health` | GET | Health check endpoint |

## 🎯 Main Pages

1. **Dashboard**: View complete financial profile, KYC status, risk signals
2. **Score Booster**: Get personalized recommendations to improve credit score
3. **Loan Simulator**: Simulate loan scenarios and check eligibility
4. **Chat Advisor**: AI-powered financial guidance and Q&A

## 🔐 Security Features

- Auto-login for demo users
- KYC verification workflow
- Blockchain audit trail
- Risk signal monitoring
- Data encryption ready

## 📈 Machine Learning Models

- **Credit Risk Prediction**: XGBoost-based scoring
- **Feature Importance**: SHAP explainability
- **Counterfactual Analysis**: "What-if" scenarios
- **Default Probability**: Risk forecasting

## 🚀 Deployment

### Docker (Optional)

```bash
# Build and run with Docker
docker-compose up --build
```

### Production Build

```bash
# Frontend build
cd frontend
npm run build
# Output: dist-new/

# Backend: Use gunicorn or uvicorn with production settings
```

## 📝 Documentation

- **API Docs**: Run backend and visit `http://localhost:8000/docs`
- **Quick Start**: See [QUICK_START.md](BACKEND/financial_aadhaar/QUICK_START.md)
- **Build Summary**: See [BUILD_SUMMARY.md](BACKEND/financial_aadhaar/BUILD_SUMMARY.md)

## 🐛 Troubleshooting

### Scroll Not Working
- Ensure `overflow-y: auto` is set on main container (Fixed in latest version)

### API Connection Issues
- Check backend is running on port 8000
- Verify CORS is enabled
- Clear browser cache and refresh

### Frontend Not Loading
- Clear node_modules and reinstall: `npm install`
- Check Vite config in `vite.config.js`

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is proprietary and confidential.

## 👨‍💻 Author

**RP Muhunthan**
- GitHub: [@RP-muhunthan](https://github.com/RP-muhunthan)
- Repository: [codeum-blood-2](https://github.com/RP-muhunthan/codeum-blood-2)

## 📞 Support

For issues and questions:
1. Check existing issues on GitHub
2. Create a new issue with detailed information
3. Contact the development team

## 🎓 Learning Resources

- FastAPI Documentation: https://fastapi.tiangolo.com/
- React Documentation: https://react.dev/
- SHAP Documentation: https://shap.readthedocs.io/
- Tailwind CSS: https://tailwindcss.com/

---

**Last Updated**: April 30, 2026

### Status
- ✅ Backend: Operational
- ✅ Frontend: Running
- ✅ API: Healthy
- ✅ GitHub: Synced
