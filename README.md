# BuildTalent Recruitment Website

A professional, modern construction recruitment agency website designed to connect top construction talent with leading companies in the industry.

## 🚀 Features

- **Responsive Design**: Fully responsive layout that looks great on all devices
- **Modern UI/UX**: Clean, professional design with smooth animations and transitions
- **Service Showcase**: Detailed presentation of recruitment services
- **Industry Specializations**: Comprehensive list of construction sectors covered
- **Contact Form**: Interactive contact form with validation
- **SEO Optimized**: Meta tags and semantic HTML for better search engine visibility
- **Performance Optimized**: Fast loading times with optimized CSS and JavaScript

## 📂 Project Structure

```
/workspace/
├── index.html          # Main HTML file
├── css/
│   └── styles.css     # All styling and responsive design
├── js/
│   └── script.js      # Interactive features and form handling
├── package.json       # Project dependencies
└── README.md         # Project documentation
```

## 🛠️ Installation & Setup

1. **Clone or download the project**

2. **Install dependencies** (optional - only needed for local development server):
   ```bash
   npm install
   ```

3. **Run the website**:

   **Option A - Using npm (requires Node.js):**
   ```bash
   npm start
   ```
   This will start a local server and open the website in your browser.

   **Option B - Direct file opening:**
   Simply open the `index.html` file in your web browser.

   **Option C - Using Python (if installed):**
   ```bash
   python -m http.server 8080
   ```
   Then navigate to `http://localhost:8080`

## 🎨 Customization

### Changing Company Information

1. **Company Name**: Update "BuildTalent Recruitment" throughout the HTML
2. **Contact Details**: Modify the contact information in the Contact Section
3. **Services**: Edit the services cards in the Services Section
4. **Specializations**: Update the specialization categories as needed

### Styling Customization

The website uses CSS custom properties (variables) for easy theming. Edit these in `css/styles.css`:

```css
:root {
    --primary-color: #2563eb;    /* Main brand color */
    --primary-dark: #1d4ed8;     /* Darker shade */
    --primary-light: #3b82f6;    /* Lighter shade */
    --secondary-color: #10b981;  /* Accent color */
    /* ... other variables */
}
```

### Adding Real Images

The website currently uses SVG placeholders. To add real images:

1. Create an `images/` directory in the project root
2. Add your images there
3. Replace the SVG placeholders with `<img>` tags:
   ```html
   <img src="images/your-image.jpg" alt="Description" />
   ```

## 🌟 Key Sections

1. **Hero Section**: Eye-catching introduction with key statistics
2. **Services**: Four main recruitment service offerings
3. **Specializations**: Six construction sector specialties
4. **Why Choose Us**: Six key benefits and differentiators
5. **Process**: 5-step recruitment process visualization
6. **Testimonials**: Client success stories (customizable)
7. **Contact**: Comprehensive contact form and information

## 📱 Responsive Breakpoints

- Desktop: > 1024px
- Tablet: 768px - 1024px
- Mobile: < 768px
- Small Mobile: < 480px

## 🔧 Technical Features

- **Smooth Scrolling**: Navigation links smoothly scroll to sections
- **Mobile Menu**: Hamburger menu for mobile devices
- **Form Validation**: Client-side validation for contact form
- **Scroll Animations**: Elements animate as they come into view
- **Performance**: Debounced scroll events and optimized animations

## 📝 Form Integration

The contact form currently shows a success message for demonstration. To connect to a real backend:

1. Set up a backend endpoint (e.g., `/api/contact`)
2. Uncomment the fetch code in `js/script.js`
3. Update the endpoint URL to match your backend

## 🎯 SEO Optimization

The website includes:
- Semantic HTML5 structure
- Meta description
- Proper heading hierarchy
- Alt text placeholders for images
- Fast loading times

## 📄 License

This project is licensed under the MIT License - feel free to use it for your construction recruitment business.

## 🤝 Support

For any questions or customization needs, please refer to the inline comments in the code or contact your web developer.

---

**Note**: This is a static website template. For dynamic features like job listings, candidate databases, or application tracking, you'll need to integrate with a backend system or CMS.