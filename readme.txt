=== Imfy Image Compressor ===
Contributors: rkt567
Tags: image, compression, webp, resize, seo, google discover
Requires at least: 5.8
Tested up to: 6.7
Requires PHP: 7.4
Stable tag: 3.3.1
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Automatically resize, compress, and convert images to WebP. SEO-friendly with responsive picture tags.

== Description ==

**Imfy Image Compressor** is a lightweight, powerful tool inspired by premium plugins but designed for performance and simplicity. It helps you optimize your images for Google Discover and improve Core Web Vitals.

### Key Features
*   **Smart Resizing**: Automatically limits image width to 1400px (Google Discover Recommended).
*   **Compression**: Redues file size significantly without visible quality loss.
*   **WebP Generation**: Creates next-gen WebP formats alongside original images.
*   **Frontend Serving**: Automatically replaces `<img>` with seo-friendly `<picture>` tags.
*   **Mobile Optimized**: Serves responsive WebP images (srcset) ensuring fast loading on mobile devices.
*   **SEO Automation**: Automatically renames uploaded files to `post-title.jpg` and sets Alt Text to the post title.
*   **AMP Compatible**: Successfully serves WebP images on AMP pages using direct replacement logic.
*   **LiteSpeed Safe**: Includes compatibility mode for users with LiteSpeed Cache.

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/imfy-compressor` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress.
3. Use the Settings->Imfy Compressor screen to configure.

== Frequently Asked Questions ==

= Does it delete my original images? =
No, it optimizes them in place. The WebP version is created alongside.

= Is it compatible with LiteSpeed? =
Yes! Just uncheck "Serve WebP" if you prefer LiteSpeed to handle the display logic.

== Changelog ==

= 3.3.1 =
*   Added auto-detection for Jetpack CDN (Photon).
*   Frontend replacement is disabled if Jetpack CDN is active to avoid conflicts.

= 3.3.0 =
*   Added AMP WebP Support (Direct Replacement).
*   Refactored for WordPress Repository Code Standards.

= 3.2.0 =
*   Refactored for commercial release structure.
*   Added AMP compatibility.
*   Added Settings View separation.

= 3.0.0 =
*   Added Frontend WebP Serving.
*   Added Responsive Srcset support.

= 2.0.0 =
*   Added WebP generation.
*   Added SEO Renaming.

= 1.0.0 =
*   Initial release.
