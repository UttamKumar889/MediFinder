# MediFinder

MediFinder is a medicine-discovery and pharmacy-inventory web application. It helps users find medicine listings by PIN code and gives pharmacy accounts tools to manage their inventory. The application includes account authentication, pharmacy approval workflows, and an administrator review page.

## Features

- Medicine search by name and PIN code
- Medicine-seeker, pharmacy, and administrator accounts
- Pharmacy inventory management
- Pharmacy stock and activity tracking
- MongoDB-backed user profiles, searches, and favorites
- Pharmacy approval queue for administrators
- Password hashing and HTTP-only, MongoDB-backed sessions
- Responsive HTML, CSS, and JavaScript interface

## Technology Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Node.js, Express
- **Database:** MongoDB with Mongoose
- **Authentication:** bcryptjs and express-session
- **Session Storage:** connect-mongo
- **Security:** helmet and express-rate-limit

## Project Structure

```text
MediFinder/
├── Medi Finder/
│   ├── css/
│   ├── images/
│   ├── js/
│   ├── scripts/
│   ├── index.html
│   ├── medicines.html
│   ├── pharmacy.html
│   ├── admin.html
│   ├── login.html
│   ├── signup.html
│   ├── profile.html
│   ├── server.js
│   ├── package.json
│   └── .env.example
├── project.html
├── project.css
└── README.md
```

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/UttamKumar889/MediFinder.git
cd MediFinder/"Medi Finder"
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure the environment

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Set a strong, unique value for `SESSION_SECRET` and private administrator credentials:

```env
PORT=3000
MONGODB_URI=mongodb://127.0.0.1:27017/medi_finder
SESSION_SECRET=replace-with-a-long-random-secret
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=replace-with-a-secure-password
```

Make sure MongoDB is running locally before starting the application.

### 4. Start the server

```bash
npm start
```

Open `http://127.0.0.1:3000` in a browser.

For automatic server restarts during development:

```bash
npm run dev
```

## Demo Data

To add clearly marked demo listings to a local database:

```bash
npm run seed:demo
```

The demo seed includes Paracetamol listings for PIN code `560001`. Demo records are not real pharmacies, contacts, prices, or stock levels.

The seed command refuses production mode and non-local MongoDB hosts.

## Accounts and Search Behavior

- Medicine-seeker accounts can search medicines and save favorites.
- Pharmacy accounts can prepare and update inventory.
- New pharmacy accounts begin with `pending` status.
- An administrator must approve pending pharmacies before their inventory appears in public search.
- Public search groups pharmacies by the first three digits of the entered PIN code.
- The application does not provide exact travel distance or real-time stock guarantees.

The administrator review page is available at `/admin.html`. Pharmacy submissions and license details should be verified independently before approval.

## Important Notes

Pharmacy-submitted prices and stock levels are not independently verified. Users should contact the pharmacy directly before relying on a listing. MediFinder does not process orders and does not replace professional medical advice.

## Production Notes

Before deploying:

- Set `NODE_ENV=production`.
- Use HTTPS.
- Replace all example administrator credentials.
- Use a strong, unique session secret.
- Use restricted MongoDB credentials.
- Configure a real email-verification and password-recovery service.
- Restrict access to the administrator review workflow.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Commit the changes.
5. Open a pull request.

```bash
git checkout -b feature/your-feature
```

## License

This project is intended for educational purposes. No license is currently specified.
