
Decomotive Management ERP — Full Demo (English UI)

This package contains a demo full-stack project (frontend + backend).
It is a simplified demo: backend uses in-memory stores; replace with MongoDB for production.

Structure:
- backend/  -> Node + Express API (port 5000)
- frontend/ -> React app (port 3000)

Quick start (local):
1. Backend:
   cd backend
   npm install
   npm start
   (Server runs on http://localhost:5000)

2. Frontend (in separate terminal):
   cd frontend
   npm install
   npm start
   (Open http://localhost:3000)

Demo users (username / password):
- admin / 1234
- ravi / 1234
- anita / 1234
- partner1 / 1234
- partner2 / 1234

Notes:
- Investment workflow: Admin can mark a vehicle "open for investment" via POST /api/vehicles/:id/open-for-investment
- Partners can create invest requests via POST /api/invest-requests
- Admin approves requests via POST /api/invest-requests/:id/approve
- Selling a vehicle via POST /api/vehicles/:id/sell will compute profit and create investment credits for partners (in /api/investments)
- Withdraw requests via POST /api/withdraw-requests and admin approves via POST /api/withdraw-requests/:id/approve

This is a demo scaffold. For production:
- Add authentication (JWT)
- Replace in-memory arrays with MongoDB
- Add file upload for vehicle images
