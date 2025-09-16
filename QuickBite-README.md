# QuickBite

QuickBite is a full-featured **food delivery ordering platform** built using **Lovable AI (No-Code Development)**. It allows customers to browse restaurants, explore menus, add food items to a cart, place orders, and track deliveries.

The platform also includes a restaurant owner dashboard where restaurant owners can manage menus and handle incoming customer orders.

---

# Overview

QuickBite provides a complete food ordering experience similar to platforms like:

- DoorDash
- Uber Eats
- Foodpanda

The application supports two types of users:

1. Customer
2. Restaurant Owner

---

# Features

# 1. Landing Page

The landing page provides users with an engaging food discovery experience.

Features:

- Hero section with delivery location input

Example:

```
Enter your delivery address
```

- Find Food CTA button
- Featured restaurant cards

Restaurant cards display:

- Restaurant image
- Restaurant name
- Cuisine categories
- Customer rating
- Estimated delivery time

---

# 2. Authentication

QuickBite uses **Supabase Authentication**.

Supported login methods:

- Email and Password
- Google Login

---

## User Roles

The platform supports two account types:

### Customer

Customers can:

- Browse restaurants
- Order food
- Track deliveries
- View order history
- Reorder previous meals

---

### Restaurant Owner

Restaurant owners can:

- Manage restaurant menus
- Add/edit/delete food items
- View incoming orders
- Update order status

---

# 3. Customer Flow

## Restaurant Discovery

Customers can browse restaurants through a restaurant listing page.

Features:

- Restaurant card grid
- Cuisine filters
- Sorting options:

  - Highest rated
  - Fastest delivery time

---

# Restaurant Details Page

Each restaurant has a dedicated menu page.

Menu categories:

```
Starters
Mains
Desserts
Drinks
```

Each menu item contains:

- Food image
- Item name
- Description
- Price
- Availability status
- Add to Cart button

Example:

```
Chicken Burger

Grilled chicken burger with fries

Price:
$8.99

[Add To Cart]
```

---

# Shopping Cart

The cart provides a complete ordering summary.

Features:

- Add/remove items
- Increase/decrease quantity
- Persistent cart storage
- Price calculation

Cart displays:

```
Subtotal
Delivery Fee
Total Amount
```

---

# Checkout

The checkout page provides a realistic ordering experience.

Features:

- Delivery address confirmation
- Payment method selector
- Mock payment interface
- Place Order button

No real payment gateway is integrated.

---

# Order Confirmation

After placing an order, customers receive:

- Order number
- Estimated delivery time
- Order summary

---

# Order Tracking

Customers can track their order using a visual status tracker.

Order lifecycle:

```
Order Placed
      ↓
Preparing
      ↓
Out for Delivery
      ↓
Delivered
```

The current status is highlighted.

---

# Order History

Customers can view previous orders.

Features:

- Past order list
- Order date
- Total amount
- Current status
- Reorder button

Reorder automatically restores previous items into the cart.

---

# 4. Restaurant Owner Flow

## Restaurant Dashboard

Restaurant owners have a dashboard to manage incoming orders.

Displays:

- Customer name
- Ordered items
- Total price
- Order status

---

# Order Management

Restaurant owners can update order progress.

Available statuses:

```
Preparing

↓

Out for Delivery

↓

Delivered
```

Status updates are reflected in the customer's tracking page.

---

# Menu Management

Restaurant owners can manage their food catalog.

Features:

- Add menu items
- Edit menu items
- Delete menu items
- Upload food images
- Toggle availability

Each menu item contains:

```
Name

Description

Price

Category

Image

Available Status
```

---

# Database Structure

QuickBite uses **Supabase Database** for storing application data.

---

# restaurants Table

Stores restaurant information.

```
id
owner_id
name
cuisine
rating
delivery_time_estimate
image_url
address
```

---

# menu_items Table

Stores restaurant menu items.

```
id
restaurant_id
name
description
price
category
image_url
available
```

---

# orders Table

Stores customer orders.

```
id
customer_id
restaurant_id
status
total
delivery_address
created_at
```

---

# order_items Table

Stores individual order products.

```
id
order_id
menu_item_id
quantity
price_at_order
```

---

# Image Storage

Supabase Storage is used for:

- Restaurant images
- Menu item images

---

# Application Flow

The complete ordering process:

```
Customer Opens App

        ↓

Search Restaurant

        ↓

Browse Menu

        ↓

Add Items To Cart

        ↓

Checkout

        ↓

Place Order

        ↓

Restaurant Receives Order

        ↓

Restaurant Updates Status

        ↓

Customer Tracks Delivery

        ↓

Order Completed
```

---

# Design

QuickBite follows a modern consumer food delivery design.

Design goals:

- Premium food ordering experience
- Mobile-friendly interface
- Clear navigation
- Strong visual focus on food

---

# Visual Style

Color palette:

- Deep orange/red accents
- White and cream backgrounds

UI elements:

- Rounded restaurant cards
- Large food photography
- Bold pricing
- Clean typography
- Sticky mobile cart summary

The design is inspired by:

- DoorDash
- Uber Eats
- Food delivery marketplaces

---

# Technology Stack

## Development Platform

- Lovable AI (No-Code Development Platform)

## Backend

- Supabase

Used for:

- Authentication
- PostgreSQL Database
- Image Storage

## Application Features

- Responsive UI
- Role-based access
- Shopping cart system
- Order management workflow

---

# Project Goals

QuickBite was created to demonstrate how a complete consumer marketplace application can be built using AI-powered no-code tools.

The project explores:

- E-commerce workflows
- Role-based applications
- Database-driven applications
- Order lifecycle management
- Customer experience design

---

# Future Enhancements

## Payments

- Stripe integration
- Apple Pay
- Google Pay

---

## Delivery Features

- Real-time delivery tracking
- Driver dashboard
- GPS integration
- Estimated arrival prediction

---

## Restaurant Features

- Sales analytics
- Revenue reports
- Inventory management
- Multiple restaurant branches

---

## Customer Features

- Reviews and ratings
- Favorites
- Personalized recommendations
- Loyalty rewards

---

# Disclaimer

QuickBite was built using **Lovable AI**, an AI-powered no-code development platform.

The payment system is a mock implementation and does not process real transactions.

The application focuses on demonstrating the complete food ordering experience, database architecture, and user workflows.

---

# License

This project is created for:

- Educational purposes
- Portfolio demonstration
- No-code application experimentation