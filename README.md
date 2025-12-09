

# 🛍️ Bazaar Buddy - Hyperlocal E-Commerce Platform

**Bazaar Buddy** is a responsive web application designed to connect local vendors with nearby customers. It features a dual-interface system (Customer & Vendor) managed by a comprehensive Admin panel, all powered by Firebase Realtime Database.

-----

## 📂 File Directory & Purpose

Below is a detailed explanation of every file in the project.

### 🔐 Authentication & Onboarding

| File Name | Purpose |
| :--- | :--- |
| **`index.html`** | **Entry Point.** Handles User Login and Registration using Email/Password or Google Auth. Detects if a user is new or existing and redirects them accordingly. |
| **`setup.html`** | **Role Selection.** After signing up, users choose to be a **Customer** or a **Vendor**. Collects initial data (Name, Address for Customers; Shop Name, Category for Vendors). |

### 👤 Customer Interface

| File Name | Purpose |
| :--- | :--- |
| **`dashboard.html`** | **Home Page.** Displays nearby shops, promotional banners (Ads), and categories. Checks user geolocation to find local vendors. |
| **`vendor_shop.html`** | **Storefront.** Displays a specific vendor's profile, rating, and product catalog. Customers can add items to their cart from here. |
| **`product_info.html`** | **Product Details.** Shows large product images, description, and price. Allows customers to read and write **Reviews**. |
| **`cart.html`** | **Checkout.** Manages cart items, quantities, and bill calculation. Includes **Coupon Code** logic (`WELCOME50`), Address input, Payment mode selection, and generates a **Digital Receipt**. |
| **`orders.html`** | **Order History.** Lists active and past orders with live status updates (Pending $\to$ Cooking $\to$ Delivered). |
| **`profile.html`** | **User Settings.** Allows customers to edit personal details, view total money spent, and manage interest tags. |
| **`saved.html`** | *(Optional)* Placeholder for saved/favorite items (can be linked to `dashboard.html`). |
| **`explore.html`** | *(Optional)* Placeholder for map view or trending items (can be linked to `dashboard.html`). |

### 🏪 Vendor Interface

| File Name | Purpose |
| :--- | :--- |
| **`vendor_dashboard.html`** | **Main Hub.** Shows live stats (Revenue, Total Orders), Quick Actions, and a toggle switch to mark the shop **Open/Closed** globally. |
| **`vendor_orders.html`** | **Order Management.** A Kanban-style board to view Incoming (Pending), Processing, and History orders. Vendors Accept, Reject, and Mark orders as Delivered here. |
| **`vendor_inventory.html`** | **Product Management.** Add new products (Image, Name, Price, Qty) and delete old ones. Updates stock status automatically. |
| **`vendor_insights.html`** | **Analytics.** Visual charts (using Chart.js) for Revenue trends, Order Status distribution, and Top Selling Products. |
| **`vendor_profile.html`** | **Shop Settings.** Edit Shop Name, Logo, Address, and toggle delivery capabilities. |

### 🛡️ Admin Interface

| File Name | Purpose |
| :--- | :--- |
| **`admin.html`** | **Super Admin Panel.** Manage the entire platform. Approve new vendors, create global **Ad Banners**, monitor all orders, moderate reviews, and configure platform fees. |

-----

## 🚀 Features

### For Customers

  * **Live Order Tracking:** See status changes in real-time.
  * **Smart Cart:** Auto-calculates totals and applies coupons.
  * **Geolocation:** Finds shops based on current location.
  * **Reviews:** Rate shops and write product reviews.

### For Vendors

  * **Real-time Dashboard:** Orders pop up instantly without refreshing.
  * **Inventory Control:** Manage stock levels easily.
  * **Analytics:** Track daily/weekly revenue graphs.
  * **Customer Connect:** One-click call button for customers.

### For Admins

  * **Vendor Verification:** Approve/Reject shop applications.
  * **Ad Manager:** Push promotional banners to all user dashboards.
  * **Global Monitoring:** View every transaction on the platform.

-----

## 🛠️ Setup Instructions

To run this project on your local machine or host it:

### 1\. Prerequisities

You do not need Node.js or NPM. This project uses **Vanilla JS modules** and **CDNs**. You only need a code editor (VS Code) and a browser.

### 2\. Firebase Configuration

1.  Go to [Firebase Console](https://console.firebase.google.com/).
2.  Create a new project.
3.  **Enable Authentication:**
      * Go to Build \> Authentication \> Sign-in method.
      * Enable **Email/Password** and **Google**.
4.  **Enable Realtime Database:**
      * Go to Build \> Realtime Database \> Create Database.
      * Start in **Test Mode** (read/write: true).
5.  **Get Config:**
      * Go to Project Settings \> General \> Your apps \> Web app.
      * Copy the `firebaseConfig` object (apiKey, authDomain, etc.).

### 3\. Connect the Code

Open **every HTML file** in your code editor. Look for the script section at the bottom:

```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    // ... paste your actual config here
};
```

Replace the placeholder config with your actual Firebase credentials in **all files**.

### 4\. Run the App

  * Open `index.html` in your browser.
  * **Register** a new account.
  * **Setup:** Choose "Vendor" to test the shop side, or "Customer" to test shopping.
  * **Admin:** To access `admin.html`, you can manually navigate to `admin.html` in your browser URL bar (e.g., `localhost:5500/admin.html`).

-----

## 📊 Database Structure

The app expects the following JSON structure in Firebase Realtime Database. You can simply start using the app, and it will auto-generate this structure, or you can import the JSON provided in the previous steps.

  * `users/{uid}`: Stores profile, role (customer/vendor), cart, and personal orders.
  * `promotions/{id}`: Stores global ads created by Admin.
  * `config`: Stores platform fees and maintenance status.

-----

## 📦 Dependencies (CDNs)

  * **Firebase SDK:** v10.7.1 (Auth, Database)
  * **FontAwesome:** v6.4.0 (Icons)
  * **Chart.js:** For Analytics graphs.
  * **html2canvas:** For downloading order receipts.
  * **Google Fonts:** Plus Jakarta Sans & Poppins.

-----

## 🌟 How to Demo

1.  Open `index.html` and register as **User A** (Select Role: **Vendor**).
2.  Complete setup for "Pizza Hut". Add 2 products in `vendor_inventory.html`.
3.  Open `index.html` in an Incognito window and register as **User B** (Select Role: **Customer**).
4.  As User B, go to `dashboard.html`, see "Pizza Hut", add items to cart, and place an order.
5.  Switch back to **User A** (Vendor window). Go to `vendor_dashboard.html`. You will see the live order\!
6.  Accept the order as Vendor.
7.  Switch back to **User B**. Go to `orders.html`. You will see the status change to "Cooking".

### Enjoy building with Bazaar Buddy\! 🚀
