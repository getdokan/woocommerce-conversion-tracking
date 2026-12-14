=== Conversion Tracking, Meta Pixel, GA4 & Google Ads for WooCommerce ===
Contributors: tareq1988, wedevs
Tags: conversion tracking, facebook pixel, ga4, google ads, tracking
Donate link: https://tareq.co/donate/
Requires at least: 6.6
Tested up to: 7.2
Requires PHP: 7.4
WC requires at least: 8.5.0
WC tested up to: 11.3
Stable tag: 3.0.0
License: GPLv2
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Conversion tracking for WooCommerce: send purchases to Meta Pixel, GA4, Google Ads and X. Counts each purchase once and respects cookie choices.

== Description ==

= Track every WooCommerce sale in Meta Pixel, GA4, Google Ads and X, and count each purchase once. Built by weDevs, a trusted name in WordPress for over 13 years. =

Want to know which ad brought you the sale? Conversion Tracking for WooCommerce adds the tracking pixels and tags of your ad and analytics platforms to your store and sends them what shoppers do: product views, add to cart, checkout, sign-ups and purchases. WooCommerce conversion tracking takes one screen: connect Meta Pixel (Facebook and Instagram ads), Google Analytics 4, Google Ads and X under WooCommerce > Conversion Tracking. You don't edit your theme or paste code, and each purchase is counted only once. It gives you ecommerce tracking from the first product view to the final purchase.

If you spend money on ads, accurate purchase tracking shows what works, so you can put your budget where it pays back.

