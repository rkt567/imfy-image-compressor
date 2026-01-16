# Imfy Image Compressor

**Automatically resize, compress, and convert images to WebP. SEO-friendly with responsive picture tags.**

Imfy Image Compressor is a lightweight, powerful WordPress plugin inspired by premium solutions but designed for performance and simplicity. It helps you optimize your images for Google Discover and improve Core Web Vitals.

## Key Features

- 🚀 **Smart Resizing**: Automatically limits image width to 1400px (Google Discover Recommended).
- 📦 **Compression**: Reduces file size significantly without visible quality loss.
- 🖼️ **WebP Generation**: Creates next-gen WebP formats alongside original images.
- 🌐 **Frontend Serving**: Automatically replaces `<img>` with seo-friendly `<picture>` tags.
- 📱 **Mobile Optimized**: Serves responsive WebP images (`srcset`) ensuring fast loading on mobile devices.
- 🔍 **SEO Automation**: Automatically renames uploaded files to `post-title.jpg` and sets Alt Text to the post title.
- ⚡ **AMP Compatible**: Successfully serves WebP images on AMP pages using direct replacement logic.
- 🔄 **LiteSpeed Safe**: Includes compatibility mode for users with LiteSpeed Cache.

## Installation

1.  Download the latest `.zip` file from the [Releases](https://github.com/rkt567/imfy-image-compressor/releases) section (or clone this repo).
2.  Go to your WordPress Admin -> **Plugins** -> **Add New**.
3.  Click **Upload Plugin** and select the zip file.
4.  Activate the plugin.
5.  Go to **Settings** -> **Imfy Compressor** to configure your preferences.

## Requirements

-   WordPress 5.8+
-   PHP 7.4+

## Frequently Asked Questions

### Does it delete my original images?
No, it optimizes them in place. The WebP version is created alongside in the same directory.

### Is it compatible with LiteSpeed?
Yes! Just uncheck "Serve WebP" in the settings if you prefer LiteSpeed to handle the display logic.

### Is it AMP safe?
Yes. The plugin detects AMP pages and switches to a direct source replacement method to ensure valid AMP HTML (`<amp-img>`).

## Changelog

**3.3.0**
*   Added AMP WebP Support (Direct Replacement).
*   Refactored for WordPress Repository Code Standards.

**3.2.0**
*   Refactored for commercial release structure.
*   Added AMP compatibility.
*   Added Settings View separation.

**3.0.0**
*   Added Frontend WebP Serving.
*   Added Responsive Srcset support.

**2.0.0**
*   Added WebP generation.
*   Added SEO Renaming.

**1.0.0**
*   Initial release.
