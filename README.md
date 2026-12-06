# 📦 Parcel Delivery System: Backend API

> The backend for a parcel delivery management system, built with **Node.js, Express and MongoDB**. It has JWT user authentication and data models for users and parcels. The project is in an early stage.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Status](https://img.shields.io/badge/status-work%20in%20progress-orange?style=for-the-badge)

---

## 📌 Overview

The goal is a system where users register, book parcels between two locations, and track their delivery status, with an admin role to manage everything. This repository has the **backend foundation**:

- ✅ User **registration** and **login**, with JWT access tokens (10-day expiry) that carry the user's `id` and `role`
- ✅ Passwords encrypted with **AES** (`crypto-js`) using a server-side passphrase
- ✅ Mongoose **data models** for `User` and `Parcel`
- 🚧 Parcel CRUD routes, status tracking and an admin panel are planned (see [Roadmap](#-roadmap))

## 🗃️ Data model

**User**

| Field | Type | Notes |
|---|---|---|
| `fullname`, `email` | String | |
| `age` | Number | |
| `country`, `address` | String | |
| `password` | String | AES-encrypted |
| `role` | String | `"user"` by default (admin-ready) |
| `status` | Number | default `0` |

**Parcel**

| Field | Type | Notes |
|---|---|---|
| `from`, `to` | String | Origin and destination |
| `sendername`, `senderemail` | String | |
| `recipientname`, `recipientemail` | String | |
| `weight`, `cost` | Number | |
| `date`, `note`, `feedback` | String | |
| `status` | Number | Delivery status code, default `0` |

## 🔌 API

| Method | Endpoint | Body | Response |
|---|---|---|---|
| `POST` | `/auth/register` | `fullname, email, age, country, address, password` | `201` with the created user |
| `POST` | `/auth/login` | `email, password` | `200` with the user (no password) and `accessToken` |

Example:

```bash
curl -X POST http://localhost:5000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"jane@example.com","password":"secret"}'
```

## 📁 Project structure

```
ParcelDeliverySystem/
└── Backend/
    ├── index.js          # Express app entry point
    ├── config/db.js      # MongoDB connection
    ├── routes/auth.js    # Register & login
    └── models/
        ├── User.js
        └── Parcel.js
```

## 🚀 Getting started

```bash
git clone https://github.com/aloksingh017/ParcelDeliverySystem.git
cd ParcelDeliverySystem/Backend
npm install
```

Create `Backend/.env`:

```env
PORT=5000
DB=mongodb://localhost:27017/parcel
PASS=your_aes_passphrase
JWT_SEC=your_jwt_secret
```

Run with nodemon:

```bash
npm start
```

> **Note:** `index.js` registers `app.use(cors)` instead of `app.use(cors())`. Change it to `cors()` so requests don't hang.

## 🗺️ Roadmap

- [ ] Parcel CRUD endpoints (create, list, update status, delete)
- [ ] JWT verification middleware, with admin-only routes based on `role`
- [ ] Parcel status lifecycle (pending → in transit → delivered)
- [ ] Email notifications to sender and recipient on status changes
- [ ] Switch password storage from reversible AES to a one-way hash (bcrypt)
- [ ] Frontend dashboard for users and admins

## 👤 Author

**Alok Kumar Singh**
[GitHub](https://github.com/aloksingh017) · [LinkedIn](https://www.linkedin.com/in/aloksingh017/)
