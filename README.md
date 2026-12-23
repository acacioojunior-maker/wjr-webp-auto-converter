# WJR WebP Auto Converter

**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

A WordPress plugin that converts JPG and PNG uploads to WebP and applies the right size, weight and quality for where each image will be used. When an image does not meet the store's standard, the upload is refused with a clear message explaining what to fix.

It was built for WooCommerce stores whose product photos are uploaded by people without design training, and where speed and a consistent catalog matter.

## Features

- **Automatic conversion** of JPG and PNG uploads to WebP
- **Context-aware rules** for products, logos and general images
- **Upload weight limit** of 1 MB by default
- **Square product photos**: other proportions are refused, with a 2% tolerance
- **Decompression bomb protection**: images above 25 megapixels are refused by reading only the file header, before the image is loaded into memory
- **EXIF orientation fix** for photos that would appear sideways
- **Original file handling**: delete it, or move it to a protected backup folder
- **Dashboard notice** when the server cannot generate WebP
- **Updates from the WordPress dashboard**, through GitHub Releases

The plugin does not crop images, remove backgrounds or change colors.

## Rules by context

| Context | When it applies | Maximum size | Target weight | Quality |
|---|---|---|---|---|
| Product | Upload made from a product's edit screen | 2 MP (about 1400×1400 px), square | 350 KB | 90 to 80 |
| Logo | File name contains `logo`, `marca`, `brand`, `icon`, `avatar`, `favicon` or `identidade` | 800 px on the longest side | 120 KB | 90 to 82 |
| Default | Every other image | 1200 px on the longest side | 200 KB | 90 to 60 |

## How it works

1. **Check:** before the upload is accepted, the plugin checks its weight, resolution and, for products, its proportion.
2. **Resize:** the image is rotated if needed and reduced to the maximum size for its context.
3. **Compress:** quality is lowered step by step until the target weight or the minimum quality is reached. If the file is still too heavy, its dimensions are reduced gradually, down to a minimum width.
4. **Replace:** the WebP file takes the place of the original in the media library.

If the conversion fails, the original file is kept.

## Requirements

- WordPress 5.8 or later
- PHP 7.4 or later, with the GD extension and WebP support
- WooCommerce is optional and only needed for the product rules

Messages shown to users are in Brazilian Portuguese.

## Installation

1. Download the source code ZIP from the [latest release](https://github.com/acacioojunior-maker/wjr-webp-auto-converter/releases/latest).
2. In WordPress, go to **Plugins → Add New → Upload Plugin**, then install and activate it.

No setup is needed. New uploads are processed from then on; existing images are not changed.

> By default, the original file is **deleted** after conversion. To keep a copy, set `WJR_WEBP_DELETE_ORIGINAL` to `false`.

## Configuration

To change the defaults, define any of these constants in `wp-config.php`, before the line that loads `wp-settings.php`:

| Constant | Default | Description |
|---|---|---|
| `WJR_WEBP_MAX_UPLOAD_MB` | `1` | Maximum upload weight, in MB |
| `WJR_WEBP_MAX_MEGAPIXELS_BOMB` | `25` | Maximum resolution accepted, in megapixels |
| `WJR_WEBP_SQUARE_TOLERANCE` | `0.02` | Tolerance for square photos (2%) |
| `WJR_WEBP_START_QUALITY` | `90` | Initial quality |
| `WJR_WEBP_PRODUCT_MAX_MP` | `2.0` | Maximum product resolution, in megapixels |
| `WJR_WEBP_PRODUCT_MAX_KB` | `350` | Target product weight, in KB |
| `WJR_WEBP_PRODUCT_MIN_QUALITY` | `80` | Minimum product quality |
| `WJR_WEBP_DEFAULT_MAX_KB` | `200` | Target weight for general images, in KB |
| `WJR_WEBP_DEFAULT_MIN_QUALITY` | `60` | Minimum quality for general images |
| `WJR_WEBP_DELETE_ORIGINAL` | `true` | `false` moves the original to `wp-content/wjr-originais-backup/` |

```php
define( 'WJR_WEBP_MAX_UPLOAD_MB', 2 );
define( 'WJR_WEBP_DELETE_ORIGINAL', false );
```

Up to version 1.5.1, these constants used the `WRJ_WEBP_` prefix. The old names still work, and an existing `wrj-originais-backup` folder is still used.

## Limitations

- Bulk imports (CSV or API) may not tell WordPress which product an image belongs to. In that case, the default rules apply.
- The backup folder is protected by an `.htaccess` file, which only works on Apache-compatible servers. On Nginx, block access to it in the server configuration.

## Changelog

See [readme.txt](readme.txt) (in Portuguese).

## License

[GPL-2.0-or-later](LICENSE). Updates use [Plugin Update Checker](https://github.com/YahnisElsts/plugin-update-checker).
