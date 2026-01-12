# 🛒 MERN E-Commerce Platform

A desktop-first, responsive MERN-stack e-commerce application built for hands-on learning and quick demos.

🚀 Live Demo

👉 https://ecommerce-website-1-dfk2.onrender.com

📁 Repository

- GitHub: https://github.com/Manibhargavibendalam/Ecommerce-website

---

✨ Features

- 🔐 JWT Authentication (optional): Secure login, register & protected routes
- 🗄️ MongoDB (Mongoose): Schemas for users, products, orders, reviews; full CRUD
- ☁️ Cloudinary (optional): Image upload & management for products
- 💳 PayPal Integration: Sandbox & production-ready checkout flow
- ♻️ Responsive UI: Desktop, tablet & mobile friendly
- ⚡ Optimized: Code splitting, lazy loading and optimized API calls

---

## Installation & Setup

Follow these steps to run the project locally.

1) Clone the repo

```bash
git clone https://github.com/Manibhargavibendalam/Ecommerce-website.git
cd Ecommerce-website
```

2) Server setup

```bash
cd server
npm install
```

- Create a `.env` file inside `server/` with these values:

```
PORT=5000
MONGO_URI=YOUR_MONGODB_CONNECTION_STRING
PAYPAL_CLIENT_ID=YOUR_PAYPAL_CLIENT_ID
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

3) Client setup

```bash
cd ../client
npm install
```

- (Optional) Create a `.env` file inside `client/`:

```
VITE_API_BASE_URL=http://localhost:5000
```

4) Run the app

Start backend:

```bash
cd server
npm start
```

Start frontend (in a new terminal):

```bash
cd client
npm run dev
```

Open your browser: http://localhost:5173

---

## Deployment

- This project can be deployed to services like Render, Heroku, or Vercel (frontend) + Render/Heroku for the API. The live demo above is deployed on Render.

## Tech Stack

- Frontend: React.js + Vite, React Router DOM, Tailwind CSS (optional)
- Backend: Node.js, Express.js
- Database: MongoDB (Atlas or local)
- Payment: PayPal

## Contributing

Contributions welcome — open an issue or submit a PR.

## License

This project is licensed under the MIT License.

## Author

Manibhargavi Bendalam

- GitHub: https://github.com/Manibhargavibendalam
- LinkedIn: https://www.linkedin.com/in/mani-bhargavi-bendalam-b49125230/
