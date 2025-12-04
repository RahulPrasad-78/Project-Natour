# Project Natour

Project Natour is a web application for discovering and booking tours. Users can browse available tours, view details, book trips, and manage their profiles. Administrators can add, update, and delete tours, manage bookings, and oversee user activity.

## Features

- Browse and search tours with filters
- View detailed tour information, images, and itineraries
- User registration, login, and profile management
- Book and cancel tours
- Admin dashboard for managing tours and bookings
- Secure authentication (JWT)
- Ready for payment integration (e.g., Stripe)

## Tech Stack

- Backend: Node.js, Express
- Database: MongoDB (Mongoose)
- Frontend: React
- Authentication: JWT
- Dev Tools: ESLint, Prettier, Jest

## Installation

1. Clone the repository:

   ```bash
   git clone <repo-url> "c:\Users\ravis\Desktop\Project Natour"
   cd "c:\Users\ravis\Desktop\Project Natour"
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Set up environment variables:
   - Copy `.env.example` to `.env`
   - Fill in your database URL, JWT secret, and any API keys

## Usage

- Start the development server:
  ```bash
  npm run dev
  ```
- Build frontend for production:
  ```bash
  npm run build
  ```
- Run tests:
  ```bash
  npm test
  ```

## Environment Variables

Example `.env` settings:

```
PORT=3000
DATABASE_URL=mongodb://localhost:27017/natour
JWT_SECRET=your_jwt_secret
```

## Project Structure

- `/backend` — API server, models, controllers
- `/frontend` — React client app
- `/docs` — API and design documentation

## Contributing

- Fork the repository and create a feature branch
- Write tests for new features
- Follow code style and run linters before committing
- Open a pull request with a clear description

## License

This project is licensed under the MIT License.

## Contact

For questions or support, contact the maintainer at [your-email@example.com].
