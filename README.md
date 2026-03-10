# wp-timelocked-link
WP Time-Locked Links allows you to create secure, time-limited access links to your WordPress pages. Perfect for: Limited-time promotions, Private content sharing, Tracking marketing campaigns, Secure document access


=== WP Time-Locked Links ===
Contributors: Sudhanshu Verma
Tags: access control, time-locked, expiring links, analytics, tracking
Requires at least: 5.0
Tested up to: 6.4
Requires PHP: 7.4
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Create expiring, trackable access links to WordPress pages with detailed analytics.

== Description ==

WP Time-Locked Links allows you to create secure, time-limited access links to your WordPress pages. Perfect for:

* Limited-time promotions
* Private content sharing
* Tracking marketing campaigns
* Secure document access

= Features =

* **Time-Locked Access**: Create links that expire after a specified time
* **Click Tracking**: Monitor who accesses your links
* **Geolocation**: Track visitor locations (city, region, country)
* **Browser Detection**: See which browsers visitors use
* **Enable/Disable Links**: Instantly toggle link availability
* **Secure Tokens**: HMAC-SHA256 signed tokens for security
* **Cookie-Based Access**: Secure, httponly cookies for session management
* **Clean Admin Interface**: Native WordPress admin styling

= Shortcode =

Protect specific content on your pages:

`[wtl_protected id="PAGE_ID"]
Your protected content here
[/wtl_protected]`

The content will only be visible to users who accessed the page through a valid time-locked link.

== Installation ==

1. Upload the `wp-time-locked-links` folder to `/wp-content/plugins/`
2. Activate the plugin through the 'Plugins' menu in WordPress
3. Navigate to "Time-Locked Links" in the admin menu
4. Create your first time-locked link!

== Frequently Asked Questions ==

= How do I protect content on my page? =

Use the shortcode `[wtl_protected id="123"]Protected content[/wtl_protected]` where 123 is your page ID. Users must access the page through a valid time-locked link to see the content.

= What happens when a link expires? =

Users will see an "Access Denied" message when trying to use an expired link. The link cannot be used again.

= Can I disable a link before it expires? =

Yes! You can toggle links on/off from the "All Links" page without waiting for expiration.

= Is geolocation accurate? =

Geolocation is provided by ip-api.com and is generally accurate to the city level. It may be less accurate for mobile users or those using VPNs.

== Changelog ==

= 1.0.0 =
* Initial release
* Time-locked link generation
* Click tracking with geolocation
* Admin interface for managing links
* Analytics dashboard
* Shortcode for content protection

== Upgrade Notice ==

= 1.0.0 =
Initial release of WP Time-Locked Links.
