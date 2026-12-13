# Natours — Tour Booking Platform

A full-stack tour booking application built with Node.js, Express and MongoDB, with server-rendered views in Pug and a vanilla JavaScript client layer.

## Features

- Browse tours with filtering, sorting, field limiting and pagination
- Tour pages with an interactive Mapbox map of each stop
- Signup, login and logout with JWT stored in httpOnly cookies
- Role-based access (user, guide, lead-guide, admin)
- Forgot and reset password with hashed, expiring tokens
- Booking flow through Stripe Checkout
- Reviews, restricted to users who booked the tour
- Favourites: like and unlike tours, with a favourites page
- Account settings with photo upload and automatic image resizing (multer + sharp)
- Admin dashboard to delete tours, users, bookings and reviews
- Geospatial search: tours within a radius, and distances from a point

## Tech stack

- Node.js and Express (MVC structure)
- MongoDB with Mongoose
- Pug templates for server-side rendering
- Vanilla JavaScript ES modules, bundled with Parcel
- axios for API calls, Mapbox GL JS for maps, Stripe Checkout for payments
- JWT and bcryptjs for auth; helmet with a CSP, express-rate-limit, express-mongo-sanitize, xss-clean, hpp, compression for security and performance

## Getting started

1. Clone the repository and install dependencies:

   ```
   git clone https://github.com/AhmeWagih/natours.git
   cd natours
   npm install
   ```

2. Create a `config.env` file in the project root with your own values:

   ```
   NODE_ENV=development
   PORT=3000
   DATABASE=<your MongoDB connection string>
   DATABASE_PASSWORD=<your database password>
   JWT_SECRET=<a long random string>
   JWT_EXPIRES_IN=90d
   JWT_COOKIE_EXPIRES_IN=90
   EMAIL_USERNAME=<SMTP username>
   EMAIL_PASSWORD=<SMTP password>
   EMAIL_HOST=<SMTP host>
   EMAIL_PORT=2525
   STRIPE_SECRET_KEY=<your Stripe secret key>
   STRIPE_WEBHOOK_SECRET=<your Stripe webhook secret>
   ```

3. Import the sample data with the import script defined in `package.json`, then start the app with the dev script.

## Notes

- Payments run in Stripe test mode.
- The Mapbox map needs a public token in the tour templates.
