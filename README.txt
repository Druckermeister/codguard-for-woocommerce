=== CodGuard ===
Contributors: codguard
Tags: woocommerce, payment, cod, cash on delivery, fraud prevention
Requires at least: 5.0
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 2.2.8
License: GPL v2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Integrates with CodGuard API to manage cash-on-delivery payments based on customer ratings and synchronize order data automatically.

== Description ==

CodGuard for WooCommerce helps you manage COD (Cash on Delivery) orders by checking customer ratings and automatically syncing order data with the CodGuard platform.

== What's Included ==

Phase 1: Admin Panel & Configuration ✅
- API credentials management
- Order status mapping
- Payment method selection
- Rating tolerance settings

Phase 2: Customer Rating Check ✅
- Silent rating verification at checkout
- Automatic COD blocking for low-rated customers
- Seamless integration with standard checkout
- No popups or modals - works invisibly
- Fail-open fallback for API errors

Phase 3: Daily Order Upload ✅
- Automated sync at 02:00 daily
- Manual sync button
- Sync status dashboard
- Comprehensive logging

== Quick Installation ==

1. Upload to WordPress:
   Plugins → Add New → Upload Plugin
   
2. Activate Plugin

3. Configure:
   WooCommerce → CodGuard
   → Enter API credentials
   → Save Settings
   
4. Done! Sync auto-scheduled.

== Requirements ==

- WordPress 5.0+
- WooCommerce 4.0+
- PHP 7.4+
- CodGuard API credentials

== Support ==

Email: info@codguard.com
API Docs: https://codguard.com/docs

== Files ==

7 PHP files (fully functional)
2 CSS/JS files (admin interface)
README.txt (this file)
