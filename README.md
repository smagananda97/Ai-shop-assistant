# AI Shop Assistant

A small live e-commerce store with a customer support assistant and an admin dashboard, built and deployed from a mobile phone.

## Live Links
- Store: https://smagananda97.github.io/Ai-shop-assistant/
- Admin: https://smagananda97.github.io/Ai-shop-assistant/admin.html

## Features
- Products loaded live from a Supabase Postgres database
- Checkout that saves real orders to the database
- Support assistant that answers price, stock, delivery and returns questions using live product data
- Admin login with Supabase Auth
- Admin dashboard to view orders and mark them completed

## Tech Stack
- HTML, CSS, JavaScript
- Supabase (Postgres, Auth, Row Level Security)
- GitHub Pages for hosting

## Database
- `products`: id, name, description, price, stock
- `orders`: id, customer_name, customer_email, product_name, quantity, total, status, created_at

## Security
- Row Level Security is enabled
- Public users can read products and create orders
- Only authenticated admins can read and update orders
- Only the publishable key is used in the frontend

## Bug I Fixed
After deployment, products failed with `permission denied for table products`. The RLS policies were correct, but the `anon` role was missing table-level GRANT permissions. I fixed it by granting select on products and insert on orders to the anon role.

## Limitations
- The assistant is rule-based, not a large language model yet
- It answers one intent at a time, so combined questions only get one answer
- No payment gateway or stock deduction after ordering yet

## Next Improvements
- Connect a real AI API for the assistant
- Add PayFast or Stripe payments
- Reduce stock automatically after an order
- Add product images and a cart with multiple items
