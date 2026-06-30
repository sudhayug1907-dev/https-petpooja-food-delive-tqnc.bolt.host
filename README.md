# Rasoi Mitra - Food Delivery Platform

**Tagline:** "Your Kitchen Companion"

A complete, production-ready food delivery application inspired by Zomato and Swiggy, built with React + Vite frontend and Node.js + Express backend.

## 🎨 Brand Identity
- **App Name:** Rasoi Mitra (रसोई मित्र)
- **Tagline:** Your Kitchen Companion
- **Primary Color:** #FF6B00 (Orange)
- **Secondary Color:** #FFFFFF (White)
- **Accent Color:** #00B050 (Green)

## 🏗️ Architecture Overview

### Tech Stack
- **Frontend:** React 18 + Vite + Tailwind CSS
- **Backend:** Node.js + Express
- **Authentication:** Firebase Auth
- **Database:** Firestore
- **Maps:** Google Maps API
- **Payments:** Razorpay
- **Styling:** Tailwind CSS + Shadcn UI
- **State Management:** Zustand
- **Real-time:** Firebase Realtime Database

## 📂 Project Structure

Rasoi-Mitra/
├── client/                    # React + Vite Frontend
├── server/                    # Node.js + Express Backend
├── delivery-app/              # Delivery Partner App
├── admin-panel/               # Admin Dashboard
├── restaurant-panel/          # Restaurant Dashboard
├── docs/                      # Documentation
├── docker-compose.yml         # Docker setup
└── .env.example               # Environment template

## ✨ Key Features

### 👥 Customer App
- Splash Screen
- Phone/Email & OTP Authentication
- Google Sign-In
- Beautiful Home Screen with Hero Banner
- Smart Search & Filters
- Restaurant Categories
- Detailed Restaurant Pages
- Food Menu & Filters
- Shopping Cart Management
- Wishlist/Favorites
- Checkout with Address Management
- Razorpay & Cash on Delivery
- Live Order Tracking with Maps
- Order History
- Ratings & Reviews
- Coupons & Discounts
- Push Notifications
- User Profile Management
- Dark Mode Support
- PWA Support

### 🏪 Restaurant Dashboard
- Restaurant Authentication
- Add/Edit/Delete Food Items
- Menu Category Management
- Real-time Order Notifications
- Accept/Reject Orders
- Sales Analytics Dashboard
- Revenue Reports

### 🚗 Delivery Partner App
- Partner Authentication
- Accept/Reject Orders
- Real-time GPS Tracking
- Google Maps Navigation
- Earnings Dashboard
- Online/Offline Status Toggle
- Trip History

### 🛠️ Admin Dashboard
- User Management
- Restaurant Management
- Delivery Partner Management
- Coupon Management
- Reports & Analytics
- Banner/Promotional Management
- System Statistics

## 🚀 Quick Start

### Prerequisites
- Node.js 16+
- npm or yarn
- Firebase project account
- Google Maps API key
- Razorpay account

### Clone & Setup

```bash
git clone <repo-url>
cd rasoi-mitra

# Backend
cd server
npm install
cp .env.example .env
npm run dev

# Frontend (in new terminal)
cd client
npm install
cp .env.example .env
npm run dev
```

## 📋 Environment Variables

See `.env.example` for complete list.

### Frontend (.env)
```
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_PROJECT_ID=
VITE_GOOGLE_MAPS_API_KEY=
VITE_RAZORPAY_KEY_ID=
VITE_API_BASE_URL=http://localhost:5000
```

### Backend (.env)
```
PORT=5000
NODE_ENV=development
FIREBASE_PROJECT_ID=
JWT_SECRET=
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
```

## 🐳 Docker Support

```bash
docker-compose up --build
```

## 📚 Documentation

- [API Documentation](./docs/API.md)
- [Database Schema](./docs/DATABASE.md)
- [Architecture](./docs/ARCHITECTURE.md)
- [Deployment Guide](./docs/DEPLOYMENT.md)

## 🔒 Security Features

- Firebase Authentication
- JWT Token-based API
- Input Validation & Sanitization
- CORS Configuration
- Rate Limiting
- Environment Variable Protection

## 🎨 UI/UX Features

- Beautiful Animations
- Loading Skeletons
- Responsive Mobile-First Design
- Dark Mode Support
- Progressive Web App (PWA)
- Smooth Transitions
- Bottom Navigation
- Modal Dialogs

## 📦 Scripts

### Frontend
```bash
npm run dev          # Development server
npm run build        # Production build
npm run preview      # Preview production build
```

### Backend
```bash
npm run dev          # Development with nodemon
npm start            # Production
npm run test         # Run tests
```

## 📄 License

MIT License - See LICENSE file for details

## 🙏 Support

For issues and questions, please create an issue in the GitHub repository.

---

**Made with ❤️ by Rasoi Mitra Team**