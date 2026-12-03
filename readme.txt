=== HDWebmobile Product Specifications ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: woocommerce, product specifications, product spec sheet, product details, specifications tab
Requires at least: 6.9
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Add a Specifications tab with label / value rows (material, size, weight...) to any WooCommerce product.

== Description ==

HDWebmobile Product Specifications adds a "Specifications" tab to a product's edit screen, where you list label / value rows -- "Material: 100% cotton", "Weight: 200g". A matching "Specifications" tab appears on the product page automatically whenever a product has any rows.

= What makes it different =
* **Free-form rows per product.** Type any label and value straight into the product's own tab. Unlike WooCommerce attributes, there are no global attribute terms to create first, and nothing leaks into your shop filters or variations.
* **Its own tab on the product page.** Specifications appear in a dedicated "Specifications" tab next to Description and Reviews, and only on products that have rows.
* **Nothing to set up.** No settings screen to configure and no new database table -- rows are stored with the product and go wherever the product goes.
* **Free, with every feature included.** There is no paid tier or upgrade.

= Security by design =
* **Specifications are saved only through WooCommerce's own product-data-panel mechanism** (`woocommerce_process_product_meta`), which only runs from inside WordPress's own post-save flow for the exact product being edited -- already gated by WordPress core's `current_user_can('edit_post', $post_id)`.
* **The save method checks it again anyway.** `HDPS_Repository::save_specs()` independently verifies `current_user_can('edit_product', $product_id)` for the specific product id it's given, so it refuses to write specs for a product the caller can't edit, whatever calls it.
* **Every value is plain, escaped text.** Labels and values are sanitised on save and escaped again on display; there is no rich-text or HTML field.

= Key Features =
* Any number of label/value specification rows per product
* A native "Specifications" tab on the product page, next to Description and Reviews
* Nothing to configure store-wide -- specifications live entirely on each product
* No new database table

= Limitations (please read before installing) =
* Plain label/value pairs only -- no nested groups or multi-column tables
* No specification templates shared across multiple products in this version
* No import/export of specifications

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-product-specifications/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-product-specifications/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum. To find out quickly when an update breaks your checkout, there is also [Store Guardian](https://hdwebmobile.com/plugins/hdwebmobile-store-guardian/), a paid plugin that places a test order every hour.

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-product-specifications` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Edit any product and use its new "Specifications" tab.

== How to Use ==

= 1. Add specifications to a product =
Edit a product, find the "Specifications" tab in the Product data panel, and add label/value rows.

= 2. Customers see it automatically =
A "Specifications" tab appears on the product page next to Description and Reviews, listing your rows.

== Screenshots ==

1. The Specifications tab on a product's edit screen.
2. The resulting Specifications tab on the product page.

== Changelog ==

= 1.0.0 =
* Initial release: per-product specifications table, saved only through WooCommerce's own product-data mechanism with an explicit per-product capability check.
