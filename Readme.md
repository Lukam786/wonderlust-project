## 📌 Project Overview

**Wanderlust** is a full-stack **MERN-based web application** that allows users to explore, create, edit, and manage travel or property listings. Users can upload images, add exact locations on a map, write reviews, and manage their own content securely.

The project is inspired by platforms like **Airbnb** and focuses on implementing **real-world web development concepts** such as authentication, authorization, session management, cloud storage, validation, and error handling.

This project is suitable for **final-year submission**, **viva explanation**, and **portfolio showcase**.

## 🛠️ Tech Stack

### Frontend  
- HTML  
- CSS  
- Bootstrap  
- JavaScript  

### Backend
- Node.js  
- Express.js  

### Database
- MongoDB  
- Mongoose  

### Other Tools & Services
- **Authentication:** Session-based authentication with cookies  
- **Image Storage:** Cloudinary  
- **Maps & Location:** Mapbox API  
- **Validation:** Joi  
- **Architecture:** MVC (Model–View–Controller)

---

## 🔐 Authentication & Security Features

- User **Signup, Login, and Logout**
- **Session & cookie-based authentication**
- User remains logged in for **24 hours**
- Passwords are **securely hashed**
- Protected routes for authenticated users
- **Ownership-based authorization** for listings and reviews

---

## 🏠 Listing Management

- Only logged-in users can create listings
- Each listing includes:
  - Title  
  - Description  
  - Price  
  - Images  
  - Exact location on map  
- **Edit listing** – allowed only for listing owner
- **Delete listing** – allowed only for listing owner
- Images are uploaded and stored using **Cloudinary**

---

## 🗺️ Location & Map Features

- Users add address while creating a listing
- Address is converted into **latitude and longitude**
- Exact location displayed using **Mapbox**
- Location can be edited by the listing owner

---

## ⭐ Review System

- Only logged-in users can add reviews
- Reviews include:
  - Text  
  - Rating  
- Reviews are linked to both **user and listing**
- **Only review owner can delete their review**

---

## ✅ Validation & Error Handling

- **Joi validation** for:
  - Users  
  - Listings  
  - Reviews  
- Prevents invalid or empty data submission
- Centralized error handling using:
  - `wrapAsync`
  - Express error-handling middleware
- Clear and user-friendly error messages

---

## 📂 Database Design

MongoDB is used to store:
- User data  
- Listings data  
- Reviews data  
- Session information  

---

## 🚀 Key Features Summary

- Full MERN stack implementation
- Secure authentication system
- Session & cookies (24-hour login)
- Cloud-based image upload using Cloudinary
- Map-based exact location support
- Ownership-based access control
- Clean, modular, and scalable code structure

---

## 🎯 Learning Outcomes

Through this project, the following skills were gained:

- Full-stack web development
- MERN stack integration
- Authentication & authorization
- Session & cookie management
- Cloudinary image handling
- Mapbox API integration
- Joi validation & error handling
- MVC architecture
- Real-world project structure

---

## 📌 Conclusion

**Wanderlust** is a complete, secure, and scalable MERN stack web application that demonstrates how modern web platforms work in real life. It successfully combines authentication, listings, reviews, image uploads, and map integration into a single application, making it ideal for academic evaluation and professional portfolios.

---

## 👨‍💻 Author

**Mohammad Lukam Mansuri**  

---

## 📄 License

This project is developed for educational purposes.
