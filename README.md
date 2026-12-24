# Emprtz

A full-stack jewellery shop. Customers browse, use coupons and pay online or on delivery, and an admin runs the shop from a separate panel.

**Live shop:** https://emprtz.in

> Demo project. Razorpay runs in test mode, so no real payments are taken.

## Features

**Customers**
- Sign up, log in and manage a profile and saved addresses
- Browse the collection and product pages
- Cart with quantity updates and coupon codes
- Checkout with Razorpay or cash on delivery
- Order history, cancellation and return requests

**Admin**
- Manage products with image uploads, categories, coupons and users
- View orders and update their status
- Analytics page with sales figures

## How payment works

1. The server calculates the amount and creates a Razorpay order.
2. After payment, the server checks Razorpay's signature before saving the order.
3. Stock goes down only if enough is left. If the order can't be saved, the server starts a refund.

## Tech stack

| Part | Tools |
|---|---|
| Frontend | EJS, CSS, Bootstrap, JavaScript |
| Backend | Node.js, Express |
| Database | MongoDB with Mongoose |
| Auth | express-session stored in MongoDB, bcrypt |
| Payments | Razorpay |
| Uploads | Multer |
| Hosting | AWS EC2, Nginx, PM2 |

## Project structure

```text
routes/        URLs
controllers/   Request and response handling
services/      Business logic
models/        Mongoose schemas
middleware/    Login checks and uploads
views/         EJS pages
public/        CSS, browser JavaScript and images
```

## Run locally

You need Node.js and a MongoDB database.

```bash
git clone https://github.com/Salima305/emprtz-ecommerce.git
cd emprtz-ecommerce
npm install
```

Create a `.env` file with the variables below, then run:

```bash
npm start
```

Open http://localhost:3000.

To create the first admin account, set `ADMIN_EMAIL` and `ADMIN_PASSWORD` in `.env` and run this once:

```bash
node seedAdmin.js
```

The admin panel is at http://localhost:3000/admin/login.

## Environment variables

| Name | What it is |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `SESSION_SECRET` | Long random text used to sign session cookies |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | Razorpay test keys |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Used only by `seedAdmin.js` |
