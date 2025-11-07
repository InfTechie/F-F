# Food & Fire - Static Website

A simple, clean, and mobile-friendly static HTML website for Food & Fire restaurant in Cape Town, South Africa.

## Features

✅ **3 Connected Pages**
- Home (index.html) - Hero section with features
- Menu (menu.html) - Interactive menu with categories
- Contact (contact.html) - Contact form and location info

✅ **Responsive Design**
- Mobile-friendly layout
- Works on all devices (desktop, tablet, mobile)
- Smooth animations and transitions

✅ **Professional Styling**
- Custom CSS with dark burgundy and burnt orange theme
- Consistent branding throughout
- Clean, modern design

✅ **SEO Optimized**
- sitemap.xml for search engines
- robots.txt for crawler instructions
- Meta tags and descriptions

✅ **Easy to Use**
- No build process required
- No dependencies to install
- Just open index.html in your browser

## File Structure

```
food-and-fire-static/
├── index.html              # Home page
├── menu.html               # Menu page
├── contact.html            # Contact page
├── favicon.ico             # Website icon
├── sitemap.xml             # SEO sitemap
├── robots.txt              # Search engine rules
├── README.md               # This file
├── css/
│   └── style.css           # All styling
└── images/
    ├── logo.jpg            # Restaurant logo
    └── menu.png            # Menu image reference
```

## How to Use

### Opening the Website

1. **Download all files** to a folder on your computer
2. **Open `index.html`** in your web browser
3. That's it! The website is now running locally

### Navigating the Website

- **Home Page**: Click "Food & Fire" logo or "Home" link
- **Menu Page**: Click "Menu" in navigation or "View Menu" button
- **Contact Page**: Click "Contact" in navigation or "Get in Touch" button

### Menu Categories

On the Menu page, click the category buttons to switch between:
- Boeries & Burgers
- Combo Meals
- Drinks

### Contact Form

Fill in your name, email, and message to send a message (currently shows a confirmation message).

## Customization

### Update Contact Information

Edit `contact.html` and find these lines:
```html
<p>+27 (0) XXX XXX XXX</p>
<p>info@foodandfire.co.za</p>
```

Replace with your actual phone number and email.

### Change Business Hours

Edit `contact.html` and update:
```html
<p>Monday - Friday: 10am - 10pm</p>
<p>Saturday - Sunday: 11am - 11pm</p>
```

### Update Menu Items

Edit `menu.html` to add, remove, or modify menu items:
```html
<div class="menu-item">
    <div class="menu-item-header">
        <h3>Item Name</h3>
        <span class="menu-item-price">R00</span>
    </div>
</div>
```

### Change Colors

Edit `css/style.css` and look for these color codes:
- `#A01F1F` - Dark burgundy red (primary color)
- `#C84C1F` - Burnt orange (accent color)
- `#FFD700` - Gold (highlights)

Replace with your preferred colors.

### Update Logo and Images

Replace the image files in the `images/` folder:
- `logo.jpg` - Your restaurant logo
- `menu.png` - Menu reference image

## Browser Compatibility

Works on all modern browsers:
- Chrome
- Firefox
- Safari
- Edge
- Mobile browsers (iOS Safari, Chrome Mobile, etc.)

## Deployment Options

### Option 1: Upload to Web Host (FTP)
1. Contact your web hosting provider
2. Upload all files to the public_html folder
3. Your website is live!

### Option 2: Use GitHub Pages (Free)
1. Create a GitHub account
2. Create a new repository named `food-and-fire`
3. Upload all files to the repository
4. Enable GitHub Pages in settings
5. Your site is live at `yourusername.github.io/food-and-fire`

### Option 3: Use Netlify (Free)
1. Go to https://netlify.com
2. Drag and drop your folder
3. Your site is live instantly!

### Option 4: Use Vercel (Free)
1. Go to https://vercel.com
2. Import your project
3. Your site is live!

## Performance

- **Fast Loading**: No build process, no dependencies
- **Small File Size**: Lightweight CSS and HTML
- **No JavaScript Bloat**: Minimal, vanilla JavaScript
- **SEO Friendly**: Proper meta tags and sitemap

## Support & Customization

To customize further:
1. Edit HTML files to change content
2. Edit `css/style.css` to change styling
3. Replace images in `images/` folder
4. Update contact information as needed

## License

This website template is provided as-is for Food & Fire restaurant.

---

**Created:** November 2025
**Restaurant:** Food & Fire, Cape Town, South Africa
