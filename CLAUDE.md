# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static HTML website for a Muslim hospital, built with Bootstrap 3, jQuery, and PHP for server-side form handling. There is no build system — files are served directly.

## Architecture

- **HTML pages** (`*.html` at root) — each page is self-contained, linking CSS/JS via relative paths
- **`css/`** — third-party and custom stylesheets; `style.css` and `responsive.css` are the custom ones
- **`js/`** — third-party plugins + `custom.js` (site-specific JS logic) and `validation.js`
- **`inc/`** — PHP backend: `appointment.php` and `sendmail.php` handle form submissions via PHPMailer (SMTP credentials are hardcoded — replace before deploying)
- **`assets/revolution/`** — Slider Revolution plugin assets (CSS, JS, PHP social feed connectors)
- **`images/`** — organized by content type (blog, gallery, team, slider, shop, etc.)
- **`fonts/`** — icon fonts (Flaticon, Font Awesome, Glyphicons, IcoMoon)

## Key Customization Points

- **SMTP config**: `inc/appointment.php` and `inc/sendmail.php` contain hardcoded credentials (`themeforest@ismail-hossain.me`) — update before any real deployment
- **Site styles**: edit `css/style.css` and `css/responsive.css`; do not edit minified third-party CSS
- **Site behavior**: edit `js/custom.js`; Revolution Slider is initialized there with layout/parallax config
- **Google Maps**: `js/default-map.js` and `js/gmap.js` — map embed configuration lives here

## Deployment

No build step. Deploy the entire directory to a PHP-capable web host. The PHP mailer files (`inc/`) require PHP on the server; the HTML/CSS/JS works as pure static otherwise.
