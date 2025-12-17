# Blue Lagoon Saloon - Restaurant Website

A complete, responsive, and visually modern website for Blue Lagoon Saloon restaurant in Sebring, Florida.

## 🍽️ Restaurant Information

- **Name:** Blue Lagoon Saloon
- **Location:** 4120 US Hwy 27 N, Sebring, FL 33870, United States
- **Phone:** +1 863-471-6001
- **Price Range:** $10–20 per person
- **Hours:** Open daily, closes at 2 AM
- **Description:** Wings, burgers & beer served in an unassuming space with sports on TV & a neighborhood vibe.

## 🚀 Features

- **Responsive Design:** Fully responsive across mobile, tablet, and desktop devices
- **Modern UI:** Clean, premium restaurant feel with warm color palette (browns, oranges, blacks)
- **Smooth Animations:** Fade-in, slide, and hover effects throughout
- **Sticky Navigation:** Easy navigation with sticky navbar
- **Multiple Pages:**
  - Home: Hero carousel, tagline, rating, quick action buttons
  - Menu: Popular menu items with images and pricing
  - About: Restaurant history, seating options, service badges
  - Reviews: Customer reviews and ratings summary
  - Gallery: Masonry grid layout for all restaurant images
  - Contact: Address, phone, hours, map embed, and contact form

## 📁 Project Structure

```
blue-lagoon-saloon/
├── public/
│   └── images/          # All restaurant images
│       └── gallery/      # Gallery images
├── src/
│   ├── components/       # Reusable components (Navbar, Footer)
│   ├── pages/           # Page components (Home, Menu, About, etc.)
│   ├── App.jsx          # Main app component with routing
│   ├── App.css          # App styles
│   ├── main.jsx         # Entry point
│   └── index.css        # Global styles
├── index.html           # HTML template
├── package.json         # Dependencies
├── vite.config.js      # Vite configuration
└── README.md           # This file
```

## 🛠️ Installation

1. **Clone or download this repository**

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Add Images:**
   - Download public images from Google Maps for Blue Lagoon Saloon
   - Place images in the `public/images/` directory:
     - Hero images: `hero-1.jpg`, `hero-2.jpg`, `hero-3.jpg`, `hero-4.jpg`
     - Menu items: `wings.jpg`, `burger.jpg`, `oysters.jpg`, `beer.jpg`, `gator-bites.jpg`, `ahi-tuna.jpg`
     - About page: `about.jpg`
     - Gallery images in `public/images/gallery/` folder

4. **Run development server:**
   ```bash
   npm run dev
   ```

5. **Build for production:**
   ```bash
   npm run build
   ```

## 📸 Adding Images from Google Maps

To get images from Google Maps:

1. **Manual Method:**
   - Go to [Google Maps](https://www.google.com/maps)
   - Search for "Blue Lagoon Saloon, Sebring, FL"
   - Click on the restaurant
   - Scroll to the "Photos" section
   - Right-click on images and save them
   - Organize them according to the structure in `public/images/.gitkeep`

2. **Using Google Maps API (Advanced):**
   - You can use the Google Places API to fetch photos
   - Requires API key and proper authentication
   - See [Google Places API Documentation](https://developers.google.com/maps/documentation/places/web-service/photos)

3. **Image Requirements:**
   - Hero images: Recommended size 1920x1080px or larger
   - Menu items: Recommended size 800x600px
   - Gallery images: Various sizes (masonry grid handles different sizes)

## 🚀 Deployment to Vercel

### Method 1: Using Vercel CLI

1. **Install Vercel CLI:**
   ```bash
   npm i -g vercel
   ```

2. **Login to Vercel:**
   ```bash
   vercel login
   ```

3. **Deploy:**
   ```bash
   vercel
   ```

4. **Follow the prompts:**
   - Set up and deploy? **Yes**
   - Which scope? Select your account
   - Link to existing project? **No**
   - Project name? `blue-lagoon-saloon` (or your preferred name)
   - Directory? `./` (current directory)
   - Override settings? **No**

5. **Production deployment:**
   ```bash
   vercel --prod
   ```

### Method 2: Using Vercel Dashboard

1. **Push your code to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin <your-github-repo-url>
   git push -u origin main
   ```

2. **Go to [Vercel Dashboard](https://vercel.com/dashboard)**

3. **Click "New Project"**

4. **Import your GitHub repository**

5. **Configure project:**
   - Framework Preset: **Vite**
   - Root Directory: `./`
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install`

6. **Click "Deploy"**

7. **Your site will be live at:** `https://your-project-name.vercel.app`

### Method 3: Using Vercel GitHub Integration

1. **Connect GitHub account to Vercel**

2. **Import repository from GitHub**

3. **Vercel will auto-detect Vite settings**

4. **Deploy automatically on every push to main branch**

## ⚙️ Vercel Configuration

If needed, create a `vercel.json` file in the root:

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "devCommand": "npm run dev",
  "installCommand": "npm install",
  "framework": "vite"
}
```

## 🔧 Environment Variables

No environment variables are required for basic deployment. If you add features like:
- Google Maps API key
- Contact form backend
- Analytics

You can add them in Vercel Dashboard → Project Settings → Environment Variables

## 📱 Features Breakdown

### Home Page
- Auto-rotating hero image carousel
- Restaurant tagline and rating display
- Quick action buttons (Dine-In, Takeaway, Delivery)
- Featured menu items preview

### Menu Page
- Grid layout of popular menu items
- Images for each item
- Pricing information ($10–20 range)
- Featured items highlighted

### About Page
- Restaurant history and description
- Seating options (indoor, outdoor, bar)
- Service badges (Dine-In, Takeaway, Delivery)
- Hours information

### Reviews Page
- Overall rating summary (4.2 stars, 1,765 reviews)
- Sample customer quotes
- Featured reviews with ratings
- Link to leave reviews

### Gallery Page
- Masonry grid layout
- Category filters (Food & Drink, Menu, Vibe, Exterior, Customer Photos)
- Lightbox modal for image viewing
- Responsive image handling

### Contact Page
- Clickable address (opens Google Maps)
- Click-to-call phone number
- Hours display
- Embedded Google Map
- Contact form

## 🎨 Design System

- **Primary Colors:**
  - Brown: `#8B4513`, `#654321`
  - Orange: `#FF8C42`, `#E67E22`
  - Black: `#1A1A1A`
  - Cream: `#F5E6D3`

- **Typography:** Segoe UI, Tahoma, Geneva, Verdana, sans-serif

- **Animations:** Fade-in, slide-in, hover effects

## 📝 Notes

- Images use placeholder URLs that will need to be replaced with actual images
- Contact form currently shows an alert (connect to backend for production)
- Google Map embed uses placeholder coordinates (update with exact location)
- All prices are placeholders within the $10–20 range

## 🔄 Updates and Maintenance

- Update menu items and prices as needed
- Add new images to gallery regularly
- Update hours if they change
- Keep reviews section updated
- Monitor and update contact form submissions

## 📄 License

This project is created for Blue Lagoon Saloon restaurant.

## 🤝 Support

For issues or questions, contact the restaurant at +1 863-471-6001 or visit in person at 4120 US Hwy 27 N, Sebring, FL 33870.

---

**Built with React + Vite** ⚡

