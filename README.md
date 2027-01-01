# Time4Slime Website

A fun and colorful webpage for Time4Slime, a slime business created by a little girl!

## About

This website showcases popular slime products available for kids in 2026. It includes sections for about the business, products with images and wiggle animations, and contact information.

## Files

- `index.html`: The main HTML structure with updated product listings
- `css/style.css`: CSS styles with added animations and image styling
- `scripts/script.js`: JavaScript for interactive elements
- `favicon.svg`: Smiling green slime browser tab icon
- `sitemap.xml`: Page list to submit to Google Search Console
- `CNAME`: Connects GitHub Pages to time4slime.fun

## Features

- Slime pictures and product grid
- Order link on each product that opens a pre-filled email
- Wiggle animation on product hover
- Click effects for extra fun
- Responsive design

## How to View

Simply open `index.html` in any web browser or run a local server (e.g., `python -m http.server`).

## Customization

- Replace illustrative product pictures with slime photos in the `images` folder and update their image paths in `index.html`
- Update product details or add more items (change each size's price in both the product card and the `application/ld+json` block in `index.html`)
- Update payment methods and shipping time in the "How to order" text in `index.html`
- Modify animations in `css/style.css`
- After changing `css/style.css` or `scripts/script.js`, raise its `?v=` number in `index.html` so phones load the new version
- Add your daughter's name in the about section

## Troubleshooting

- If images don't load, check the image paths in `index.html`
- For best viewing, use a modern web browser
- Animations require CSS support

## Future Enhancements

- Add shopping cart functionality
- Include customer reviews
- Integrate payment options