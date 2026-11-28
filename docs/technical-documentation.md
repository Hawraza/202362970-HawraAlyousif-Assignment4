Technical Documentation - Assignment 4
1. Project Overview

This is the final version of my personal portfolio web application, built with HTML, CSS, and plain JavaScript.

It brings together the work from all four assignments:

Assignment 1: page structure, sections, and responsive layout
Assignment 2: Show/Hide project details and contact form validation
Assignment 3: external quote API, multi-step validation, visit timer, dark mode, and performance work
Assignment 4: color theme picker (innovation feature), project cleanup, documentation, and presentation

Live Demo: https://hawraza.github.io/202362970-HawraAlyousif-Assignment4/

2. Technologies Used
Technology	Use
HTML5	Page structure and semantic sections (header, main, section, footer)
CSS3	Styling, CSS variables, Flexbox, Grid, media queries, transitions
JavaScript (ES6+)	Interactivity, validation, API requests, and state management
Fetch API + async/await	Loading quotes from an external API
localStorage	Saving the visitor's dark mode and color theme choices
Git, GitHub, GitHub Pages	Version control and deployment
Chrome DevTools, Lighthouse	Testing, debugging, and performance analysis

No frameworks or external libraries are used.

3. Architecture and File Structure
text
202362970-HawraAlyousif-Assignment4/
├── README.md
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── assets/
│   └── images/
│       ├── pentomino-game.png
│       └── clinic-system.png
├── docs/
│   ├── ai-usage-report.md
│   └── technical-documentation.md
├── presentation/
│   ├── slides.pdf
│   └── demo-video.mp4
└── .gitignore
File	Responsibility
index.html	Content and structure: navigation (with the color picker and dark mode button), Home, About Me, Daily Inspiration, Projects, Skills, Contact, and Footer.
css/styles.css	Visual design, organized into commented sections: general styles, navigation, each page section, color themes, dark mode, and responsive rules (last).
js/script.js	All behavior, organized by feature: contact form validation, project details, dark mode, quote API, visit timer, and color themes.
.gitignore	Excludes macOS .DS_Store files from the repository.
How the Theming System Works

All colors used across the site are stored as CSS variables in :root, for example --primary, --primary-dark, --text, and --background. Every component reads its color from these variables.

Two independent states change these variables:

State	Stored on <body> as	Saved in localStorage as
Dark/light mode	class dark-mode	theme = "dark" or "light"
Color theme	attribute data-theme	colorTheme = "lavender", "rose", "mint", or "honey"

Because the two states are stored separately, they combine freely (for example, Mint + dark mode).

4. Innovation Feature: Color Theme Picker
What It Does

Four colored circles in the navigation bar let the visitor choose the site's accent color. The choice changes the buttons, headings, logo, and link hover color, and it is remembered on the next visit.

Theme	--primary (buttons)	--primary-dark (headings, light mode)	--primary-dark (headings, dark mode)
Lavender (default)	#7a6db0	#5f5488	#c9bff0
Rose	#b0577a	#8a3f5c	#f2bfd3
Mint	#2f7d7a	#1f5c5a	#b5e6e3
Honey	#8a6d1f	#6b5418	#f0dca0

The colors are darker versions of the site's pastel palette. They were chosen so that white button text keeps a contrast ratio of at least 4.5:1, which keeps the Accessibility score at 100.

HTML

Each circle is a <button> with a data-theme attribute and an aria-label (for example, aria-label="Rose theme"), because the buttons have no visible text. The circles are grouped in a div with role="group", and they sit with the dark mode button inside .nav-controls.

CSS
body[data-theme="rose"] (and the same for mint and honey) overrides --primary and --primary-dark.
body.dark-mode[data-theme="rose"] (and the others) sets a lighter --primary-dark so headings stay readable on the dark background. This selector is more specific than both body.dark-mode and body[data-theme], so it always wins when both states are active.
.color-option.active draws a ring around the selected circle with box-shadow.
Colors that were previously fixed values (the logo, the navigation link hover color, and the dark mode button hover color) were changed to use the variables so they follow the selected theme.
JavaScript

The applyColorTheme(theme) function:

Checks the value against a list of valid themes. If it is missing or invalid (for example, a first-time visitor), it falls back to "lavender".
Sets document.body.dataset.theme so the CSS applies the theme.
Saves the choice with localStorage.setItem("colorTheme", theme).
Adds the active class and sets aria-pressed="true" on the selected button, and removes them from the others.

The function runs once on page load with the saved value and again whenever a circle is clicked.

5. Features from Previous Assignments
5.1 Dark Mode (State Management)
On load, JavaScript reads localStorage.getItem("theme"). If it is "dark", it adds dark-mode to <body> and shows ☀️ on the button.
On click, classList.toggle("dark-mode") switches the mode, the new value is saved, and the icon changes between 🌙 and ☀️.
body.dark-mode gives the CSS variables darker background values and lighter text values.
5.2 Daily Inspiration (API Integration)
Item	Value
Endpoint	https://dummyjson.com/quotes/random
Method	GET (no API key required)
Fields used	quote, author

