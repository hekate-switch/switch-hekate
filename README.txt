===============================================
  HEKATE SWITCH WEBSITE - README
===============================================

Welcome to the Hekate Switch Website!

This is a professional, modern, responsive multi-page website built with HTML, CSS, and JavaScript.

===============================================
  FILE STRUCTURE
===============================================

HekatSwitch3/
│
├── index.html          - Home page with hero section and keywords
├── about.html          - About page with mission and vision
├── contact.html        - Contact page with Google Form button
├── download.html       - Download page with download button
├── style.css           - All styling and responsive design
├── script.js           - Interactive features and animations
└── README.txt          - This file (setup instructions)

===============================================
  HOW TO RUN THE WEBSITE LOCALLY
===============================================

1. SIMPLE METHOD:
   - Double-click on "index.html" to open in your default browser
   - OR right-click "index.html" → Open With → Choose your browser

2. PROFESSIONAL METHOD (Using Local Server):
   
   Option A - Python:
   - Open command prompt/terminal in the project folder
   - Run: python -m http.server 8000
   - Open browser: http://localhost:8000
   
   Option B - Node.js (if you have it):
   - Install: npm install -g live-server
   - Run: live-server
   - Browser opens automatically
   
   Option C - VS Code:
   - Install "Live Server" extension
   - Right-click index.html → "Open with Live Server"

===============================================
  HOW TO CUSTOMIZE
===============================================

1. CHANGE COLORS:
   Open "style.css" and modify the CSS variables at the top:
   
   :root {
       --primary-color: #527FC1;      /* Main blue color */
       --secondary-color: #EEF3FF;    /* Light blue/white */
       --accent-color: #EEF3FF;       /* Accent color */
       --text-color: #161616;         /* Main text color */
   }

2. UPDATE GOOGLE FORM LINK:
   Open "contact.html" and find this line (around line 71):
   
   <a href="YOUR_GOOGLE_FORM_LINK_HERE" 
      target="_blank" 
      rel="noopener"
      class="btn btn-primary btn-lg contact-form-btn">
   
   Replace the URL with your new Google Form link.

3. UPDATE GITHUB REPOSITORY:
   Find and replace this URL in all HTML files:
   
   Old: https://github.com/HekateSwitchh/HekateSwitch
   New: YOUR_NEW_GITHUB_URL

4. UPDATE DOWNLOAD LINK:
   Open "download.html" and find this line (around line 107):
   
   <a href="https://vivetool.com/download/" 
      target="_blank" 
      rel="noopener" 
      class="btn btn-primary btn-lg download-btn">
   
   Replace the URL with your new download link.

5. CHANGE KEYWORDS & LINKS (index.html):
   Open "index.html" and find the <a> tags with class "inline-link":
   
   Example:
   <a href="https://hekateswitch.com/" class="inline-link">switch hekate</a>
   
   Replace the href URL and the link text as needed.

6. UPDATE OFFICIAL SITE BUTTON:
   Find buttons linking to "https://hekateswitch.com/" and replace with your URL.

7. CHANGE TEXT CONTENT:
   - Open any .html file
   - Find the text you want to change
   - Edit and save
   - Refresh browser to see changes

8. CHANGE FONTS:
   Open "style.css" and modify these lines (around line 25):
   
   font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
   
   Or change the Google Fonts import in HTML files:
   <link href="https://fonts.googleapis.com/css2?family=YOUR_FONT&display=swap" rel="stylesheet">

===============================================
  RESPONSIVE DESIGN
===============================================

The website is fully responsive and works on:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (320px - 767px)

Test by resizing your browser or using browser DevTools (F12 → Device Toolbar).

===============================================
  FEATURES INCLUDED
===============================================

✓ Responsive navigation with mobile hamburger menu
✓ Smooth scroll animations
✓ Hover effects on buttons and cards
✓ Scroll-to-top button
✓ Active page highlighting in navigation
✓ Modern gradient designs
✓ SEO-friendly semantic HTML
✓ Fast loading and optimized performance
✓ Cross-browser compatible
✓ Accessible design

===============================================
  SEO & KEYWORDS
===============================================

The home page (index.html) includes these optimized keywords:
- "switch hekate" → links to https://hekateswitch.com/
- "nintendo switch signature patches" → links to https://hekateswitch.com/hekate-switch-sigpatches/
- "sigpatches switch update" → links to https://hekateswitch.com/sigpatches-newest-atmosphere-update/

These keywords are naturally integrated into the content paragraphs.

===============================================
  DEPLOYMENT OPTIONS
===============================================

1. GITHUB PAGES (Free):
   - Create a GitHub repository
   - Upload all files
   - Go to Settings → Pages
   - Select main branch and save
   - Your site will be live at: username.github.io/repo-name

2. NETLIFY (Free):
   - Sign up at netlify.com
   - Drag and drop your folder
   - Site deploys instantly
   - Get a custom URL

3. VERCEL (Free):
   - Sign up at vercel.com
   - Connect GitHub repo or upload files
   - Auto-deploy on changes

4. TRADITIONAL HOSTING:
   - Use any web hosting service (Hostinger, Bluehost, etc.)
   - Upload files via FTP
   - Point domain to hosting

===============================================
  BROWSER COMPATIBILITY
===============================================

✓ Chrome (90+)
✓ Firefox (88+)
✓ Safari (14+)
✓ Edge (90+)
✓ Opera (76+)

===============================================
  TROUBLESHOOTING
===============================================

Q: Navigation menu not working on mobile?
A: Check if script.js is properly linked in all HTML files.

Q: Styles not loading?
A: Ensure style.css is in the same folder as HTML files.

Q: Images/Icons not showing?
A: This design uses SVG icons inline, so no external images needed.

Q: Google Form button not working?
A: Check the URL in contact.html and ensure it opens in a new tab.

Q: Download button not redirecting?
A: Verify the download URL in download.html is correct.

===============================================
  CUSTOMIZATION TIPS
===============================================

1. To add more pages:
   - Copy any existing .html file
   - Rename it
   - Update content
   - Add link in navigation (all .html files)

2. To change footer text:
   - Open any .html file
   - Find <footer class="footer">
   - Edit copyright and links

3. To add social media icons:
   - Find footer section
   - Add links with SVG icons (use heroicons.com or fontawesome.com)

4. To modify animations:
   - Open script.js
   - Modify IntersectionObserver settings
   - Adjust timing and effects

===============================================
  PERFORMANCE OPTIMIZATION
===============================================

The website is already optimized, but you can:
1. Minify CSS/JS for production (use online minifiers)
2. Use CDN for fonts if needed
3. Enable browser caching on server
4. Compress images if you add any

===============================================
  SUPPORT & RESOURCES
===============================================

- HTML/CSS Help: https://developer.mozilla.org/
- JavaScript Help: https://javascript.info/
- Icons: https://heroicons.com/
- Colors: https://coolors.co/
- Fonts: https://fonts.google.com/

===============================================
  LICENSE & CREDITS
===============================================

This website template is created for Hekate Switch.
Design inspired by modern web trends and best practices.

Feel free to modify and customize as needed!

===============================================
  CONTACT & CONTRIBUTIONS
===============================================

For questions or improvements:
- GitHub: https://github.com/HekateSwitchh/HekateSwitch
- Website: https://hekateswitch.com/

===============================================

Built with ❤️ for the Nintendo Switch community

Last Updated: 2024

===============================================
