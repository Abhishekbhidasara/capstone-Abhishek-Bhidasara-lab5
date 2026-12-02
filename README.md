SkillHub -- Online Learning Platform
Project Theme
SkillHub is a responsive online learning platform landing page. Its
theme is simple, beginner-friendly online education, where visitors can
explore course categories, view featured courses, compare membership
plans, and contact the platform.
Project Description
The website is built using HTML5 and CSS3. It contains the following
sections:
1. Navigation bar -- Displays the SkillHub logo, navigation links
   (Home, Courses, Pricing, Contact), and Login and Sign Up links.
2. Hero section -- Introduces the platform with a headline, short
   description, course search field, and Find Courses button.
3. Popular Categories -- Shows six learning categories:
   Development, Design, Business, Language, Music, and Science.
4. Featured Courses -- Displays three course cards for Web
   Development, Graphic Design, and Data Analytics, including a short
   description, rating, price, and Enroll Now button.
5. Student Reviews -- Shows three sample student testimonials.
6. Pricing -- Presents Free, Pro, and Premium plans with their
   prices and included features.
7. Contact Us -- Provides a form for a visitor's name, email
   address, and message.
8. Footer -- Displays the copyright notice and section names.
Responsive Design
The layout uses CSS Flexbox and CSS Grid, with media queries to adapt
the page to different screen sizes.
Breakpoints
- Desktop: Above 768px -- The main content grids use three
  columns, while the Popular Categories grid uses six columns.
- Tablet: 768px and below -- The main grids change to two columns,
  categories change to three columns, the navigation bar stacks
  vertically, and the hero heading becomes smaller.
- Mobile: 480px and below -- The content grids and category cards
  become single-column, navigation links can wrap and center, and the
  hero heading becomes smaller.
Main Layout Techniques
- Flexbox is used for the navigation bar and the contact form
  layout.
- CSS Grid is used for course cards, category cards, reviews, and
  pricing cards.
- Media queries (max-width: 768px and max-width: 480px)
  provide tablet and mobile layouts.
- box-sizing: border-box makes element sizing easier to manage.
- max-width helps limit the width of the contact form.
- object-fit: cover keeps course images fitted within their
  cards.
- Hover transitions and transforms add a small lift effect to
  category, course, and pricing cards.
How to Open the Project Locally
1. Keep the HTML file and CSS file in the same folder.
2. Make sure the HTML file links to the stylesheet correctly. In the
   supplied project, the HTML currently uses:
   <link rel="stylesheet" href="styele.css">
   Keep the CSS filename as styele.css, or rename it to style.css
   and update the link in the HTML accordingly.
3. Open the HTML file (currently named inddex.html) in a web browser
   such as Chrome or Edge. You can double-click the file, or
   right-click it and choose Open with.
4. If you use VS Code, open the project folder and launch the HTML file
   with a local preview extension such as Live Server.
GitHub Pages (Optional)
To publish the project using GitHub Pages:
1. Create a GitHub repository and upload the HTML and CSS files.
2. For the simplest GitHub Pages setup, rename the HTML file to
   index.html (GitHub Pages looks for this default entry file).
3. In the repository, open Settings → Pages.
4. Under the build and deployment section, choose the branch you want
   to publish (usually main) and the root folder (/), then save.
5. After GitHub Pages publishes the site, the repository's Pages
   section will show the live website URL. Add that URL here:
Live demo: http://127.0.0.1:5500/capstone/inddex.html
Technologies used: HTML5, CSS3, Flexbox, CSS Grid, and responsive
media queries.
