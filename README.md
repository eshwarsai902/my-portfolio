# Eshwar Sai: Personal Portfolio

A single-page portfolio for Naragani Eshwar Sai, a second-year B.Tech Information Technology student in Hyderabad. It is a first project and is still in progress.

## Features

- Light and dark themes that follow your device, with a toggle that remembers your choice
- Responsive layout for desktop, tablet and mobile, with a mobile menu
- Original network artwork made with CSS
- Smooth scrolling, hover effects and light animation
- Skip link, visible keyboard focus and reduced-motion support
- Contact section that appears only when you add a link

## Technologies used

- HTML
- CSS
- JavaScript (no libraries, no build step)

## File structure

```
.
├── index.html   # Page content, styles and script
└── README.md    # This guide
```

## Run locally

1. Download and unzip the files.
2. Double-click `index.html`. It opens in your browser.

To edit, open the folder in Visual Studio Code, change `index.html`, save, and refresh the browser.

Use an up-to-date browser (Chrome, Edge, Firefox or Safari). Older browsers may not show the colours correctly.

## Customise

Search `index.html` for `EDIT` to find the main places to change.

| To change | Where |
| --- | --- |
| Name | `<title>`, description, brand link, hero heading, footer |
| Introduction | `ABOUT` section |
| Education | `EDUCATION` section |
| Skills | `SKILLS AND TOOLS` section (one `<li>` per skill) |
| Projects | Copy the `<article class="project">` block |
| Colours | `COLOURS` block at the top of `<style>`, written as `light-dark(light, dark)` |
| Email, GitHub, LinkedIn | `LINKS` object at the top of `<script>` |

Example:

```js
const LINKS = {
  email: "",
  github: "https://github.com/your-username",
  linkedin: ""
};
```

Replace `your-username` with your real username. Only add an email address that you are happy to make public.

## Publish with GitHub

**Using the website**

1. Sign in at github.com and create a new repository, for example `portfolio`.
2. Choose **uploading an existing file** (or **Add file > Upload files**).
3. Upload `index.html` and `README.md`, then commit.

**Using Git**

Run these inside the project folder, replacing `your-username`:

```bash
git init
git add index.html README.md
git commit -m "Add portfolio website"
git branch -M main
git remote add origin https://github.com/your-username/portfolio.git
git push -u origin main
```

## Deploy with Vercel

1. Sign in at vercel.com with your GitHub account.
2. Select **Add New > Project** and import your repository.
3. Set **Framework Preset** to **Other**. Leave the build command and output directory empty.
4. Select **Deploy**.

Vercel then gives you a public link. Later pushes to GitHub update the site automatically.
