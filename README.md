# 🎓 CampusPass – Campus Event Management & Booking Platform

**CampusPass** is a full-stack web application designed to simplify campus event discovery, management, and registration. It provides a centralized platform where students can explore upcoming college events, book passes, manage their registrations, and save their favourite events, while faculty members can create and manage events and handle student check-ins.

The platform features role-based authentication, real-time seat availability validation, booking management, and a responsive user interface.

## 🚀 Features

### 👨‍🎓 Student Dashboard
- Browse and explore upcoming college events.
- Search events by name, venue, or organizer.
- Filter events by category, date, price, and availability.
- Sort events by date, price, title, or available seats.
- Add events to a personal wishlist.
- View detailed event information.
- Book 1–4 passes in a single booking.
- Apply discount coupon codes.
- View booking history and digital passes.
- Cancel eligible bookings.
- Download or print booking receipts.
- Manage personal profile information.

### 👨‍🏫 Faculty Dashboard
- Secure faculty registration using an invitation code.
- Create and publish campus events.
- Edit and delete events.
- Upload event posters.
- View event statistics and booking information.
- Access attendee lists for managed events.
- Search attendees by name, booking reference, or student ID.
- Check in registered students.
- Cancel events with a cancellation reason.

### 🔐 Authentication & Security
- Secure student and faculty authentication.
- Password hashing using bcrypt.
- JWT-based authentication.
- MongoDB-backed server-side sessions.
- HttpOnly and SameSite session cookies.
- Role-based access control.
- Event ownership verification.
- Input validation and booking capacity checks.

### 🎟️ Booking System
- Server-side booking price calculation.
- Group bookings for up to four people.
- Duplicate booking prevention.
- Seat availability validation.
- CAMPUS10 discount coupon (10% off).
- Booking cancellation and automatic seat restoration.
- Booking references and itemized demo receipts.
- Student check-in management.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, HTML5, CSS3, JavaScript |
| Build Tool | Vite |
| Routing | React Router |
| State Management | React Context API |
| API Communication | Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JWT, bcrypt |
| Session Management | Express Session, connect-mongo |
| File Uploads | Multer |
| Testing | Node.js API Integration Tests |
| Deployment | Docker, Render |

## 📂 Project Structure

```text
CampusPass-BEE/
│
├── client/
│   └── src/
│       ├── components/
│       ├── context/
│       ├── pages/
│       ├── App.jsx
│       ├── api.js
│       ├── main.jsx
│       └── styles.css
│
├── js/
│   └── Frontend JavaScript Modules
│
├── tests/
│   └── api-test.js
│
├── uploads/
│
├── server.js
├── server-mongodb.js
├── server-data.js
├── API.md
├── FEATURE_GUIDE.md
├── DEPLOYMENT.md
├── Dockerfile
├── render.yaml
├── package.json
└── .env.example
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/CampusPass-BEE.git
```

```bash
cd CampusPass-BEE
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory by copying `.env.example`.

```bash
PORT=3000

MONGODB_URI=mongodb://127.0.0.1:27017
MONGODB_DB=campuspass

JWT_SECRET=your_long_random_jwt_secret
SESSION_SECRET=your_different_session_secret

FACULTY_CODE=your_faculty_invitation_code

NODE_ENV=development

CLIENT_ORIGIN=http://localhost:5173
```

Make sure MongoDB is running locally or provide your MongoDB Atlas connection string.

### 4. Build the Frontend

```bash
npm run build
```

### 5. Start the Application

```bash
npm start
```

Open your browser:

```text
http://localhost:3000
```

### 💻 Development Mode

For frontend and backend development, open two terminals.

**Terminal 1 – Backend**

```bash
npm run dev
```

**Terminal 2 – Frontend**

```bash
npm run client:dev
```

Open:

```text
http://localhost:5173
```

## 🔑 Demo Credentials

You can use the following accounts to explore the application.

| Role | Email | Password |
|---|---|---|
| Student | student@campus.edu | 123456 |
| Faculty | faculty@campus.edu | 123456 |

Select the corresponding role on the login screen.

New faculty registrations require the invitation code configured in the `.env` file.

## 🔗 API Endpoints

All API routes start with `/api`.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/signup` | Register a new user |
| POST | `/auth/login` | User login |
| GET | `/auth/me` | Get current user |
| POST | `/auth/logout` | Logout |
| PUT | `/profile` | Update profile |
| GET | `/events` | Fetch all events |
| POST | `/events` | Create an event |
| PUT | `/events/:id` | Update an event |
| DELETE | `/events/:id` | Delete an event |
| POST | `/quote` | Calculate booking price |
| GET | `/tickets` | Get user bookings |
| POST | `/tickets` | Book event passes |
| DELETE | `/tickets/:id` | Cancel a booking |
| GET | `/wishlist` | Get saved events |
| POST | `/wishlist/:id` | Add event to wishlist |
| DELETE | `/wishlist/:id` | Remove from wishlist |
| GET | `/events/:id/attendees` | View attendees |
| POST | `/events/:id/cancel` | Cancel an event |
| POST | `/events/:id/check-in` | Check in attendees |
| GET | `/health` | Check API health |

For detailed request and response information, refer to [API Documentation](API.md).

## 🧪 Testing

The project includes API integration tests covering:

- User authentication and authorization.
- Event creation, updating, and deletion.
- Input validation.
- Booking capacity and duplicate prevention.
- Coupon and pricing calculations.
- Booking cancellation.
- Faculty ownership restrictions.
- Attendee privacy and check-in.
- Session management.