[youtube https://www.youtube.com/watch?v=rGQpP7-QALM]

= Why store owners use Conversion Tracking for WooCommerce =

* **Each purchase counted once.** A purchase is sent once per order to each platform, even if the shopper reloads the thank-you page. Failed and cancelled orders are skipped.
* **Classic and block checkout.** Events work the same on both.
* **Respects cookie choices.** Turn on "Respect cookie choices" and tags wait for the visitor's consent: Google Consent Mode v2 for Google, the WP Consent API for the other platforms.
* **Customer data stays out of the page.** Matching data is hashed before it's sent to the platform, and the order key is removed from every address sent.
* **See that it works.** The dashboard and the Activity log show the last 24 hours of purchases and whether each platform received them.
* **Free to start.** Meta, Google Analytics 4, Google Ads, X and custom scripts are all in the free plugin.

= New in version 3.0 =

* **A new, simpler admin.** Each platform has its own page, with a check for your ID and the most useful events already switched on.
* **Setup wizard.** New stores are guided through connecting their first platform.
* **Tracking Doctor.** Checks your store for common setup problems.
* **Dashboard and Activity log.** See the last 24 hours of purchases and what each platform received.
* **Cookie choices support.** Google Consent Mode v2 and the WP Consent API.
* **More free events.** Meta now includes View product and Search, and Google Analytics 4 includes Search and Sign up.
* **Automatic upgrade.** Your pixels and settings from version 2 carry over.

= Track your ads and analytics from one place =

#### Meta Pixel: Facebook and Instagram ad tracking

Use the Meta Pixel (also known as the Facebook pixel) to measure and improve your Meta ads. Paste your Pixel ID and the plugin loads the tracking pixel and sends the events you choose.

* View product, Add to cart, Start checkout and Purchase are on by default. Search and Sign up are available and off by default.
* Add to cart tracking covers classic buttons, quick adds on the shop page and block buttons.
* Choose whether to send the product ID or the SKU.
* For logged-in shoppers and on the order confirmation page, matching data is hashed before it's sent to the platform.

#### Google Analytics 4 and Google Ads: GA4 ecommerce events and purchase conversions

Connect Google Analytics 4 and Google Ads on one page.

* GA4 ecommerce events: view_item, add_to_cart, begin_checkout and purchase are on by default. search and sign_up are available and off by default.
* Google Ads conversion tracking for purchases, with your conversion ID and label.
* For Google Ads, choose the order value sent: items only, items and shipping, or items, tax and shipping. Google Analytics 4 always sends the item total, with tax and shipping as separate fields.

#### X Pixel: X ad tracking

Measure your X ads with the X Pixel, the conversion pixel for X ads. It sends page views and purchases, with product details, the order number, value and currency.

#### Custom script: any other platform

Paste the tag of any other platform and choose where it runs: the thank-you page, every page header or after sign-up. Placeholders fill in the order number, total, currency and more. Thank-you page tracking runs once per order, even if the page reloads.

= See that your tracking works =

Tracking that quietly breaks costs you data. Conversion Tracking for WooCommerce shows you what was sent.

* **Dashboard.** The last 24 hours of purchases and whether each platform received them, with a badge for purchases that were not confirmed.
* **Activity log.** One line for each order and platform, with the reason when something wasn't sent.
* **Tracking Doctor.** Finds common setup problems, such as another plugin already sending the same purchases or a wrongly formatted ID.
* **Settings backup.** Download your settings as a file.

= Privacy and cookie choices =

* Turn on "Respect cookie choices" so tags wait for consent. Google gets Consent Mode v2 signals, and the other platforms read consent through the WP Consent API.
* If your consent plugin already sends Google's consent signals, the plugin leaves Google's consent to it.
* Customer data is hashed before it's sent, and the order key is removed from every address sent to a platform.
* In WordPress, go to Settings > Privacy > Policy Guide for suggested text that names the platforms your store can send data to.

= Supported Integrations =

* **Meta:** the Meta Pixel for Facebook and Instagram ads
* **Google Analytics 4:** product views, add to cart, checkout and purchases
* **Google Ads:** purchase conversions for your campaigns
* **X:** the X Pixel for X ads
* **Custom script:** paste a tag for any other platform and choose where it runs (thank-you page, every page header or after sign-up), with placeholders for the order number, total, currency and more

Setup guides for every platform are in the [documentation](https://storepulse.co/plugins/conversion-tracking-for-woocommerce/docs/).

= Pro: more platforms and more control =

[Conversion Tracking for WooCommerce Pro](https://woocommerce.com/products/woocommerce-conversion-tracking-pro/) works alongside the free plugin and adds:

* **Microsoft Advertising (Bing Ads):** the UET tag for Microsoft ads, with page views, add to cart, checkout and purchases
* **Multiple Meta pixels,** each with its own events
* **Meta catalog feed:** a product feed for Meta catalogs that matches the product IDs your pixel sends
* **Extra events:** View category and Add to wishlist on Meta, Registration on Google Ads and X, and Add to cart and Start checkout on X
* **Richer matching:** Google Ads Enhanced conversions and custom parameters on Meta events
* **Role access:** choose which roles can manage tracking

Pro is sold on WooCommerce.com. Pro needs version 3.0 or newer to work with this version of the free plugin.

= Who is it for? =

* **Store owners** who run Meta, Google or X ads and want to see which ads lead to sales.
* **Marketing teams** who need clean purchase and funnel events in GA4 and their ad platforms.
* **Agencies** who set up tracking on client stores and want one plugin with a built-in checker.

= Built by weDevs =

Conversion Tracking for WooCommerce is built and maintained by [weDevs](https://wedevs.com/), the team behind Dokan and other WordPress and WooCommerce products.

= Helpful links =

* [Plugin website](https://storepulse.co/plugins/conversion-tracking-for-woocommerce/)
* [Documentation](https://storepulse.co/plugins/conversion-tracking-for-woocommerce/docs/)
* [Pro on WooCommerce.com](https://woocommerce.com/products/woocommerce-conversion-tracking-pro/)
* [Support forum](https://wordpress.org/support/plugin/woocommerce-conversion-tracking/)
* [Contact us](https://storepulse.co/contact/)
* [GitHub](https://github.com/getdokan/woocommerce-conversion-tracking)

= Contribute =

Report bugs and send pull requests on [GitHub](https://github.com/getdokan/woocommerce-conversion-tracking).

= Author =

[Tareq Hasan](https://tareq.co)

== External services ==

The plugin connects to a third-party advertising or analytics service only after you turn on that platform and enter its ID. Nothing is sent to these services from the admin. When "Respect cookie choices" is on, a platform's tag waits for the visitor's consent before it loads.

= Meta Pixel =

Used to measure and optimise Meta (Facebook and Instagram) ads. When Meta is connected, the plugin loads the Meta Pixel script from connect.facebook.net on your store's pages and sends events to Meta at www.facebook.com. Meta receives the page address and referrer, with the order key removed, and the events you turn on: page views, product views, add to cart, checkout and purchases, with product IDs, names, categories, prices and quantities, the order number, value and currency, and an event ID. For logged-in shoppers and on the order confirmation page, matching data (email address, phone number, name, city, state, postcode and customer ID) is hashed before it's sent to the platform. Meta sets its own cookies and receives the visitor's IP address and browser details as part of the request.

Meta is provided by Meta Platforms, Inc.: [Business Tools Terms](https://www.facebook.com/legal/terms/businesstools), [Privacy Policy](https://www.facebook.com/privacy/policy/).

= Google Analytics 4 and Google Ads =

Used to measure store activity (Analytics) and count ad conversions (Ads). When Google is connected with a Measurement ID or an Ads conversion ID, the plugin loads Google's gtag.js from www.googletagmanager.com on your store's pages. Google Analytics receives the page address and referrer, with the order key removed, and the events you turn on: product views, add to cart, begin checkout, search and purchases. Event data contains product IDs, names, categories, prices, quantities, coupon codes, the order number, totals, tax, shipping and currency. Google Ads receives the purchase conversion with the order number, value and currency. No customer names, email addresses, phone numbers or addresses are sent by the free plugin. Google sets its own cookies and receives the visitor's IP address and browser details as part of the request.

Google Analytics and Google Ads are provided by Google LLC: [Google Analytics Terms of Service](https://marketingplatform.google.com/about/analytics/terms/us/), [Google Terms of Service](https://policies.google.com/terms), [Privacy Policy](https://policies.google.com/privacy).

= X Pixel =

Used to measure X ads. When X is connected, the plugin loads the X Pixel script from static.ads-twitter.com on your store's pages and sends the events you turn on to X: page views, add to cart, checkout and purchases, with product IDs, quantities, the order number, value and currency. X sets its own cookies and receives the visitor's IP address and browser details as part of the request.

X is provided by X Corp.: [Terms of Service](https://x.com/en/tos), [Privacy Policy](https://x.com/en/privacy).

= Custom scripts =

A custom script runs the code you paste, so it connects to whichever service that code calls, under that service's terms. Customer details (customer ID, email address and name) are filled into a script's placeholders only when you turn on "Include customer details in scripts", and only on a verified order confirmation page.

= Appsero (usage data and deactivation feedback) =

The plugin uses the [Appsero](https://appsero.com) SDK. It sends nothing until you act on it:

* **Usage data:** an admin notice asks whether you want to share usage data. If you click "Allow", the plugin sends a weekly report to api.appsero.com: the site address and name, the administrator's email address and name, the server's IP address (looked up through icanhazip.com), server, PHP and WordPress versions, the active theme, user counts, plugin counts and the plugin version. If you click "No thanks", only that choice is sent.
* **Deactivation feedback:** when you deactivate the plugin, a form asks why. "Skip & Deactivate" deactivates the plugin at once and sends nothing. "Submit & Deactivate" sends your answer together with the usage report above.

Appsero is provided by Appsero: [Privacy Policy](https://appsero.com/privacy-policy/). See also the weDevs [privacy policy](https://wedevs.com/privacy-policy/).

== Installation ==

1. In your WordPress admin, go to Plugins > Add New, search for "Conversion Tracking for WooCommerce", then install and activate it. Or upload the plugin zip from Plugins > Add New > Upload Plugin.
2. Go to WooCommerce > Conversion Tracking.
3. Connect each platform you use with its ID. The help next to each platform shows where to find it.
4. Place a test order and check the Activity log.

= Minimum Requirements =

* WordPress 6.6
* WooCommerce 8.5
* PHP 7.4

To use Pro, keep the free plugin active, install Conversion Tracking for WooCommerce Pro from your WooCommerce.com account and activate it. The Pro features appear on the same screens.

== Frequently Asked Questions ==

= Will a purchase be counted twice if the shopper reloads the thank-you page? =

No. Each purchase is sent once per order to each platform. Failed and cancelled orders are never sent. Orders waiting for payment (pending, on hold) are sent on the thank-you page. In rare cases, such as a reload within the first seconds or a blocked connection, a purchase can still be sent twice. Tracking Doctor reports this.

= Which events does the free plugin send to Meta Pixel? =

View product, Add to cart, Start checkout and Purchase are on by default. Search and Sign up can be switched on. These are the standard Facebook pixel events for a store. View category and Add to wishlist are in Pro.

= Does it support GA4 ecommerce events? =

Yes. Google Analytics 4 receives the standard ecommerce events (the GA4 version of enhanced ecommerce): view_item, add_to_cart, begin_checkout and purchase, and you can switch on search and sign_up. It sends product details, the order number, totals, tax, shipping and currency.

= Does it support Google Ads conversion tracking for WooCommerce? =

Yes. Add your Google Ads conversion ID and label, and the plugin sends the purchase conversion with the order number, value and currency. Enhanced conversions and the Registration conversion are in Pro.

= What order value is sent with a purchase? =

For Meta, Google Ads, X and Microsoft you choose: items only, items and shipping, or items, tax and shipping (the order total). New stores start with items only; stores updating from 2.x keep the order total. Items are the line items after discounts plus any fees (a negative fee lowers the value). Google Analytics always sends the line items after discounts, without fees, with tax and shipping as separate fields. With prices entered including tax, WooCommerce stores items without their tax, so "items only" is the price without tax. The value is always in the order's currency. Developers can change it with the `wcct_event_value` filter.

= Does it work with the block checkout? =

Yes. Events work the same on the classic and the block checkout.

= Does it work with cookie consent plugins? =

Yes. Turn on "Respect cookie choices" and tags wait for the visitor's consent. Google gets Consent Mode v2 signals; the other platforms read consent through the WP Consent API, which most consent plugins support. If your consent plugin already sends Google's consent signals (for example Complianz with consent mode, CookieYes connected to its web app, Cookiebot or Site Kit), the plugin leaves Google's consent to it and sets no defaults of its own.

= What is Tracking Doctor? =

Tracking Doctor checks your store for common setup problems, such as another plugin already sending the same purchases, a wrongly formatted ID, or cookie choices switched on without a consent plugin. It lists what it finds so you can fix it.

= How do I check that my tracking works? =

Place a test order to check your purchase tracking, then open WooCommerce > Conversion Tracking. The dashboard and the Activity log show the last 24 hours of purchases and whether each platform received them.

= Does it send events from the server (Conversions API)? =

No. In this version all events are sent from the visitor's browser. The plugin does not use the Meta Conversions API or server-side tracking.

= Can I add a platform that isn't listed? =

Yes. Use the Custom script page to paste that platform's tag and choose where it runs.

= Can I track Microsoft Advertising (Bing Ads)? =

Yes, with Pro. Microsoft Advertising is part of [Conversion Tracking for WooCommerce Pro](https://woocommerce.com/products/woocommerce-conversion-tracking-pro/).

= I'm updating from version 2. What changes? =

Your pixels and settings carry over automatically. The admin is new, so you'll find each platform on its own page. X now uses an event ID for each event, so stores that used X may see a notice asking for a one-time setup. If you use Pro, update Pro to 3.0 too, because an older Pro is paused until you do. The free plugin keeps tracking in the meantime.

= Do free gifts and BOGO items send their own Add to cart? =

No. Adding a product sends one Add to cart, valued at cart prices (the grouped product form sends one for each product picked). Items another plugin adds during that click join it: bundle items and ticked add-ons count with their price, and free gifts are left out. A free item counts as the shopper's only when it comes from an add to cart request for that product: the product form, WooCommerce's AJAX add or the Store API. Any other free item a plugin adds, on a page load, a coupon, a quantity change or another request, is a gift and sends nothing. StoreGrowth BOGO gifts never send their own. A priced item a plugin adds on its own, such as an order bump, sends its own Add to cart at its cart price.

Plugins can change this. Set `wcct_auto_added` to true in an item's cart item data to leave it out, or return false from the `wcct_track_add_to_cart` filter (cart item key, cart item, whether it was added during another add). For free products added through a plugin's own add to cart request, return true from `wcct_track_free_add_to_cart` (whether it counts, product ID, variation ID).

= Where do I buy or manage Pro? =

Pro is sold on [WooCommerce.com](https://woocommerce.com/products/woocommerce-conversion-tracking-pro/). Manage your subscription from your WooCommerce.com account.

= Can I deactivate the plugin without answering the feedback form? =

Yes. Click "Skip & Deactivate" and the plugin deactivates at once without sending anything.

= What is removed when I delete the plugin? =

Deactivating keeps everything. Deleting the plugin from the Plugins page removes its settings, logs and scheduled jobs on every site of the network. The note on each order of the platforms its purchase was sent to stays, so a reinstall never counts a purchase twice. While Conversion Tracking Pro is installed, Pro's settings and catalog feed stay until you delete Pro too. On a large multisite network, delete it with WP-CLI (`wp plugin uninstall woocommerce-conversion-tracking`) so the cleanup isn't cut short by a web request time limit.

= Is there text for my privacy policy? =

Yes. Go to Settings > Privacy > Policy Guide in WordPress for suggested text that names the platforms your store can send data to.

= How can I get support? =

Ask in the [WordPress.org support forum](https://wordpress.org/support/plugin/woocommerce-conversion-tracking/), or reach our team through the [StorePulse contact page](https://storepulse.co/contact/). Both are open to free and Pro users.

== Screenshots ==

1. Dashboard: your setup progress and the platforms you can connect.
2. Meta Pixel: your Pixel ID and the events to send. Pro-only events are shown locked.
3. Google: choose Analytics, Ads or both, then add your IDs and events.
4. X Pixel: your Pixel ID and event IDs. Pro-only event IDs are shown locked.
5. Custom script: paste any tag and choose where it runs.
6. Activity log: each order and platform appear here, with the reason when something wasn't sent.
7. Tracking Doctor: finds common setup problems and says what to do.

== Changelog ==

= Version 3.0.0 (December 2026) =

- **New:** A new admin with a dashboard, a page for each platform, a guided setup for new stores, and a What's new page.
- **New:** Tracking Doctor checks your store for common setup problems.
- **New:** Dashboard and Activity log show the last 24 hours of purchases and whether each platform received them.
- **New:** "Respect cookie choices" with Google Consent Mode v2 and the WP Consent API.
- **New:** Meta Pixel View product and Search events, and Google Analytics 4 Search and Sign up events, in the free plugin.
- **New:** Choose the order value sent to each platform: items only, items and shipping, or the order total.
- **New:** Skip tracking for chosen user roles. New stores skip administrators and shop managers.
- **New:** Download a backup of your settings.
- **Update:** Settings from version 2 are upgraded automatically. X now uses an event ID for each event, so X may need a one-time setup.
- **Update:** Pro must be version 3.0 or newer. An older Pro is paused until it is updated, and the free plugin keeps tracking.
- **Update:** The Perfect Audience upsell and the greyed-out Pro checkboxes are gone from the free plugin.
- **Update:** Requires WordPress 6.6, WooCommerce 8.5 and PHP 7.4.

= Version 2.1.6 (06 Oct, 2026) =

- **New:** Google Analytics 4 integration with view item, add to cart, begin checkout and purchase events
- **Fix:** Deferred plugin class and translation loading to avoid early textdomain notices
- **Update:** Improved data handling on the order received page
- **Update:** WordPress 7.1.2 and WooCommerce 11.1.2 compatibility

Earlier versions are listed in changelog.txt in the plugin folder.

== Upgrade Notice ==

= 3.0.0 =
New admin, Tracking Doctor and cookie choices support. Your settings upgrade automatically, and X needs a one-time setup. If you use Pro, update Pro to 3.0 too: an older Pro is paused until you do.
