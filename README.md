# UrbanLift 🚗

A full-stack ride-sharing application similar to Uber, built with React, Node.js, Express, MongoDB, and Socket.io for real-time tracking.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Environment Variables](#environment-variables)
- [Features Overview](#features-overview)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### For Users (Riders)
- 🔐 User authentication (Sign up / Login)
- 📍 Location search with autocomplete suggestions
- 🗺️ Interactive map with Google Maps integration
- 🚗 Multiple vehicle type selection (Car, Motorcycle, Auto)
- 💰 Real-time fare estimation
- 📱 Real-time ride tracking
- 🔔 Live notifications for ride status updates
- 🎫 OTP-based ride verification

### For Captains (Drivers)
- 🔐 Captain authentication (Sign up / Login)
- 📍 Real-time location tracking
- 🔔 Receive ride requests from nearby users
- ✅ Accept/Confirm rides
- 🚦 Start and end ride functionality
- 📊 View ride details and user information

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI library
- **Vite** - Build tool and dev server
- **React Router DOM** - Routing
- **Tailwind CSS** - Styling
- **GSAP** - Animations
- **Socket.io Client** - Real-time communication
- **Axios** - HTTP client
- **Google Maps API** - Maps and location services
- **Remixicon** - Icons

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **Socket.io** - Real-time communication
- **JWT** - Authentication
- **Bcrypt** - Password hashing
- **Express Validator** - Input validation
- **Google Maps API** - Geocoding and distance calculation

## 📁 Project Structure

```
UrbanLift/
├── Backend/
│   ├── controllers/      # Route controllers
│   ├── db/               # Database connection
│   ├── middlewares/      # Authentication middleware
│   ├── models/           # Mongoose models
│   ├── routes/           # API routes
│   ├── services/         # Business logic
│   ├── app.js            # Express app configuration
│   ├── server.js         # Server entry point
│   └── socket.js         # Socket.io configuration
│
├── frontend/
│   ├── public/           # Static assets
│   ├── src/
│   │   ├── components/   # React components
│   │   ├── context/      # React context providers
│   │   ├── pages/        # Page components
│   │   ├── App.jsx       # Main app component
│   │   └── main.jsx      # Entry point
│   ├── index.html
│   └── package.json
│
└── README.md
```

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v14 or higher)
- **npm** or **yarn**
- **MongoDB** (local or cloud instance like MongoDB Atlas)
- **Google Maps API Key** (for maps and geocoding services)

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd UrbanLift
   ```

2. **Install Backend Dependencies**
   ```bash
   cd Backend
   npm install
   ```

3. **Install Frontend Dependencies**
   ```bash
   cd ../frontend
   npm install
   ```

## ⚙️ Configuration

### Backend Configuration

1. **Create a `.env` file in the `Backend` directory:**
   ```env
   PORT=3000
   DB_CONNECT=mongodb://localhost:27017/urbanlift
   JWT_SECRET=your-super-secret-jwt-key-here
   GOOGLE_MAPS_API=your-google-maps-api-key
   ```

2. **Update MongoDB Connection:**
   - For local MongoDB: `mongodb://localhost:27017/urbanlift`
   - For MongoDB Atlas: `mongodb+srv://username:password@cluster.mongodb.net/urbanlift`

### Frontend Configuration

1. **Create a `.env` file in the `frontend` directory:**
   ```env
   VITE_BASE_URL=http://localhost:3000
   ```

   **Note:** For production, update this to your backend server URL.

## 🏃 Running the Application

### Development Mode

1. **Start the Backend Server:**
   ```bash
   cd Backend
   npm start
   ```
   The server will run on `http://localhost:3000` (or the port specified in your `.env` file)

2. **Start the Frontend Development Server:**
   ```bash
   cd frontend
   npm run dev
   ```
   The frontend will run on `http://localhost:5173` (default Vite port)

### Production Build

1. **Build the Frontend:**
   ```bash
   cd frontend
   npm run build
   ```

2. **The built files will be in the `frontend/dist` directory**

## 📚 API Documentation

### Authentication Endpoints

#### User Registration
- **POST** `/users/register`
- **Body:** `{ fullname: { firstname, lastname }, email, password }`

#### User Login
- **POST** `/users/login`
- **Body:** `{ email, password }`

#### User Profile
- **GET** `/users/profile`
- **Headers:** `Authorization: Bearer <token>`

#### User Logout
- **GET** `/users/logout`
- **Headers:** `Authorization: Bearer <token>`

### Captain Endpoints

#### Captain Registration
- **POST** `/captains/register`
- **Body:** `{ fullname: { firstname, lastname }, email, password, vehicle: { color, plate, capacity, vehicleType } }`

#### Captain Login
- **POST** `/captains/login`
- **Body:** `{ email, password }`

#### Captain Profile
- **GET** `/captains/profile`
- **Headers:** `Authorization: Bearer <token>`

### Maps Endpoints

#### Get Coordinates
- **GET** `/maps/get-coordinates?address=<address>`

#### Get Distance & Time
- **GET** `/maps/get-distance-time?origin=<origin>&destination=<destination>`

#### Get Suggestions (Autocomplete)
- **GET** `/maps/get-suggestions?input=<query>`

### Ride Endpoints

#### Get Fare Estimate
- **GET** `/rides/get-fare?pickup=<pickup>&destination=<destination>`
- **Headers:** `Authorization: Bearer <token>`

#### Create Ride
- **POST** `/rides/create`
- **Body:** `{ pickup, destination, vehicleType }`
- **Headers:** `Authorization: Bearer <token>`

#### Confirm Ride (Captain)
- **POST** `/rides/confirm`
- **Body:** `{ rideId }`
- **Headers:** `Authorization: Bearer <token>`

#### Start Ride
- **GET** `/rides/start-ride?rideId=<rideId>&otp=<otp>`
- **Headers:** `Authorization: Bearer <token>`

#### End Ride
- **POST** `/rides/end-ride`
- **Body:** `{ rideId }`
- **Headers:** `Authorization: Bearer <token>`

For detailed API documentation, see `Backend/README.md`

## 🔐 Environment Variables

### Backend (.env)
```env
PORT=3000                          # Server port
DB_CONNECT=mongodb://...           # MongoDB connection string
JWT_SECRET=your-secret-key         # JWT secret for token signing
GOOGLE_MAPS_API=your-api-key      # Google Maps API key
```

### Frontend (.env)
```env
VITE_BASE_URL=http://localhost:3000  # Backend API URL
```

## 🎯 Features Overview

### Real-time Communication
- Socket.io integration for live updates
- Real-time location tracking for captains
- Instant ride status notifications

### Security
- JWT-based authentication
- Password hashing with bcrypt
- Token blacklisting for secure logout
- Protected routes with middleware

### Maps Integration
- Google Maps API for geocoding
- Distance and time calculation
- Autocomplete address suggestions
- Location-based captain matching

### Ride Management
- OTP-based ride verification
- Multiple vehicle types
- Dynamic fare calculation
- Ride status tracking (pending → confirmed → started → completed)

## 🐛 Troubleshooting

### Common Issues

1. **MongoDB Connection Error**
   - Ensure MongoDB is running
   - Check your connection string in `.env`

2. **Google Maps API Errors**
   - Verify your API key is correct
   - Ensure the API key has the required permissions:
     - Geocoding API
     - Distance Matrix API
     - Places API (for autocomplete)

3. **CORS Errors**
   - Check that your frontend URL matches the CORS configuration
   - Update CORS settings in `Backend/app.js` if needed

4. **Socket.io Connection Issues**
   - Ensure backend server is running
   - Check `VITE_BASE_URL` in frontend `.env`

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License.

## 👨‍💻 Author

UrbanLift Development Team

---

**Note:** Make sure to keep your `.env` files secure and never commit them to version control. The `.gitignore` file is already configured to exclude these files.