The loadQuote() function:

Shows Loading quote... and disables the New Quote button.
Calls fetch() and waits with await.
Throws an error if response.ok is false.
Displays the quote and the author.
On any error, the catch block shows: "Sorry, we couldn't load a quote right now. Please try again later."
The finally block enables the button again.
5.3 Contact Form Validation (Complex Logic)

The form is checked step by step. The first failed rule shows its message and stops with return.

Step	Rule	Check
1	No empty fields	Each trimmed value is compared with ""
2	Name has letters only, at least 2	/^[A-Za-z؀-ۿ\s]{2,}$/ (English and Arabic letters)
3	Valid email format	/^[^\s@]+@[^\s@]+\.[^\s@]+$/
4	Message has at least 10 characters	message.length < minMessageLength

When all rules pass, a personalized message is shown (Thank you, <name>! ...) and the form is reset. A helper function, showFormMessage(text, type), displays all messages to avoid repeated code. The form uses novalidate so the custom messages are always used, and the name and email fields use autocomplete.

5.4 Visit Timer

setInterval() increases a counter every second. formatTime() uses Math.floor() and % to split the total into minutes and seconds, and the ternary operator chooses singular or plural words (1 second / 2 seconds).

5.5 Project Details

Each Show Details button toggles the show class on the next element (nextElementSibling) and changes its own text between Show Details and Hide Details.

6. Error Handling
Situation	What the user sees
Quote API fails or there is no internet	A friendly error message in the quote card; the rest of the site keeps working
Invalid contact form input	A specific message for the first rule that failed
Missing or invalid saved color theme	The site falls back to the default Lavender theme
First visit (nothing saved yet)	Light mode and the Lavender theme are used by default
7. Performance
Optimization	Details
Small images	Project screenshots are 9 KB and 66 KB
Lazy loading	Project images use loading="lazy"
No libraries	Plain HTML, CSS, and JavaScript only
Script at end of body	Page content appears before JavaScript runs
Inline favicon	SVG icon written in the HTML, so no extra file request
No duplicate code	Repeated CSS rules were combined; repeated form message code uses one function
Clean repository	.DS_Store files removed and ignored
Lighthouse Results (deployed site)
Category	Score
Performance	99-100
Accessibility	100
Best Practices	100
SEO	100

The remaining Lighthouse suggestions (cache lifetimes and server response time) depend on GitHub Pages server settings and cannot be changed from the project code.

8. Accessibility
Semantic structure with a <main> landmark
aria-label on icon-only buttons (dark mode and color circles)
aria-pressed shows which color theme is selected
All theme colors meet a contrast ratio of at least 4.5:1
Meta description for search engines
autocomplete on the name and email fields
9. Responsive Design and Compatibility

The layout uses CSS Grid, Flexbox, and media queries:

Screen	Breakpoint	Layout
Desktop	above 900px	Two-column projects, three-column skills
Tablet	up to 900px	Two-column skills, smaller gaps
Mobile	up to 600px	Stacked navigation, single-column cards

Tested in:

Google Chrome (macOS)
Safari (macOS)
Chrome DevTools device mode (iPhone)
10. Testing
Feature	Test	Result
Color themes	Each of the 4 circles changes buttons, headings, and logo	✅
Color themes	Selected circle shows a ring	✅
Color themes	Theme is kept after refresh	✅
Color themes + dark mode	All 4 themes are readable in dark mode	✅
Dark mode	Toggle switches mode and icon, and the mode is kept after refresh	✅
Quote API	Quote loads on page load and on New Quote	✅
Contact form	Empty fields, invalid name, invalid email, short message, valid input	✅
Visit timer	Counts seconds and switches to minutes	✅
Project details	Show/Hide on both cards	✅
Responsive	Desktop, tablet, and mobile layouts	✅
Browsers	Chrome and Safari	✅
Console	No errors on the deployed site	✅
Lighthouse	99-100 in all categories	✅
11. Code Quality
Consistent 4-space indentation, formatted with VS Code Format Document, with Format On Save enabled
CSS organized into commented sections, with responsive rules last
JavaScript organized by feature, with comments explaining each part
Clear, descriptive names (for example, applyColorTheme, showFormMessage, loadQuote)
No unused code, broken links, or console errors
12. Challenges and Solutions
Challenge	Solution
Combining color themes with dark mode	Stored the two states separately (a class and a data attribute) and used a more specific selector (body.dark-mode[data-theme]) for the combined case
Logo stayed white in dark mode	An older dark mode rule forced the logo to --text. Removing the logo from that rule let it follow the theme.
Browser showed an old CSS version	A hard refresh (Cmd + Shift + R) loaded the updated file
Keeping accessibility at 100 with new colors	Chose darker versions of the pastel colors and checked their contrast ratios
13. Version Control and Deployment
Each step was committed separately with a clear message.
Commits that contain AI-assisted code include Assisted-by: Claude (Opus 5.5).
The site is deployed with GitHub Pages from the main branch.