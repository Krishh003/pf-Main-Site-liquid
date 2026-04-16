# Pristine Forests - Shopify Theme

This repository contains the source code for the **Pristine Forests** Shopify theme. Built on a modern Shopify 2.0 architecture (based on the Dawn framework), it features extensive customizations tailored for a premium brand experience, including high-performance sliders, custom product layouts, and integrated marketing tools.

---

## 📂 Directory Structure

### `layout/`
Contains the base wrappers for the site.
- **`theme.liquid`**: The primary layout file. It manages the `<head>` (SEO, GTM, CSS/JS links) and the main structure (Header, Main Content, Footer).
- **`password.liquid`**: The layout for the store's "Coming Soon" or password-protected page.

### `templates/`
JSON-based templates that define the structure of specific pages.
- **`index.json`**: The homepage configuration.
- **`product.json`**: The default product page layout.
- **`collection.json`**: The default collection/category grid.
- **Specialized Templates**: Includes `page.about.json`, `page.contact.json`, and `page.faqs.json`.

### `sections/`
Modular, customizable components that can be added/moved via the Shopify Theme Editor.
- **Core Dawn Sections**: `image-banner.liquid`, `featured-collection.liquid`, `rich-text.liquid`.
- **Custom Brand Sections**: 
  - `brand-pillars.liquid`: Highlights key brand values.
  - `category-slider.liquid`: A sleek slider for browsing collections.
  - `testimonial-slider.liquid`: Displays customer reviews using Slick Slider.
  - `ingredients.liquid`: Showcases product ingredient details.
  - `logo-slider.liquid`: Displays partner or certification logos.

### `snippets/`
Small, reusable Liquid fragments rendered within sections.
- **`card-product.liquid`**: The logic for product grid items.
- **`price.liquid`**: Centralized price rendering logic.
- **`swatch.liquid`**: Logic for product variant swatches.

### `assets/`
The theme's toolbox of styles, scripts, and static images.
- **Styles**: `base.css` (primary styles) and `custom.css` (store-specific overrides).
- **Scripts**: `global.js` (core logic), `animations.js` (on-scroll effects), and component-specific scripts like `cart.js`.
- **Icons**: A comprehensive library of SVG icons (`icon-leaf.svg`, `icon-dairy-free.svg`, etc.).

### `config/`
- **`settings_schema.json`**: Defines the user interface for theme-wide settings in the Shopify admin.
- **`settings_data.json`**: Stores the current values selected in the theme editor.

---

## 🔗 How Files are Linked

### 1. The Layout Flow
When a user visits a page, Shopify looks for the matching template in `templates/`. This template is rendered inside `layout/theme.liquid` at the `{{ content_for_layout }}` tag.

### 2. Rendering Components
- **Sections**: Rendered automatically by the template JSON or manually using `{% section 'filename' %}`.
- **Snippets**: Reusable bits like icons or cards are included using `{% render 'snippet-name' %}`.

### 3. Asset Loading
The theme uses the `asset_url` filter to pull files from the `assets/` folder:
```liquid
{{ 'custom.css' | asset_url | stylesheet_tag }}
<script src="{{ 'global.js' | asset_url }}" defer="defer"></script>
```

### 4. Dynamic Data
- **Settings**: Accessible via `{{ settings.variable_name }}`.
- **Translations**: Text in `locales/` is accessed via the translation filter: `{{ 'general.search.submit' | t }}`.

---

## 🛠 Tech Stack & Libraries

- **Liquid**: Shopify's templating engine.
- **JavaScript**: Modern ES6 modules for component-level interactivity.
- **CSS**: Custom-built CSS using CSS variables for theme-wide styling.
- **jQuery**: Loaded for legacy support and specific plugin requirements.
- **Slick Slider**: Powering the various product and testimonial sliders across the site.
- **Shopify Dawn Basis**: Leverages the high-performance foundations of Shopify's Dawn theme.

---

## 🚀 Development Best Practices

1. **Keep `custom.css` clean**: Prefer using the Shopify Theme Editor for style changes before hardcoding them.
2. **Optimize Images**: Always use the `image_url` filter with appropriate dimensions to ensure fast page loads.
3. **Use Snippets for Icons**: Avoid inline SVGs in sections; use snippets or the `assets/` folder to keep code readable.
