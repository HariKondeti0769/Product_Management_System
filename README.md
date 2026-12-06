# Product_Management_System
# Product Management System (PMS)

A browser-based **Product Management System** designed to simplify product management, inventory tracking, supplier management, sales, and reporting through a centralized and user-friendly interface.

## Features

- **Dashboard:** Overview of products, inventory, sales, and system activities.
- **Product Management:** Add, view, edit, delete, search, and filter products.
- **Category Management:** Organize products into different categories.
- **Supplier Management:** Maintain supplier information and associations with products.
- **Inventory Management:** Track opening stock, purchased quantity, sold quantity, and available stock.
- **Sales & Orders:** Create orders, enter customer details, and validate product availability.
- **Reports:** View product and sales reports.
- **CSV Export:** Export product and sales information.
- **Role Selection:** Demo login with Administrator, Manager, Sales Staff, and Customer roles.
- **Data Persistence:** Store application data using browser localStorage and sessionStorage.
- **Responsive Interface:** User-friendly interface for different screen sizes.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive design |
| JavaScript | Application logic and functionality |
| localStorage | Persistent application data |
| sessionStorage | Session information |
| Git & Git
## Code Snippets

### 1. Inventory Stock Calculation

The system calculates available stock using the following formula:

```javascript
availableStock = openingStock + purchasedQuantity - soldQuantity;
```

**Example:**
```javascript
let openingStock = 30;
let purchasedQuantity = 20;
let soldQuantity = 5;

let availableStock =
    openingStock + purchasedQuantity - soldQuantity;

console.log(availableStock); // 45
```

### 2. Storing Data Using Local Storage

The application uses browser localStorage to save product information.

```javascript
localStorage.setItem(
    "pms_data_v1",
    JSON.stringify(products)
);
```

### 3. Retrieving Stored Data

Previously saved data can be retrieved from localStorage.

```javascript
let products = JSON.parse(
    localStorage.getItem("pms_data_v1")
) || [];
```

### 4. Running the Project

Since this is a frontend application, open the `index.html` file in a web browser to run the project.
