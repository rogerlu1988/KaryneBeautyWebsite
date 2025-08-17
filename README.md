# Karyne Beauty Website

A beautiful, responsive website for Karyne Beauty salon built with HTML, CSS, and JavaScript. This frontend is ready for MERN stack integration.

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, elegant design with smooth animations
- **Interactive Elements**: 
  - Mobile-friendly navigation menu
  - Testimonial slider with auto-rotation
  - Smooth scrolling navigation
  - Form validation
  - Gallery lightbox effect
  - Hover animations

## Sections

1. **Hero Section**: Eye-catching banner with call-to-action
2. **Services**: Four main beauty services with icons
3. **About**: Information about Karyne Beauty salon
4. **Gallery**: Portfolio of work with hover effects
5. **Testimonials**: Client reviews with rotating slider
6. **Contact**: Contact information and contact form
7. **Booking**: Appointment booking form
8. **Footer**: Additional links and newsletter signup

## How to View

1. **Direct Browser Opening**: 
   - Right-click on `index.html` and select "Open with" → your preferred browser
   - Or double-click `index.html` to open in your default browser

2. **Local Server** (recommended for full functionality):
   ```bash
   # If you have Node.js installed:
   npx serve .
   
   # If you have Python installed:
   python -m http.server 8000
   
   # Then open http://localhost:8000 in your browser
   ```

## Files Structure

```
├── index.html          # Main HTML file
├── styles.css          # CSS styles and responsive design
├── script.js           # JavaScript functionality
└── README.md          # This file
```

## MERN Stack Integration Ready

This frontend is designed to be easily integrated with a MERN (MongoDB, Express, React, Node.js) stack:

### Backend Integration Points

1. **Contact Form** (`#contactForm`):
   - Endpoint: `POST /api/contact`
   - Fields: name, email, phone, message

2. **Booking Form** (`#bookingForm`):
   - Endpoint: `POST /api/bookings`
   - Fields: name, email, phone, service, date, time, notes

3. **Newsletter Form** (`#newsletterForm`):
   - Endpoint: `POST /api/newsletter`
   - Fields: email

### Suggested API Endpoints

```javascript
// Contact submission
POST /api/contact
{
  "name": "string",
  "email": "string", 
  "phone": "string",
  "message": "string"
}

// Booking submission
POST /api/bookings
{
  "name": "string",
  "email": "string",
  "phone": "string", 
  "service": "string",
  "date": "YYYY-MM-DD",
  "time": "HH:MM",
  "notes": "string"
}

// Newsletter subscription
POST /api/newsletter
{
  "email": "string"
}

// Get services (for dynamic service list)
GET /api/services

// Get testimonials (for dynamic testimonials)
GET /api/testimonials
```

### Database Schema Suggestions

**Bookings Collection:**
```javascript
{
  _id: ObjectId,
  name: String,
  email: String,
  phone: String,
  service: String,
  date: Date,
  time: String,
  notes: String,
  status: String, // pending, confirmed, completed, cancelled
  createdAt: Date,
  updatedAt: Date
}
```

**Contacts Collection:**
```javascript
{
  _id: ObjectId,
  name: String,
  email: String,
  phone: String,
  message: String,
  status: String, // new, read, replied
  createdAt: Date
}
```

**Newsletter Collection:**
```javascript
{
  _id: ObjectId,
  email: String,
  subscribed: Boolean,
  subscribedAt: Date
}
```

## Customization

- **Colors**: Modify CSS variables in `:root` section of `styles.css`
- **Images**: Replace Unsplash URLs with your own images
- **Content**: Update text content in `index.html`
- **Services**: Modify the services section to match your offerings

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Performance Features

- Optimized images with proper sizing
- CSS animations with hardware acceleration
- Minimal JavaScript for fast loading
- Mobile-first responsive design
