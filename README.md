# TechBloggy - Free Online Tools & Calculators

A complete, production-ready static tools platform featuring free online tools, calculators, and a tech blog.

## Features

- **Modern, Responsive Design** - Works perfectly on mobile, tablet, and desktop
- **SEO Optimized** - Complete with meta tags, structured data, sitemap, and robots.txt
- **Fast Performance** - Minimal CSS and JavaScript for quick loading
- **Tools & Calculators** - Wide variety of useful utilities
- **Blog Section** - Tech articles and tutorials

## Tools Included

### Calculators
- Age Calculator
- BMI Calculator
- Percentage Calculator
- Loan Calculator
- Date Calculator
- Grade Calculator
- Tip Calculator
- Discount Calculator

### Text Tools
- Word Counter
- Text Case Converter

### Formatters
- JSON Formatter
- Markdown Preview
- CSS Minifier

### Generators
- Password Generator
- UUID Generator
- QR Code Generator
- Lorem Ipsum Generator

### Encoders/Decoders
- URL Encoder/Decoder
- Base64 Encoder/Decoder
- HTML Entity Encoder
- Hash Generator

### Converters
- Color Picker
- Image Format Converter

## Project Structure

```
techbloggy/
├── index.html              # Homepage
├── tools.html              # All tools page
├── calculators.html        # All calculators page
├── blog.html               # Blog listing page
├── search.html             # Search results page
├── sitemap.xml             # SEO sitemap
├── robots.txt              # Search engine directives
│
├── css/                    # Stylesheets
│   ├── style.css           # Main styles
│   ├── header.css          # Header styles
│   └── tools.css           # Tool page styles
│
├── js/                     # JavaScript files
│   ├── main.js             # Homepage functionality
│   ├── tools.js            # Tools page functionality
│   ├── calculators.js      # Calculators page functionality
│   ├── blog.js             # Blog page functionality
│   └── search.js           # Search functionality
│
├── data/                   # JSON data files
│   ├── tools.json          # Tools database
│   ├── calculators.json    # Calculators database
│   ├── blogs.json          # Blog posts database
│   └── categories.json     # Categories database
│
├── tools/                  # Individual tool pages
│   ├── word-counter.html
│   ├── json-formatter.html
│   ├── password-generator.html
│   └── url-encoder.html
│
├── calculators/            # Individual calculator pages
│   ├── age-calculator.html
│   ├── bmi-calculator.html
│   └── percentage-calculator.html
│
├── components/             # Reusable components
│   ├── header.html         # Site header
│   └── footer.html         # Site footer
│
└── images/                 # Image assets
    ├── tools/
    └── blog/
```

## Deployment

### Deploy to Vercel

1. Push your code to GitHub
2. Import the project in Vercel
3. Deploy (no configuration needed)

### Deploy to Netlify

1. Push your code to GitHub
2. Import the project in Netlify
3. Set build command: `npm run build`
4. Set publish directory: `dist`
5. Deploy

### Deploy to GitHub Pages

1. Push your code to GitHub
2. Go to Settings > Pages
3. Select branch and root folder
4. Save and deploy

## Local Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## SEO Features

- Semantic HTML5 structure
- Meta tags for all pages
- Open Graph tags
- Canonical URLs
- Structured data (JSON-LD)
- Sitemap.xml
- Robots.txt
- Image alt attributes
- Proper heading hierarchy

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## License

MIT License - Feel free to use this project for personal or commercial purposes.

## Contributing

Contributions are welcome! Feel free to submit issues and pull requests.

## Contact

For questions or suggestions, please open an issue on GitHub.
