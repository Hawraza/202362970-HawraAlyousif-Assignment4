# AI Usage Report - Assignment 4

## Tools Used & Use Cases

I used **Claude (Opus 5.5)** by Anthropic as an AI assistant during Assignment 4.

I used the same conversation that I started in Assignment 3. The Assignment 4 work in that conversation starts on 2026-11-26, when I shared the Assignment 4 instructions.

Claude suggested code and explained it step by step. I applied every change myself in VS Code, tested it, and committed each step separately.

### Planning

Claude compared the Assignment 4 requirements with my Assignment 3 portfolio and listed what was still needed: an innovation feature, final polish, documentation, and the presentation. It suggested three ideas for the innovation feature: an Arabic/English language switch, a color theme picker, and a small Pentomino puzzle game. Claude recommended the language switch, but I chose the **color theme picker** because it fits my pastel design and builds on the dark mode I already made.

### Code Generation

Claude suggested the HTML, CSS, and JavaScript for the color theme picker:

- Four color buttons in the navigation bar with `aria-label` attributes
- CSS variables for each theme, plus lighter heading colors for each theme in dark mode
- A JavaScript function that applies the theme, saves it in `localStorage`, marks the selected button, and falls back to the default theme if the saved value is invalid

### Debugging

- After adding the themes, the logo did not change color in dark mode. Claude explained that an older dark mode rule from Assignment 3 forced the logo to white, and suggested removing the logo from that rule.
- The theme still did not appear at first. Claude suggested a hard refresh, which showed the problem was the browser using an old version of the CSS file.
- Earlier, the circles appeared as plain white buttons. Claude explained that I was viewing the deployed site, which did not have the new CSS yet.

### Code Review and Project Cleanup

Claude noticed that macOS `.DS_Store` files were committed to the repository. It suggested adding them to `.gitignore` and removing them with `git rm --cached`.

### Documentation Support

Claude drafted the README, this report, and the technical documentation based on the features in my project. I reviewed the drafts against my actual project.

### Presentation

- **Slides:** Claude created the slide deck (layout, design, and text) based on my project and on my answers about my motivation and future plans. I reviewed every slide and asked for changes, for example to describe my ChatGPT use in Assignments 1–2 in more detail. I exported the final deck as `presentation/slides.pdf`.
- **Script:** Claude drafted speaker notes for each slide. I used them as a guide for what to say in the video.
- **Voice-over and video:** I recorded the video myself with macOS screen recording, using my own voice. No AI was used for the voice-over or for video editing.

## Benefits & Challenges

### Benefits

- Building the feature in small steps (HTML, CSS, JavaScript) with a commit after each step made it easy to find problems.
- I learned how to design a theme system that works together with dark mode.
- AI helped me find the cause of bugs quickly, such as the old dark mode rule that affected the logo.
- Claude checked color contrast so the new colors kept the Accessibility score at 100.

### Challenges and Limitations

- At one point I lost track of what we were building, and I had to ask for the overall plan again before continuing.
- Some problems were not code problems (browser cache, viewing the deployed site instead of the local file), so I had to test carefully to understand what was happening.
- The AI's first recommendation for the innovation feature (language switch) was not my final choice. I had to decide which idea fit my project and my time best.

## Learning Outcomes

- How to build a theme system with CSS variables and `data-*` attributes
- How CSS specificity decides which rule wins (for example, `body.dark-mode[data-theme="rose"]` over `body.dark-mode`)
- How to manage two independent states in `localStorage`
- How to validate saved data and use a default value
- How `aria-label` and `aria-pressed` make icon-only buttons accessible
- How to keep a repository clean with `.gitignore` and `git rm --cached`
- That browser caching can hide changes, and how a hard refresh fixes it

## Responsible Use & Modifications

- I chose the innovation feature myself and did not follow the AI's first recommendation.
- I applied every change manually in small steps instead of copying whole files.
- I tested each feature after adding it: all four themes in light and dark mode, saving after refresh, mobile view, Lighthouse (99-100 in all categories), and the console (no errors).
- Commits that contain AI-assisted code include `Assisted-by: Claude (Opus 5.5)`.
- I can explain how each feature works.

## Usage Log

| ID | Tool (model) | Date | Purpose | Files affected | What you changed and how you verified it |
|----|--------------|------|---------|----------------|------------------------------------------|
| C01 | Claude (Opus 5.5) | 2026-11-26 to 2026-11-28 | Plan Assignment 4; set up the repository; build the color theme picker; remove `.DS_Store` files; debug theme colors in dark mode; review Lighthouse and console results; draft documentation | index.html, css/styles.css, js/script.js, .gitignore, README.md, docs/technical-documentation.md, docs/ai-usage-report.md | I chose the color theme picker instead of the AI's recommended language switch. I applied each change myself and committed after every step. I tested all four themes in light and dark mode, saving after refresh, and mobile view. I ran Lighthouse on the deployed site (99-100 in all categories) and confirmed there were no console errors. I reviewed the documentation drafts against my project. |
| A01 | Claude (Opus 5.5) | 2026-11-28 | Presentation slide deck and speaker notes | presentation/slides.pdf | Claude built the deck from my project and my answers about my motivation and future plans. I reviewed every slide, asked for the AI slide to describe my ChatGPT use in Assignments 1–2, checked that all information is correct, and used the speaker notes as a guide when recording the video. |

## Declaration

Name: Hawra Alyousif
Student ID: 202362970
Date: 2026-11-28

I declare that this report and the attached evidence document all of my AI use in this assignment, with complete and unedited conversations, and that I understand and can explain all the code I submitted. I understand that undeclared AI use or a false declaration will be treated as plagiarism according to KFUPM regulations.