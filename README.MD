# You B Tech - Crypto Price Tracker & Calculator

An ultra-premium, single-page Crypto Price & Calculator website built with HTML5, Tailwind CSS, and Vanilla JavaScript. This project features a dark-themed, futuristic aesthetic enhanced by glassmorphism and smooth animations to provide a professional interface for crypto enthusiasts.

## Project Overview

This project is a demonstration of modern front-end development using only vanilla technologies (no frameworks or external APIs). It provides a visually appealing and user-friendly interface to:
1.  View static, hardcoded prices of popular cryptocurrencies in Indian Rupees (INR).
2.  Calculate conversions between cryptocurrencies and INR in real-time.

The entire application is contained within a single `index.html` file, making it lightweight, portable, and easy to understand.

## Key Features

-   **Stunning UI/UX:** A dark-themed aesthetic (`#0F172A`) with neon green-blue accents, glassmorphism effects, and smooth CSS/JS animations.
-   **Sticky Frosted-Glass Header:** A modern header that stays at the top of the page as you scroll.
-   **Animated Hero Section:** A full-screen hero with SVG backgrounds and animated text.
-   **Crypto Price Cards:** A responsive grid displaying coin icons, names, and static INR prices with hover effects.
-   **Two-Way Calculator:** A real-time calculator to convert from Crypto-to-INR and INR-to-Crypto with glowing input fields.
-   **Fully Responsive:** A mobile-first design that looks great on all devices, from phones to desktops.
-   **Zero Dependencies:** Built with only HTML, Tailwind CSS (via CDN), and Vanilla JavaScript. No build step required.

## Technologies Used

- HTML5
- Tailwind CSS
- Vanilla JavaScript
- Google Fonts (Poppins)
- Boxicons

## Getting Started

Since this is a self-contained project with no build process, getting started is incredibly simple.

1.  **Download the Code:**
    -   Download or clone the `index.html` file to your local machine.

2.  **Open in Browser:**
    -   Right-click the `index.html` file and open it with your favorite web browser (like Chrome, Firefox, or Edge).

That's it! The website is now running locally.

## Customization

You can easily customize the cryptocurrencies and their prices.

### How to Change Prices

1.  Open `index.html` in a code editor.
2.  Scroll down to the `<script>` tag at the bottom.
3.  Find the `cryptoPrices` JavaScript object.
4.  Modify the values for each coin:
    ```javascript
    const cryptoPrices = {
        BTC: 6300000, // Change this value
        ETH: 320000,  // Change this value
        USDT: 83.50,  // Change this value
        DOGE: 11.32   // Change this value
    };
    ```

### How to Add a New Coin

1.  **Update the `cryptoPrices` Object:** Add the new coin's symbol and price.
2.  **Add a Price Card:** Copy an existing price card `<div>` in the "Live Prices" section and update the icon, name, symbol, and price.
3.  **Update the Calculator Dropdowns:** Add a new `<option>` tag for your coin in both the "Crypto → INR" and "INR → Crypto" calculator dropdowns.

## License

This project is free to use and modify. No attribution is required.