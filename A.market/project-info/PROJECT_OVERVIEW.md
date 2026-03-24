# Project Overview

## What this project does
This project is an Amazon-style market management system built in Python inside a Jupyter notebook.
It models and manages:
- Users and customers
- Customer login
- Products and stock
- Payments (cash, card, wallet)
- Orders and order flow
- A management system for CRUD operations
- A Tkinter desktop GUI for interacting with customers, products, and orders

## Main parts in the notebook
- `UserInfo`, `Customer`, `Customer_login`: customer data, IDs, orders, login/logout state.
- `Product`: price, info, stock, and sold/unsold status.
- `Payment` + subclasses (`CashPayment`, `CardPayment`, `WalletPayment`): polymorphic payment behavior.
- `Order`: stock check, payment processing, status updates, and cancellation behavior.
- `AmazonMarketSystem`: add/view/search/edit/delete for customers, products, and orders.
- `AmazonMarketGUI`: Tkinter interface with tabs for Customers, Products, and Orders.

## Current scope
The notebook includes both backend logic (OOP classes) and a GUI layer in one file (`A.market.ipynb`).
