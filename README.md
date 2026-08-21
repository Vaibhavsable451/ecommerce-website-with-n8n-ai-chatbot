# 🛍️ ShopEase — Modern E-commerce Website

A responsive **front-end e-commerce website** built with **HTML, CSS, and JavaScript**, featuring product browsing, search, price sorting, shopping cart management, and a simple checkout flow.

The project focuses on creating a clean, modern shopping experience using vanilla web technologies without external frameworks.

---

## 🚀 Live Features

### 🛒 Shopping Experience

* Browse featured products
* View product images and prices
* Add products to the shopping cart
* Remove products from the cart
* Automatically calculate cart total
* Display real-time cart item count
* Simple checkout interaction

### 🔎 Product Search

* Search products instantly by name
* Dynamic filtering while typing
* Case-insensitive product search

### ↕️ Product Sorting

Sort products by:

* Default order
* Price: Low to High
* Price: High to Low

### 📱 Responsive Design

* Desktop-friendly layout
* Mobile-responsive product grid
* Responsive search bar
* Mobile-friendly shopping cart panel
* Adaptive hero section

### 🎨 Modern UI

* Sticky navigation header
* Modern product cards
* Hover animations
* Responsive grid layout
* Gradient hero section
* Floating shopping cart panel

---

## 🧠 How It Works

The application uses a JavaScript product array as the data source.

```text
Product Data
     ↓
Render Products
     ↓
Search / Filter
     ↓
Sort Products
     ↓
Add to Cart
     ↓
Cart Management
     ↓
Calculate Total
     ↓
Checkout
```

The cart is maintained in JavaScript memory and dynamically updated whenever products are added or removed.

---

## 🛠️ Tech Stack

| Technology | Purpose                                   |
| ---------- | ----------------------------------------- |
| HTML5      | Page structure and semantic content       |
| CSS3       | Styling, responsive layout and animations |
| JavaScript | Product rendering and application logic   |
| Unsplash   | Product imagery                           |

---

## ✨ Key JavaScript Functionality

### Product Rendering

Products are dynamically generated from a JavaScript array instead of being hardcoded into the HTML.

```javascript
const products = [
  {
    id: 1,
    name: 'Wireless Headphones',
    price: 1999,
    image: '...'
  }
];
```

### Search

Users can search products dynamically:

```javascript
products.filter(product =>
  product.name.toLowerCase().includes(value)
);
```

### Sorting

Products can be sorted according to price:

```javascript
sorted.sort((a, b) => a.price - b.price);
```

### Cart Management

The application supports:

* Add to cart
* Remove from cart
* Cart item counting
* Automatic total calculation
* Empty-cart handling

---

## 📦 Sample Products

The demo includes products such as:

* 🎧 Wireless Headphones — ₹1,999
* ⌚ Smart Watch — ₹2,999
* 👟 Running Shoes — ₹2,499
* 🎒 Backpack — ₹1,499
* 💻 Laptop — ₹54,999
* 📱 Mobile Phone — ₹18,999

---

## 📂 Project Structure

```text
ShopEase/
│
└── index.html
```

The current version is intentionally lightweight and keeps the HTML, CSS, and JavaScript in a single file for easy demonstration and deployment.

---

## ▶️ Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/Vaibhavsable451/shopease
```

### 2. Open the project

Navigate to the project directory.

### 3. Run

Open:

```text
index.html
```

in any modern web browser.

No backend or database setup is required for the current demo.

---

## 🎯 Project Objectives

The project was created to practice and demonstrate:

* Front-end web development
* DOM manipulation
* JavaScript event handling
* Dynamic UI rendering
* Search and filtering
* Sorting algorithms
* Shopping cart logic
* Responsive web design
* User interaction and state management

---

## 🔮 Future Improvements

Possible future enhancements include:

* 🔐 User authentication
* 🗄️ Backend API integration
* 💳 Real payment gateway
* 📦 Product database
* ❤️ Wishlist functionality
* 📊 Admin dashboard
* 🧾 Order history
* 🔔 Toast notifications
* 🛒 Product quantity controls
* 🌙 Dark mode
* ☁️ Cloud deployment

---

## 👨‍💻 Author

**Vaibhav Sable**

MCA Graduate | AI/GenAI & Full-Stack Developer

### 💻 Areas of Interest

`Java` • `Spring Boot` • `React.js` • `Python` • `AI/GenAI` • `Web Development`

---

⭐ If you find this project useful, consider giving the repository a star!
