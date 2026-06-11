# Order Plate Form Plugin

WordPress plugin for custom French license plate orders with WooCommerce and Stripe Checkout integration.

## Features

- Shortcode: `[plate_order_form]`
- French order form (civilité, contact, plate text, delivery, montage, région)
- WooCommerce order creation with fee line items (Livraison, Montage)
- Stripe Checkout redirect (test mode or WooCommerce Stripe live keys)
- Admin settings: delivery fee, montage fee, Stripe configuration

## Requirements

- WordPress
- WooCommerce
- WooCommerce Stripe Payment Gateway (for live payments)

## Installation

1. Upload the `custom-plate-order-form` folder to `wp-content/plugins/`
2. Activate the plugin in WordPress admin
3. Configure settings under **Order Plate → Order Plate Settings**
4. Add `[plate_order_form]` to a page

## Author

Shohag Rana
