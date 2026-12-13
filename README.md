# OIV Global - Hero Page

This repository contains the main page (Hero Section) for **OIV Global** (International Organization of Volunteers), a platform that connects passionate individuals with volunteering opportunities around the world.

**🔗 Live Demo:** [View Live Project](https://devcacl.github.io/OIV-HERO-PAGE/)

## 🚀 Features

- **Modern & Attractive Design**: Implementation of *glassmorphism*, vibrant gradients, and subtle micro-interactions.
- **Fully Responsive**: Adaptable to mobile devices, tablets, and desktops using CSS Media Queries.
- **Integrated Background Video**: Dynamic visual element in the header (with a fallback poster).
- **Partners Section**: Cleanly displays the institutions that back the organization (with a color effect on hover).
- **Impact Statistics**: Clear visualization of the global reach (volunteers, countries, projects).
- **Accessibility & HTML Semantics**: Use of HTML5 tags and ARIA attributes for better browser interpretation.

## 🛠️ Technologies Used

- **HTML5**: Structure and semantics.
- **CSS3 (Vanilla CSS)**: Styling, Flexbox/Grid layouts, animations, and native CSS variables (Custom Properties).
- **JavaScript (Vanilla)**: Minimal interaction to handle the responsive hamburger menu.
- **Font Awesome**: Iconography.

## 📁 Project Structure

```text
OIVHeroPage 1/
├── index.html              # Main HTML structure
└── assets/
    ├── css/
    │   └── styles.css      # Global stylesheet
    ├── images/             # Logos (including partners) and graphic resources
    └── video/              # Background video files for the hero section (mp4/webm)
```

## 💻 Installation & Usage

Since this is a static Front-end project, no dependencies are required to be installed.

1. Clone the repository:
   ```bash
   git clone https://github.com/devcacl/OIV-HERO-PAGE.git
   ```
2. Navigate to the project directory.
3. Open the `index.html` file in your web browser (or use an extension like *Live Server* in VSCode for auto-reloading).

## 🚀 Deploy on Render

The repo includes a `render.yaml` Blueprint that publishes the repository root as a free Render static site (`oiv-hero-page`). There is no build step and no environment variables.

1. In Render, choose **New > Blueprint** and pick this repository (and the branch that contains `render.yaml`).
2. Confirm the service; there are no variables to fill in.
3. Open the `.onrender.com` URL Render assigns once the deploy finishes.

## 📄 License

This project is licensed under the MIT License.
