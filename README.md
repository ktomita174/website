# Personal Resume Website (GitHub Pages)

This is a single-file resume website for **Kevin Tomita**. It uses Tailwind via CDN, so there’s **no build step**. Just upload and turn on **GitHub Pages**.

## Quick Start

1. Download the ZIP from ChatGPT and unzip it.
2. Create a new GitHub repository (name it like `kevin-resume`).
3. Upload `index.html` to the repo and **Commit**.
4. In the repo go to **Settings → Pages**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` (or `master`) / root
5. Wait a minute, then your site will be live at:
   - `https://YOUR-USERNAME.github.io/kevin-resume`

## Customize your info

Open `index.html` and edit the `profile` object:
```js
const profile = {
  name: "Kevin Tomita",
  title: "Biochemistry + AI | UCSB & Skyline College",
  blurb: "Your short pitch...",
  location: "California, USA",
  links: {
    email: "you@example.com",
    phone: "+1 (555) 555-5555",
    linkedin: "https://www.linkedin.com/in/yourname",
    github: "https://github.com/yourname",
    website: "https://yourdomain.com"
  },
  // ...experience, projects, skills, education
};
```

Then commit the change—your site updates instantly.

## Export a PDF resume

Click **Print / Save as PDF** in the site header to generate a one‑page PDF.

## Optional: Custom domain

1. In repo **Settings → Pages**, add your domain.
2. Create a `CNAME` file in the repo root with only your domain name, e.g.:
```
resume.kevintomita.com
```
3. Point your DNS `CNAME` record to `your-username.github.io`.

## vCard (VCF)

If you want a download button to save your contact to phone:
- Replace `profile.phone` with your number.
- Create a `kevin.vcf` file and link it in the HTML (or keep the alert as-is).

---

Built with ❤️ using HTML + Tailwind CDN.
