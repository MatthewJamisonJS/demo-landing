# Demo Landing Page

Modern app landing page demo built with Hugo and the Omega theme, optimized for performance and SEO.

Part of Matthew Jamison's portfolio showcasing landing page design, conversion optimization, and web best practices.

## Overview

This is a professional landing page template demonstrating:
- Modern responsive web design
- Performance optimization and lazy loading
- Security hardening and CSP headers
- SEO best practices with Schema.org JSON-LD
- Accessibility with proper alt text and ARIA labels
- Fast image delivery with WebP support

## Tech Stack

- **Hugo**: Static site generator
- **Omega Theme**: Custom-optimized Hugo theme
- **Cloudflare Pages**: Hosting and CDN
- **WebP**: Modern image format with fallbacks
- **PostCSS**: CSS processing (if enabled)

## Features

### Content
- Hero slider with call-to-action sections
- Feature showcase with product galleries
- Team/career page with job listings
- Responsive testimonials section
- Contact forms and CTAs

### Performance
- Image lazy loading with IntersectionObserver fallback
- WebP image delivery with JPG fallbacks
- Quality 80 JPEG compression
- SCSS minification
- Preconnect to external resources
- Optimized font loading

### Security
- Content Security Policy (CSP) headers
- X-Frame-Options and X-Content-Type-Options
- Safe markdown rendering (unsafe=false)
- Referrer-Policy for privacy
- Permissions-Policy restrictions

### SEO
- Open Graph meta tags
- Twitter Card support
- Schema.org JSON-LD markup
- Canonical URLs
- Mobile-friendly viewport
- XML sitemap
- robots.txt

## Setup

### Prerequisites
- Hugo 0.118+ (extended version)
- Go modules enabled

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd demo-landing
```

2. Install Hugo modules:
```bash
hugo mod get -u
```

3. Build the site:
```bash
hugo
```

4. Serve locally:
```bash
hugo server -D
```

Visit `http://localhost:1313` in your browser.

### Configuration

Main configuration files:
- `config/_default/hugo.toml` - Core Hugo settings
- `config/_default/languages.toml` - i18n settings
- `config/_default/menus.en.toml` - Navigation menus
- `config/_default/module.toml` - Hugo module configuration

### Content

Add or edit content in the `content/english/` directory. Page templates are located in `themes/omega/layouts/`.

## Security Headers

The `static/_headers` file contains security directives for Cloudflare Pages:

```
Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline' https://www.googletagmanager.com ...
X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
```

## Image Optimization

Images are automatically processed through Hugo:
- Quality: 80%
- Format: WebP with JPG fallback
- Lazy loading: Native `loading="lazy"` with IntersectionObserver polyfill
- Alt text: All images require descriptive alt attributes

## Deployment

Deploy to Cloudflare Pages:

```bash
# Build
hugo

# The /public directory is deployed
```

Configuration is ready for Cloudflare Pages with proper CSP headers and robots.txt.

## Development

### Directory Structure
```
demo-landing/
├── content/           # Markdown content files
├── static/            # Static assets (_headers, robots.txt, fonts)
├── assets/            # Source images and styles
├── themes/omega/      # Hugo theme with partials and layouts
├── config/            # Hugo configuration
└── public/            # Generated static site
```

### Theme Customization

Modify templates in `themes/omega/layouts/`:
- `partials/head.html` - SEO meta tags
- `partials/image.html` - Image processing and lazy loading
- `layouts/index.html` - Homepage layout
- `layouts/_default/` - Page templates

### Adding Images

1. Place images in `assets/images/`
2. Reference in content with relative path: `images/filename.png`
3. The image partial handles processing, WebP conversion, and lazy loading

## Performance Metrics

- Image optimization with WebP reduces file sizes by ~25-30%
- Lazy loading improves initial page load time
- Preconnect reduces third-party latency
- Quality 80 JPEG maintains visual quality while reducing size

## SEO Checklist

- [x] Canonical URLs
- [x] Open Graph tags
- [x] Twitter Card tags
- [x] Schema.org JSON-LD
- [x] Mobile-friendly design
- [x] XML sitemap
- [x] robots.txt
- [x] Proper heading hierarchy
- [x] Alt text on all images
- [x] Fast page load time

## Links

- Portfolio: [matthewjamison.dev](https://matthewjamison.dev)
- GitHub: [@MatthewJamisonJS](https://github.com/MatthewJamisonJS)
- Demo: [demo-landing-dxx.pages.dev](https://demo-landing-dxx.pages.dev)

## License

Portfolio project by Matthew Jamison. Theme based on Omega by Themefisher.
