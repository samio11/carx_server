# 🚗 CarX Server

A comprehensive car rental platform backend built with Node.js, Express, TypeScript, and MongoDB. This server enables users to rent cars, drivers to bid on rental requests, and admins to manage the entire platform.

[![Live Server](https://img.shields.io/badge/Live-Server-green)](https://carx-server-eta.vercel.app/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)](https://expressjs.com/)

## 🔗 Links

- **Live API**: [https://carx-server-eta.vercel.app/](https://carx-server-eta.vercel.app/)
- **GitHub Repository**: [https://github.com/samio11/carx_server](https://github.com/samio11/carx_server)

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Data Models](#-data-models)
- [Installation](#-installation)
- [Environment Variables](#-environment-variables)
- [API Endpoints](#-api-endpoints)
- [Project Structure](#-project-structure)
- [Usage](#-usage)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features

### 👥 User Management
- **Multi-role system**: Admin, User, and Driver roles
- Secure authentication with JWT
- User profile with ratings
- Email-based login system

### 🚘 Car Management
- Comprehensive car listings with detailed specifications
- Multiple fuel types support (Octane, Hybrid, Electric, Diesel, Petrol)
- Car condition tracking (New/Used)
- Rating system for cars
- Image uploads for car profiles

### 🛣️ Rental System
- Create rental requests with starting point and destination
- Real-time rental status tracking (pending, ongoing, completed)
- Link users, drivers, and cars in rental transactions
- Trip history for users and drivers

### 💰 Bidding System
- Drivers can bid on available rental requests
- Bid status management (accepted, pending, rejected)
- Driver location tracking for better service
- Competitive pricing through bidding

### 🔐 Security
- Password hashing and encryption
- Role-based access control (RBAC)
- JWT-based authentication
- Secure API endpoints

## 🛠️ Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Language**: TypeScript
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens)
- **Deployment**: Vercel
- **Validation**: Express Validator / Zod (assumed)

## 📊 Data Models

### User Model
```typescript
interface IUser {
  name: string;
  img: string;
  rating: number;
  email: string;
  password: string;
  role: 'admin' | 'user' | 'driver';
  rents: Types.ObjectId;
}
```

### Car Model
```typescript
interface ICar {
  name: string;
  brand: string;
  model: string;
  image: string;
  rating: number;
  fuelType: 'Octane' | 'Hybrid' | 'Electric' | 'Diesel' | 'Petrol';
  passengerCapacity: number;
  color: string;
  condition: 'New' | 'Used';
}
```

### Rent Model
```typescript
interface IRent {
  user: Types.ObjectId;
  driver: Types.ObjectId;
  car: Types.ObjectId;
  rentStatus: 'pending' | 'ongoing' | 'completed';
  startingPoint: string;
  destination: string;
}
```

### Bid Model
```typescript
interface IBid {
  rentId: Types.ObjectId;
  driverId: Types.ObjectId;
  bidAmount: number;
  bidStatus: 'accepted' | 'pending' | 'rejected';
  driverLocation: string;
}
```

### Login User Type
```typescript
type TLoginUser = {
  name: string;
  img: string;
  email: string;
  password?: string;
}
```

## 🚀 Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud instance)
- npm or yarn package manager

### Setup Steps

1. **Clone the repository**
```bash
git clone https://github.com/samio11/carx_server.git
cd carx_server
```

2. **Install dependencies**
```bash
npm install
```

3. **Configure environment variables**
Create a `.env` file in the root directory:
```env
PORT=5000
DATABASE_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
```

4. **Run the development server**
```bash
npm run dev
```

5. **Build for production**
```bash
npm run build
npm start
```

## 🔑 Environment Variables

Create a `.env` file with the following variables:

| Variable | Description | Example |
|----------|-------------|---------|
| `PORT` | Server port number | `5000` |
| `DATABASE_URL` | MongoDB connection string | `mongodb://localhost:27017/carx` |
| `JWT_SECRET` | Secret key for JWT tokens | `your_secret_key_here` |
| `JWT_EXPIRES_IN` | JWT token expiration time | `7d` |
| `BCRYPT_SALT_ROUNDS` | Salt rounds for password hashing | `10` |
| `NODE_ENV` | Environment mode | `development` or `production` |

## 🌐 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `POST /api/auth/refresh` - Refresh access token

### Users
- `GET /api/users` - Get all users (Admin only)
- `GET /api/users/:id` - Get user by ID
- `PUT /api/users/:id` - Update user profile
- `DELETE /api/users/:id` - Delete user (Admin only)

### Cars
- `GET /api/cars` - Get all cars
- `GET /api/cars/:id` - Get car by ID
- `POST /api/cars` - Add new car (Admin only)
- `PUT /api/cars/:id` - Update car details (Admin only)
- `DELETE /api/cars/:id` - Delete car (Admin only)

### Rentals
- `GET /api/rents` - Get all rentals
- `GET /api/rents/:id` - Get rental by ID
- `POST /api/rents` - Create new rental request
- `PUT /api/rents/:id` - Update rental status
- `DELETE /api/rents/:id` - Cancel rental

### Bids
- `GET /api/bids` - Get all bids
- `GET /api/bids/rent/:rentId` - Get bids for a specific rental
- `POST /api/bids` - Create new bid (Driver only)
- `PUT /api/bids/:id` - Update bid status
- `DELETE /api/bids/:id` - Delete bid

## 📁 Project Structure

```
carx_server/
├── src/
│   ├── modules/
│   │   ├── user/
│   │   │   ├── user.interface.ts
│   │   │   ├── user.model.ts
│   │   │   ├── user.controller.ts
│   │   │   ├── user.service.ts
│   │   │   ├── user.route.ts
│   │   │   └── user.validation.ts
│   │   ├── car/
│   │   │   ├── car.interface.ts
│   │   │   ├── car.model.ts
│   │   │   ├── car.controller.ts
│   │   │   ├── car.service.ts
│   │   │   ├── car.route.ts
│   │   │   └── car.validation.ts
│   │   ├── rent/
│   │   │   ├── rent.interface.ts
│   │   │   ├── rent.model.ts
│   │   │   ├── rent.controller.ts
│   │   │   ├── rent.service.ts
│   │   │   ├── rent.route.ts
│   │   │   └── rent.validation.ts
│   │   ├── bid/
│   │   │   ├── bid.interface.ts
│   │   │   ├── bid.model.ts
│   │   │   ├── bid.controller.ts
│   │   │   ├── bid.service.ts
│   │   │   ├── bid.route.ts
│   │   │   └── bid.validation.ts
│   │   └── auth/
│   │       ├── auth.interface.ts
│   │       ├── auth.controller.ts
│   │       ├── auth.service.ts
│   │       └── auth.route.ts
│   ├── middlewares/
│   │   ├── auth.middleware.ts
│   │   ├── error.middleware.ts
│   │   └── validate.middleware.ts
│   ├── utils/
│   │   ├── catchAsync.ts
│   │   ├── sendResponse.ts
│   │   └── AppError.ts
│   ├── config/
│   │   └── index.ts
│   ├── app.ts
│   └── server.ts
├── .env
├── .gitignore
├── package.json
├── tsconfig.json
└── README.md
```

## 💡 Usage

### User Workflow
1. Register as a user through `/api/auth/register`
2. Login to receive JWT token
3. Browse available cars via `/api/cars`
4. Create a rental request with starting point and destination
5. Wait for driver bids
6. Accept a bid and start the journey
7. Complete the rental and rate the driver

### Driver Workflow
1. Register as a driver
2. View available rental requests
3. Place bids on requests with your price and location
4. Wait for bid acceptance
5. Complete the trip
6. Receive payment and rating

### Admin Workflow
1. Manage all users, drivers, and cars
2. Add/update/delete car listings
3. Monitor all rentals and bids
4. Handle disputes and issues

## 🔒 Security Best Practices

- Passwords are hashed using bcrypt
- JWT tokens for secure authentication
- Role-based access control (RBAC)
- Input validation on all endpoints
- MongoDB injection prevention
- CORS configuration
- Rate limiting (recommended to implement)

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Samio**
- GitHub: [@samio11](https://github.com/samio11)

## 🙏 Acknowledgments

- Express.js team for the amazing framework
- MongoDB team for the robust database
- Vercel for seamless deployment
- All contributors and users of this project

---

⭐ **If you find this project useful, please consider giving it a star!**
