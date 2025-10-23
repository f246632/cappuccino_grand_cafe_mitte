# Cappuccino Grand Café - Mitte Website

A professional, responsive website for Cappuccino Grand Café in Berlin Mitte.

## About

This website showcases Cappuccino Grand Café, an authentic Italian café located in the heart of Berlin Mitte. The design reflects the café's elegant, modern aesthetic with warm copper/rose gold accents inspired by the actual interior design of the café.

## Features

- **Fully Responsive Design**: Optimized for all devices from mobile (320px) to 4K displays
- **Modern UI/UX**: Clean, elegant design matching café industry standards
- **Interactive Menu**: Filterable menu categories with beautiful food photography
- **Image Gallery**: Lightbox gallery showcasing the café's atmosphere
- **Google Maps Integration**: Easy-to-find location with embedded map
- **Contact Form**: User-friendly contact form for inquiries
- **Social Media Integration**: Links to Instagram and Facebook
- **SEO Optimized**: Proper meta tags and semantic HTML
- **Accessibility**: WCAG 2.1 AA compliant with keyboard navigation support
- **Performance**: Lazy loading images, debounced scroll events, optimized assets

## Design Choices

The website design was inspired by analyzing the actual café's images:

- **Color Palette**: Soft whites, warm copper/rose gold accents (#d4a574), and dark grey (#2c2c2c) reflecting the minimalist, elegant interior
- **Typography**:
  - Headings: Playfair Display (serif) for elegance
  - Body: Montserrat (sans-serif) for readability
- **Layout**: Modern grid-based design with smooth animations
- **Imagery**: High-quality photos from the actual café showcasing food, interior, and atmosphere

## Tech Stack

- **HTML5**: Semantic markup
- **CSS3**: Modern features (Grid, Flexbox, Custom Properties)
- **Vanilla JavaScript**: No frameworks for optimal performance
- **Google Fonts**: Playfair Display & Montserrat
- **Google Maps API**: Location integration

## Local Development

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Optional: Local web server (Python, Node.js, or VS Code Live Server)

### Setup Instructions

1. **Clone or Download**
   ```bash
   git clone https://github.com/f246632/cappuccino_grand_cafe_mitte.git
   cd cappuccino_grand_cafe_mitte
   ```

2. **Option A: Open Directly**
   - Simply open `index.html` in your web browser
   - Drag and drop the file into your browser window

3. **Option B: Using Python (Recommended)**
   ```bash
   # Python 3
   python3 -m http.server 8000

   # Python 2
   python -m SimpleHTTPServer 8000
   ```
   Then visit: `http://localhost:8000`

4. **Option C: Using Node.js**
   ```bash
   npx http-server -p 8000
   ```
   Then visit: `http://localhost:8000`

5. **Option D: Using VS Code**
   - Install "Live Server" extension
   - Right-click `index.html`
   - Select "Open with Live Server"

## Project Structure

```
cappuccino_grand_cafe_mitte/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styles
├── js/
│   └── script.js       # JavaScript functionality
├── images/             # Optimized cafe images
│   ├── hero.jpg
│   ├── interior-1.jpg
│   ├── exterior.jpg
│   └── ...
└── docs/
    └── README.md       # This file
```

## Sections

1. **Hero**: Eye-catching landing with tagline
2. **About**: Café story and key features
3. **Menu**: Filterable menu with categories (Breakfast, Coffee, Food, Desserts)
4. **Gallery**: Photo gallery with lightbox
5. **Hours**: Opening hours information
6. **Location**: Address, contact info, and Google Maps
7. **Contact**: Contact form and quick info
8. **Footer**: Additional links and information

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Business Information

- **Name**: Cappuccino Grand Café - Mitte
- **Address**: Tucholskystraße 36, 10117 Berlin, Germany
- **Phone**: +49 30 28444619
- **Website**: https://cappuccinograndcafe.de
- **Hours**: Mon-Sun 8:30 AM - 7:30 PM (Fri-Sat until 8:00 PM)
- **Rating**: 4.6/5 (Google Reviews)

## Social Media

- Instagram: [@cappuccinograndcafemitte](https://www.instagram.com/cappuccinograndcafemitte/)
- Facebook: [Cappuccino Grand Café](https://www.facebook.com/cappuccinoberlin/)

## Customization

To customize the website:

1. **Colors**: Edit CSS variables in `css/styles.css` (`:root` section)
2. **Content**: Update text in `index.html`
3. **Images**: Replace files in `images/` folder (keep same names)
4. **Menu Items**: Add/edit menu items in the menu section of `index.html`

## Performance Optimization

- Lazy loading for images
- Debounced scroll events
- Optimized CSS with minimal selectors
- No external dependencies (except Google Fonts)
- Compressed images

## Accessibility Features

- Semantic HTML5 elements
- ARIA labels for icons and buttons
- Keyboard navigation support
- Focus indicators
- Alt text for all images
- Proper heading hierarchy
- Color contrast ratio compliance

## Future Enhancements

- Online reservation system
- Multi-language support (English/German)
- Newsletter subscription
- Customer testimonials section
- Instagram feed integration
- Online ordering integration

## Credits

- Design & Development: Custom built for Cappuccino Grand Café
- Photography: Cappuccino Grand Café
- Fonts: Google Fonts (Playfair Display, Montserrat)

## License

This website is proprietary and created specifically for Cappuccino Grand Café - Mitte.

## Support

For technical issues or questions, please contact the development team or visit the café:
- Phone: +49 30 28444619
- Address: Tucholskystraße 36, 10117 Berlin

---

Built with ❤️ for Cappuccino Grand Café - Mitte, Berlin
