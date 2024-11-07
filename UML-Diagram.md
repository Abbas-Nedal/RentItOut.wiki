![image](https://github.com/user-attachments/assets/9497454a-07bd-44ad-9bc6-eaf7e402f4cb)

# Database Schema

## Users Table
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    phone_number VARCHAR(15) NULL,
    address TEXT NULL,
    verified TINYINT(1) DEFAULT 0 NULL,
    role ENUM('user', 'admin') DEFAULT 'user' NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NULL
);
```

## Items Table
```sql
CREATE TABLE items (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT NULL,
    quantity INT NOT NULL,
    category VARCHAR(100) NULL,
    price_per_day DECIMAL(10, 2) NOT NULL,
    available TINYINT(1) DEFAULT 1 NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NULL,
    available_quantity INT DEFAULT 0 NOT NULL,
    CONSTRAINT items_ibfk_1 FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE CASCADE
);
CREATE INDEX user_id ON items (user_id);
```

## Rentals Table
```sql
CREATE TABLE rentals (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    item_id INT NOT NULL,
    quantity INT NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    total_price DECIMAL(10, 2) NOT NULL,
    insurance_fee DECIMAL(10, 2) NULL,
    platform_fee DECIMAL(10, 2) NULL,
    status ENUM('pending', 'completed', 'cancelled') DEFAULT 'pending' NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NULL,
    completed_at TIMESTAMP NULL,
    amount_paid DECIMAL NULL,
    paid TINYINT NULL,
    CONSTRAINT rentals_ibfk_1 FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE CASCADE,
    CONSTRAINT rentals_ibfk_2 FOREIGN KEY (item_id) REFERENCES items (id) ON DELETE CASCADE
);
CREATE INDEX user_id ON rentals (user_id);
CREATE INDEX item_id ON rentals (item_id);
```

## Logistics Table
```sql
CREATE TABLE logistics (
    id INT AUTO_INCREMENT PRIMARY KEY,
    rental_id INT NOT NULL,
    pickup_location VARCHAR(255) NULL,
    delivery_option ENUM('pickup', 'delivery') NOT NULL,
    delivery_fee DECIMAL(10, 2) DEFAULT 0.00 NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NULL,
    CONSTRAINT logistics_ibfk_1 FOREIGN KEY (rental_id) REFERENCES rentals (id) ON DELETE CASCADE
);
CREATE INDEX rental_id ON logistics (rental_id);
```

## Payment Transactions Table
```sql
CREATE TABLE payment_transactions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    rental_id INT NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    payment_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP NULL,
    payment_method VARCHAR(50) NULL,
    status ENUM('pending', 'completed', 'failed') DEFAULT 'pending' NULL,
    CONSTRAINT payment_transactions_ibfk_1 FOREIGN KEY (rental_id) REFERENCES rentals (id) ON DELETE CASCADE
);
CREATE INDEX rental_id ON payment_transactions (rental_id);
```

## Reviews Table
```sql
CREATE TABLE reviews (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    item_id INT NOT NULL,
    rating INT NOT NULL,
    comment TEXT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NULL,
    CONSTRAINT reviews_ibfk_1 FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE CASCADE,
    CONSTRAINT reviews_ibfk_2 FOREIGN KEY (item_id) REFERENCES items (id) ON DELETE CASCADE
);
CREATE INDEX user_id ON reviews (user_id);
CREATE INDEX item_id ON reviews (item_id);
```
---