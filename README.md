# Hawra Alyousif - Personal Portfolio (Assignment 4)

## Project Description

This is my personal portfolio web application, built with HTML, CSS, and JavaScript. It is the final version of the portfolio developed across Assignments 1 to 4.

The website introduces me, shows my projects and skills, displays a daily inspiration quote from an external API, and includes a contact form. Visitors can personalize the site by choosing light or dark mode and one of four color themes, and their choices are remembered.

**Live Demo:** https://hawraza.github.io/202362970-HawraAlyousif-Assignment4/

## Features

### Website Sections

- **Home:** a short introduction
- **About Me:** background and interests
- **Daily Inspiration:** a random quote loaded from an external API
- **Projects:** two Java projects with screenshots and Show/Hide Details buttons
- **Skills:** my technical skills
- **Contact:** a contact form with step-by-step validation
- **Footer:** a timer showing how long the visitor has been on the site

### Interactive Features

| Feature | Description |
|---|---|
| 🎨 Color themes (new in Assignment 4) | Choose Lavender, Rose, Mint, or Honey. The buttons, headings, and logo change color, and the choice is saved. |
| 🌙 Dark mode | Switch between light and dark mode. The choice is saved and works with every color theme. |
| 💬 Daily Inspiration | Loads a random quote from the DummyJSON Quotes API, with a loading message and a friendly error message if the request fails. |
| ✉️ Contact form validation | Checks for empty fields, letters-only names, a valid email format, and a minimum message length before accepting the form. |
| ⏱️ Visit timer | Shows how long the visitor has been on the site in seconds and minutes. |
| 📂 Project details | Show/Hide Details buttons reveal more information about each project. |
| 📱 Responsive design | Layout adapts to desktop, tablet, and mobile screens. |

### Quality

- Lighthouse scores: **99-100** in Performance, Accessibility, Best Practices, and SEO
- No console errors
- Tested in Chrome, Safari, and mobile view

## User Guide

1. **Navigate:** use the links in the top bar (Home, About, Projects, Skills, Contact) to jump to any section.
2. **Choose a color theme:** click one of the four colored circles in the top bar. A ring shows the selected color.
3. **Switch dark/light mode:** click 🌙 for dark mode or ☀️ for light mode.
4. **Get a new quote:** click **New Quote** in the Daily Inspiration section.
5. **View project details:** click **Show Details** on a project card, and **Hide Details** to close it.
6. **Send a message:** fill in your name, email, and message, then click **Send Message**. If something is missing or invalid, a message explains what to fix.

Your color theme and dark/light mode choice are saved in your browser, so they stay the same when you come back.

## How to Run Locally

### Requirements

- A modern web browser (Chrome, Safari, Firefox, or Edge)
- An internet connection (only needed for the Daily Inspiration quote)

No installation, build step, or server is required.

### Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/Hawraza/202362970-HawraAlyousif-Assignment4.git
   ```
   Or on GitHub click **Code → Download ZIP** and extract the folder.
2. Open the project folder.
3. Double-click `index.html` to open it in your browser.

## Project Structure

```text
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
```

## Technologies Used

- HTML5
- CSS3 (CSS variables, Flexbox, Grid, media queries)
- JavaScript (Fetch API, async/await, localStorage, regular expressions)
- DummyJSON Quotes API
- Git, GitHub, and GitHub Pages

## Presentation

- Slides: [`presentation/slides.pdf`](presentation/slides.pdf)
- Demo video: [`presentation/demo-video.mp4`](presentation/demo-video.mp4)

## AI Usage Summary

I used **Claude (Opus 5.5)** as an AI assistant. It helped me plan the features, suggested and explained code, reviewed my formatting and Lighthouse results, and drafted the documentation and presentation slides. I applied every change myself step by step, made the final design decisions, and tested each feature.

For full details, see [`docs/ai-usage-report.md`](docs/ai-usage-report.md).

## Documentation

For technical details about how each feature works, see [`docs/technical-documentation.md`](docs/technical-documentation.md).

## Development Journey

| Assignment | Focus |
|---|---|
| 1 | Basic portfolio structure and responsive design |
| 2 | Interactivity: project details and form validation |
| 3 | Quote API, multi-step validation, visit timer, dark mode, and performance |
| 4 | Color themes, final polish, documentation, and presentation |

## Author

Hawra Alyousif
Computer Science Student