# ZUVĒ Beauty - Shopify Theme

This is a custom Shopify Theme converted from the original Next.js application. It uses Liquid, vanilla JavaScript, and standard CSS.

## Structure

- **layout/**: `theme.liquid` - The main HTML shell.
- **templates/**: JSON templates for pages (index.json, product.json).
- **sections/**: Reusable UI components (Header, Hero, Footer, etc.).
- **snippets/**: Small reusable bits (Icons, Product Cards).
- **assets/**: `theme.css` (Design System) and `theme.js` (Interactions).
- **config/**: `settings_schema.json` - Theme editor settings.

## Development

1.  **Install Shopify CLI**: `npm install -g @shopify/cli @shopify/theme`
2.  **Run Locally**: `shopify theme dev`
3.  **Deploy**: `shopify theme push`

## Design System

Colors and fonts are defined in `assets/theme.css` as CSS variables, mapped from the original Tailwind configuration.

- Primary: `--glamour-dark` (#1A1A1A)
- Accent: `--glamour-gold` (#9B7F5A)
- Background: `--glamour-beige` (#F9F5F0)
# Zuve-beauty
