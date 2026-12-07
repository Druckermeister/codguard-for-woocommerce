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

https://www.youtube.com/shorts/ciyKoMbeA28

== External Service ==

This plugin connects to the CodGuard service at https://api.codguard.com, operated by sequitur s.r.o. A CodGuard account and API credentials are required.

* Customer rating: During checkout, when a configured COD payment method is selected and a valid billing email is provided, the plugin requests a rating from https://api.codguard.com/api/customer-rating/{shop_id}/{email}. It sends the shop ID and customer billing email in the request URL, along with the shop's public API key. The email is not hashed by the plugin.
* Checkout feedback: After a rating is obtained, the plugin sends the shop ID, billing email, rating, configured threshold and resulting decision (allowed or blocked) to https://api.codguard.com/api/feedback, using the public API key. If CodGuard reports a new customer with a 404 response, the plugin uses a default rating and sends feedback for that decision.
* Order synchronization: When an order changes to a configured successful or refused status, the plugin queues the shop ID, order number, status, outcome, billing email, phone number, country, postal code and billing address for upload to https://api.codguard.com/api/orders/import, using the public and private API keys. Queued orders are scheduled for sending approximately one hour after the first qualifying status change. Orders without a billing email are skipped.

See the [CodGuard Terms and Conditions](https://www.codguard.com/terms-and-conditions/) and [Privacy Statement](https://www.codguard.com/gdpr/) for information about the service.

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

Phase 3: Order Synchronization ✅
- Automatic bundled uploads after qualifying order status changes
- Comprehensive logging

== Quick Installation ==

1. Upload to WordPress:
   Plugins → Add New → Upload Plugin
   
2. Activate Plugin

3. Configure:
   WooCommerce → CodGuard
   → Enter API credentials
   → Save Settings
   
4. Qualifying order status changes are queued for synchronization.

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

== Changelog ==

= 2.2.8 =
* Added CodGuard plugin directory logo artwork.
