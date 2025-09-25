# 🌱 Plant Shop – React + Redux Project

This project was created as part of the **IBM Developing Front-End Apps with React** course.  
It is a simple e-commerce web application for a **houseplant shop** and demonstrates the use of React, Redux, and component-based architecture.  

The assignment is graded on **50 points across 19 tasks**, and this repository includes all the required features.

---

## 🚀 Project Features

### 🔹 GitHub (6 points)
- ✅ Public GitHub repository is available.  
- ✅ Redux-related files and state management code are included.  

### 🔹 Landing Page (5 points)
- ✅ Background image.  
- ✅ Company name.  
- ✅ Short paragraph about the company.  
- ✅ **Get Started** button linking to the product listing page.  

### 🔹 Product Listing Page (9 points)
- ✅ Six unique houseplants for sale (thumbnail, name, price).  
- ✅ Plants grouped into at least three categories (e.g., Indoor, Outdoor, Air Purifying).  
- ✅ **Add to Cart button** behavior:  
  - Increases cart icon count by one.  
  - Disables button once clicked.  
  - Adds the correct plant to the cart.  

### 🔹 Header (7 points)
- ✅ Displays on both product listing and shopping cart pages.  
- ✅ Shopping cart icon shows total number of items in cart.  
- ✅ Navigation links to switch between pages.  

### 🔹 Shopping Cart Page (23 points)
- ✅ Displays total number of plants in the cart.  
- ✅ Displays total cost of all items.  
- ✅ Each plant in cart shows thumbnail, name, and unit price.  
- ✅ **Increase button** increments item quantity and updates totals.  
- ✅ **Decrease button** decrements item quantity and updates totals.  
- ✅ **Delete button** removes plant from cart.  
- ✅ **Checkout button** shows “Coming Soon” message.  
- ✅ **Continue Shopping button** links back to product listing page.  

---

## 🛠️ Technologies Used
- React (with Class and Functional Components)  
- Redux for state management  
- JavaScript (ES6)  
- CSS for styling  

---

## 📂 Repository Structure
- `src/components/` → React components (LandingPage, ProductList, Header, Cart, etc.)  
- `src/redux/` → Redux store, actions, and reducers  
- `public/` → Static files and images (houseplant thumbnails, background image)  

---

## 🌍 Live Demo
[Deployed Project Link](https://your-deployment-link.com)  

---

## 📦 Installation & Setup
1. Clone the repository:  
   ```bash
   git clone https://github.com/your-username/plant-shop.git
   
2. Navigate to the folder:
cd plant-shop


3. Install dependencies:
npm install


4. Start the development server:
npm start


5. Build for production:
npm run build
