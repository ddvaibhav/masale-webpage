<div align="center">
  <img src="img/masala_logo.png" alt="Homemade Masale" width="140" />
  <h1>Homemade Masale</h1>
  <p>A web storefront for discovering and ordering homemade spice blends.</p>
  <p>
    <img src="https://img.shields.io/badge/Node.js-18%2B-3C873A?logo=node.js&logoColor=white" alt="Node.js 18+" />
    <img src="https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white" alt="Express 4" />
    <img src="https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white" alt="MySQL" />
  </p>
</div>

## About

Homemade Masale is a dynamic e-commerce application built with Node.js, Express, EJS, and MySQL. It includes a customer storefront and an admin area for managing the shop's products and content.

## Features

- Browse products, categories, recipes, and gallery content
- Customer registration, sign-in, profile, cart, and order pages
- Product variants, checkout, and Razorpay test-payment integration
- Admin pages for managing products, categories, orders, recipes, banners, and site content
- Responsive storefront pages and image uploads

## Tech stack

| Area | Tools |
| --- | --- |
| Server | Node.js, Express |
| Views | EJS, HTML, CSS, JavaScript, Bootstrap |
| Database | MySQL with `mysql2` |
| Integrations | Razorpay, Nodemailer |

## Run locally

### Requirements

- Node.js 18 or newer and npm 9 or newer
- MySQL with the application's database and tables configured

### Setup

```bash
git clone https://github.com/ddvaibhav/masale-webpage.git
cd masale-webpage
npm install
cp .env.example .env
```

Edit `.env` and set your local server, database, and session configuration. The application connects to MySQL at startup and exits if the connection fails. The repository does not currently include a database schema or seed script, so create/configure the expected database tables before launching the app.

Start the application:

```bash
npm run dev
```

Open [http://localhost:1000](http://localhost:1000). Use `npm start` to run with `NODE_ENV=production`.

## Project layout

```text
.
├── index.js          # Express app, middleware, and route mounting
├── conn.js           # MySQL connection pool
├── routes/           # Customer, account, and admin routes
├── views/            # EJS page templates
├── public/           # Browser assets and uploaded images
├── img/              # Storefront imagery
└── .env.example      # Local configuration template
```

## Configuration

The `.env.example` file lists these settings. The app currently reads the server, session, and MySQL variables; payment and email variables are listed for configuration but are not yet wired into the integrations.

| Variable | Purpose |
| --- | --- |
| `PORT` | HTTP port (defaults to `1000`) |
| `SESSION_SECRET` | Secret used to sign session cookies |
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | MySQL connection |
| `APP_URL` | Application base URL |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | Payment-provider credentials |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USER`, `EMAIL_PASS` | Email delivery settings |
| `NODE_ENV` | Runtime environment |

Use your own credentials and test payment keys for local development. Do not commit `.env` or production credentials.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the app with Nodemon |
| `npm start` | Start the app in production mode |
| `npm run lint` | Run ESLint on JavaScript files |

## Notes

- This is a server-rendered, database-backed application; the storefront is not a standalone static site.
- The `npm test` script is currently a placeholder and does not run an automated test suite.
- Wire payment and email configuration to their integrations, and review session/database settings before deploying to production.
