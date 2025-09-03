# Excellence Academy Website

A professional, modern school website built with clean HTML, CSS, and JavaScript. Features a flat modern UI design with responsive layout suitable for GitHub Pages hosting.

## 🌟 Features

- **6 Complete Pages**: Home, Attendance, Fees, Results, Students, Teachers
- **Flat Modern UI**: Clean, minimalistic design with blue/white/gray color scheme
- **Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **Interactive Elements**: Student attendance tracking, results lookup, search/filter functionality
- **Smooth Animations**: Fade-ins, hover effects, and subtle transitions
- **WhatsApp Integration**: Floating contact button (01066883114)

## 📁 Project Structure

```
excellence-academy-website/
├── index.html                 # Main home page
├── pages/                     # All sub-pages
│   ├── attendance.html        # Student attendance tracking
│   ├── fees.html             # School fees information
│   ├── results.html          # Student results inquiry
│   ├── students.html         # Student database
│   └── teachers.html         # Faculty profiles
├── css/
│   └── style.css             # All styles and responsive design
├── js/
│   └── script.js             # Interactive functionality
├── images/                   # Placeholder for school images
│   └── placeholder.txt       # Image requirements guide
└── README.md                 # This file
```

## 🚀 Quick Start

### GitHub Pages Deployment
1. Upload all files to your GitHub repository
2. Go to repository Settings → Pages
3. Select source branch (usually `main`)
4. Your site will be available at `https://yourusername.github.io/repository-name`

### Local Development
1. Clone or download the project
2. Open `index.html` in a web browser
3. Or serve with a local server:
   ```bash
   python3 -m http.server 8000
   # Visit http://localhost:8000
   ```

## 📱 Pages Overview

### Home Page (`index.html`)
- School introduction and mission/vision
- Highlights of facilities and programs
- Statistics and achievements
- Navigation to all other pages

### Attendance Page (`pages/attendance.html`)
- Interactive student attendance tracking
- Toggle present/absent status
- Filter by grade level
- Real-time attendance summary

### School Fees Page (`pages/fees.html`)
- Comprehensive fee structure
- KG: $1,000/year
- Primary: $1,500/year  
- Preparatory: $2,000/year
- Secondary: $2,500/year

### Results Page (`pages/results.html`)
- Student results lookup system
- Sample data for STU001, STU002, STU003
- Grade and GPA display
- Subject-wise performance

### Students Page (`pages/students.html`)
- Complete student database
- Search and filter functionality
- Filter by name, grade, age
- Student statistics

### Teachers Page (`pages/teachers.html`)
- Faculty profile cards
- Teacher specializations and experience
- Hover animations and scaling effects
- Faculty statistics

## 🎨 Design Features

- **Color Scheme**: Professional blue (#3b82f6), white, light gray
- **Typography**: Inter font family for modern, clean look
- **Icons**: Font Awesome 6.0 for consistent iconography
- **Animations**: CSS keyframes for smooth fade-ins and hover effects
- **Layout**: CSS Grid and Flexbox for responsive design

## 💻 Technical Features

### Interactive Elements
- Mobile-responsive hamburger navigation
- Student attendance toggle functionality
- Real-time search and filtering
- Results inquiry system
- Smooth scroll animations

### Responsive Design
- Mobile-first approach
- Breakpoints at 768px and 480px
- Flexible grid layouts
- Optimized for all screen sizes

### Browser Compatibility
- Modern browsers (Chrome, Firefox, Safari, Edge)
- CSS Grid and Flexbox support
- ES6 JavaScript features

## 🔧 Customization

### Adding Images
Place images in the `images/` folder:
- `classroom.jpg`, `playground.jpg`, `activities.jpg` for facilities
- `teacher1.jpg` through `teacher8.jpg` for faculty photos
- Images will fallback to styled placeholders if not found

### Modifying Content
- Edit HTML files directly for content changes
- Update student/teacher data in respective pages
- Modify contact information in footers
- Change WhatsApp number in floating button links

### Styling Changes
- All styles are in `css/style.css`
- CSS custom properties for easy color scheme changes
- Modular CSS structure for easy maintenance

## 📞 Contact Integration

- WhatsApp floating button: 01066883114
- School contact: +20 123 456 7890
- Email: info@excellenceacademy.edu
- Address: 123 Education Street, Cairo, Egypt

## 🌐 Live Demo

The website is ready for immediate deployment to GitHub Pages or any web hosting service. No build process required - just upload and serve the static files.

## 📄 License

This project is open source and available under the MIT License.
