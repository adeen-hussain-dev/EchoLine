# EchoLine

A real-time chat application built with Node.js, Express, and Socket.io.

## Features

- Real-time messaging with Socket.io
- User authentication and management
- MySQL database for persistent storage
- Responsive web interface
- Message timestamps with Moment.js

## Tech Stack

- **Backend:** Node.js, Express.js, Socket.io
- **Database:** MySQL
- **Frontend:** HTML, CSS, JavaScript
- **Tools:** Nodemon (development)

## Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Configure database connection in `config/db.js`
4. Start the server:
   ```bash
   npm start
   ```

## Usage

Open `http://localhost:3000` in your browser to start chatting.

## File Structure

- `server.js` - Main server file
- `config/db.js` - Database configuration
- `public/` - Frontend assets (HTML, CSS, JavaScript)

## License

ISC
