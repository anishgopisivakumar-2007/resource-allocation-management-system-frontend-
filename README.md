Resource Allocation Management System – Frontend

Live Application

**Frontend:** https://resource-allocation-management-syst.vercel.app
**Backend API:** https://resource-allocation-management-system-ixia.onrender.com/

About the Project

The Resource Allocation Management System (RAMS) is a web application developed as part of the T.I.M.E. Full Stack Development assignment (FSD-01).
The application provides a platform where users can view available resources and submit allocation requests. Administrators can manage resources, review requests, and approve or reject allocations.
This frontend is developed using React and communicates with the backend through REST APIs. Authentication is handled using JWT stored in HTTP-only cookies.

Technologies Used

- React
- Vite
- JavaScript
- React Router DOM
- Axios
- HTML
- CSS

Features

User

- Register and log in.
- View available resources.
- Submit resource allocation requests with a purpose.
- View submitted requests and their status.
- View active allocations.
- Log out securely.

Admin

- Log in using an administrator account.
- Create new resources.
- Edit existing resource details.
- Delete resources that are not currently allocated.
- View all resources and their availability.
- View submitted allocation requests.
- Approve or reject allocation requests.
- Provide a rejection reason when rejecting requests.
- View current allocations.
- Log out securely.

Application Routes

| Route | Description |
|---|---|
| `/login` | Login page |
| `/register` | User registration page |
| `/dashboard` | User dashboard |
| `/admin` | Admin dashboard |
The application uses protected routes to restrict access based on authentication status and user role.

Backend Integration

The frontend communicates with the backend using Axios.
The API service is configured with:
- A configurable backend URL through environment variables.
- `withCredentials: true` to include cookies in API requests.
- JSON request headers.

API Endpoints

The following endpoints are used by the frontend. All paths are relative to the backend API base URL (`/api`).
| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a new user |
| POST | `/auth/login` | Authenticate a user |
| GET | `/auth/me` | Get the authenticated user's details |
| POST | `/auth/logout` | Log out |
| GET | `/resources` | Retrieve resources |
| POST | `/resources` | Create a resource |
| PUT | `/resources/:id` | Update a resource |
| DELETE | `/resources/:id` | Delete a resource |
| POST | `/allocations/request` | Submit an allocation request |
| GET | `/allocations/my-requests` | View personal requests |
| GET | `/allocations/my-allocations` | View personal allocations |
| GET | `/allocations/requests` | View all allocation requests |
| PATCH | `/allocations/requests/:id/approve` | Approve an allocation request |
| PATCH | `/allocations/requests/:id/reject` | Reject an allocation request |
| GET | `/allocations/current` | View current allocations |

Project Structure

```text
frontend/
├── public/
├── src/
│   ├── pages/
│   │   ├── UserDashboard.jsx
│   │   └── AdminDashboard.jsx
│   ├── services/
│   │   └── api.js
│   ├── App.jsx
│   ├── App.css
│   ├── UserDashboard.css
│   ├── AdminDashboard.css
│   ├── index.css
│   └── main.jsx
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
└── vite.config.js
```

Installation and Setup

1. Clone the Repository

```bash
git clone https://github.com/anishgopisivakumar-2007/resource-allocation-management-system-frontend-.git
```

2. Navigate to the Project Directory

```bash
cd resource-allocation-management-system-frontend-
```

3. Install Dependencies

```bash
npm install
```

4. Configure Environment Variables

Create a `.env` file in the root directory of the frontend project.
For local development with the backend running on localhost:
```env
VITE_API_URL=http://localhost:3000/api
```
To connect to the deployed backend:
```env
VITE_API_URL=https://resource-allocation-management-system-ixia.onrender.com/api
```

5. Start the Development Server

```bash
npm run dev
```
The application will be available at:
```text
http://localhost:5173
```

Build and Preview

To generate the production build:
```bash
npm run build
```

To preview the production build locally:

```bash
npm run preview
```

Deployment

The frontend is deployed using Vercel.
**Deployment URL:**
https://resource-allocation-management-syst.vercel.app
Vercel Configuration

| Setting | Value |
|---|---|
| Framework Preset | Vite |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Install Command | `npm install` |
The following environment variable is configured for production:
```env
VITE_API_URL=https://resource-allocation-management-system-ixia.onrender.com/api
```
The frontend communicates with the separately deployed backend hosted on Render.

Database

The frontend does not directly communicate with the database. All database operations are handled by the backend, which uses MongoDB and Mongoose.

Testing

The application can be tested using the following workflow:
1. Open the live application.
2. Register a new user account.
3. Log in using the registered credentials.
4. View available resources.
5. Submit an allocation request.
6. Check the request status in the user dashboard.
7. Log in as an administrator.
8. Manage resources and review allocation requests.
9. Approve or reject requests.
10. Verify the updated allocation status.
