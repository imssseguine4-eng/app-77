# The Savvy Shopper's Ledger - Static Blog (Minimalist Clean Edition)

This project is a static HTML and CSS blog created for CatalogueThisWeek.com. It is designed to be lightweight, fast, SEO-friendly, and fully responsive without the use of JavaScript or external frameworks. This version features a modern and clean "Minimalist" theme.

## Project Overview

The blog serves as a content marketing platform to provide value to users by offering informative, straightforward tips and strategies for saving money at various supermarkets worldwide. It aims to drive traffic to the main `cataloguethisweek.com` website with a focus on clarity and utility. All content is in English (US).

### Features

-   **Pure HTML & CSS:** No JavaScript to ensure maximum performance and compatibility.
-   **Minimalist Clean Theme:** A professional, modern design using a simple color palette, generous whitespace, and clean typography.
-   **Responsive Design:** A mobile-first layout built with CSS Grid and Flexbox for a seamless experience on all devices.
-   **SEO Optimized:** Clean, semantic HTML structure with unique meta titles, descriptions, and keywords for each page.
-   **Consistent UI:** A clean, user-friendly, and consistent design across all pages.

## File Structure

The project follows a simple and intuitive file structure:

```
/
|-- index.html                       # Main homepage
|-- offers.html                      # Offers by country sub-page
|-- about.html                       # Company information sub-page
|-- contact.html                     # Contact details sub-page
|-- styles.css                       # Single stylesheet for all pages
|-- article-en-us-costco.html        # Example article page
|-- article-en-uk-waitrose.html      # Example article page
|-- article-en-ca-metro.html         # Example article page
|-- article-en-au-foodland.html      # Example article page
|-- article-en-za-checkers.html      # Example article page
|-- article-en-de-edeka.html         # Example article page
|-- README.md                        # This documentation file
```

## How to Add a New Article

1.  **Duplicate an existing article file:** Copy and paste an existing article HTML file (e.g., `article-en-us-costco.html`).
2.  **Rename the new file:** Use a descriptive, URL-friendly name (e.g., `article-en-fr-carrefour.html`).
3.  **Update the content (in English):**
    -   Change the `<title>`, `<meta name="description">`, and `<meta name="keywords">` in the `<head>` section.
    -   Update the `<h1>` heading within the `.article-header` section.
    -   Modify the publication date and category link in the `.article-meta` paragraph.
    -   Replace the body content of the article with your new text, using semantic tags like `<h2>`, `<h3>`, `<p>`, `<ul>`, `<blockquote>`, etc.
    -   Update the links in the "Related Analyses" widget in the sidebar (`<aside>`).
4.  **Link to the new article:** On the homepage (`index.html`), add a new article card linking to your new file.

## Customization

### Colors and Fonts

Primary colors, fonts, and other design elements are defined as CSS variables in the `:root` selector at the top of `styles.css`. You can easily change the site's appearance by modifying these variables.

```css
:root {
    --primary-color: #007bff; /* A clean, modern blue */
    --background-color: #ffffff;
    --text-color: #495057;
    --heading-color: #212529;
    --body-font: 'Inter', sans-serif;
    /* ... etc. */
}
```

### Content

All content is hard-coded directly into the HTML files. To change the text on any page, simply open the corresponding `.html` file and edit it directly.