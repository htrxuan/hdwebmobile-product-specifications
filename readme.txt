=== HDWebmobile Product Specifications ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: product specifications, spec sheet, technical specifications, product details, specifications tab
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.3
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Add a Specifications tab with label and value rows such as material, size and weight to any product, kept tidy in one table on the product page.

== Description ==

HDWebmobile Product Specifications adds a "Specifications" tab to a product's edit screen, where you list label / value rows -- "Material: 100% cotton", "Weight: 200g". A matching "Specifications" tab appears on the product page automatically whenever a product has any rows.

= What makes it different =
* **Free-form rows per product.** Type any label and value straight into the product's own tab. Unlike WooCommerce attributes, there are no global attribute terms to create first, and nothing leaks into your shop filters or variations.
* **Its own tab on the product page.** Specifications appear in a dedicated "Specifications" tab next to Description and Reviews, and only on products that have rows.
* **Nothing to set up.** No settings screen to configure and no new database table -- rows are stored with the product and go wherever the product goes.
* **Free, with every feature included.** There is no paid tier or upgrade.

= Technical & Security Highlights =
* **Saved with the product.** Specifications are saved through WooCommerce's product save, and only by users allowed to edit that product.
* **Plain, escaped text.** Labels and values are cleaned on save and escaped on display. There is no HTML field.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Key Features =
* Any number of label/value specification rows per product
* A native "Specifications" tab on the product page, next to Description and Reviews
* Nothing to configure store-wide -- specifications live entirely on each product
* No new database table

= Scope & Limitations =
* Plain label/value pairs only -- no nested groups or multi-column tables
* No specification templates shared across multiple products in this version
* No import/export of specifications

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-product-specifications/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-product-specifications/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-product-specifications` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Edit any product and use its new "Specifications" tab.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
It does not change the Cart or Checkout, so it works with either.

= Will it work with my theme? =
The specifications appear in a tab on the product page, through WooCommerce's standard product tabs.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Add specifications to a product =
Edit a product, find the "Specifications" tab in the Product data panel, and add label/value rows.

= 2. Customers see it automatically =
A "Specifications" tab appears on the product page next to Description and Reviews, listing your rows.

== Screenshots ==

1. The Specifications tab on a product's edit screen.
2. The resulting Specifications tab on the product page.

== Changelog ==

= 1.0.3 =
* New: an optional "Look up on WordPress.org" button on the WooCommerce > HDWebmobile page. When an administrator turns it on, newly released HDWebmobile plugins can be installed from that page. It is off by default; see External services in this readme.

= 1.0.2 =
* Improved: on the WooCommerce > HDWebmobile page, other HDWebmobile plugins that are on WordPress.org open WordPress's own plugin details window, where they can be installed. Plugins that are installed but inactive can be activated from their card.

= 1.0.1 =
* Declares compatibility with the WooCommerce Cart and Checkout blocks.
* The WooCommerce > HDWebmobile page is now a card grid with one card per plugin; each card opens its own view, and the page's styles and scripts load only on that page.

= 1.0.0 =
* Initial release: per-product specifications table, saved only through WooCommerce's own product-data mechanism with an explicit per-product capability check.
