# Hospital Examination Scheduling System

A web application for scheduling PET/CT examinations, built to handle the specific requirements of radioactive pharmaceutical management and patient scheduling.

## Features

- **Radiopharmaceutical Dose Calculation** — Automatically calculates the required dosage per patient based on BMI using a cubic regression formula.
- **Smart Appointment Scheduling** — An algorithm recommends optimal appointment dates by tracking cumulative daily radiation doses across all scheduled patients. Dates are colour-coded (green / orange / red) based on remaining dose capacity, minimising radioactive waste and reducing patient wait times.
- **Patient Portal** — Register, log in, book and cancel appointments, view history, and manage profile.
- **Admin & Nurse Dashboard** — Manage all users and appointments, mark appointments as completed.
- **Secure Authentication** — JWT-based auth with bcrypt password hashing.
- **Email Confirmation** — Automatic confirmation emails sent to patients on booking.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, Bootstrap |
| Backend | Node.js, Express.js |
| Database | MongoDB (Mongoose) |
| Auth | JWT, bcryptjs |
| Email | Nodemailer |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [MongoDB](https://www.mongodb.com/) running locally on port 27017

### Installation

```bash
git clone https://github.com/D3Nl5/hospital-appointment-scheduler.git
cd hospital-appointment-scheduler
npm install
```

### Configuration

Create a `.env` file in the root directory:

```
JWT_SECRET=your-strong-random-secret
EMAIL_USER=your-gmail@gmail.com
EMAIL_PASS=your-gmail-app-password
```

> For `EMAIL_PASS`, use a [Gmail App Password](https://support.google.com/accounts/answer/185833), not your regular Google password.

### Run

```bash
node app.js
```

Open your browser at `http://localhost:3000`.

## Roles

| Role | Capabilities |
|---|---|
| `patient` | Register, log in, book/cancel appointments, view history, edit profile |
| `nurse` | View all appointments, mark appointments as completed |
| `admin` | All nurse capabilities + manage all users |