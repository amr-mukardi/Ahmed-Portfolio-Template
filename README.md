<div align="center">

![Ahmed Portfolio Template](assets/cover.png)

# Ahmed Portfolio Template

A modern, responsive and **bilingual (English / Arabic)** portfolio website template for accountants and other professionals, with a working contact form.

**[Live Demo](https://ahmed-portfolio-template.vercel.app)** · **[Customize it for me](https://wa.me/967737168038)**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?logo=vercel&logoColor=white)

</div>

---

## Live Demo

https://ahmed-portfolio-template.vercel.app

## Preview

![Live preview on desktop and mobile](Screenshots/live-preview.png)

| Desktop | Mobile | Arabic (RTL) |
| :---: | :---: | :---: |
| <img src="Screenshots/desktop.png" width="360"> | <img src="Screenshots/mobile.png" width="130"> | <img src="Screenshots/mobile-arabic.png" width="130"> |

More screenshots (full pages, Arabic version, contact form, call to action) are in the [`Screenshots`](Screenshots) folder.

## Features

- Fully responsive layout (mobile, tablet, desktop)
- English / Arabic with one-click switch and full RTL support
- Professional profile photo frame (gradient ring, never touches the edges)
- Hero buttons keep the same layout in English and Arabic (stacked on phones, side by side on larger screens)
- **Download CV** button that downloads `assets/resume.pdf`
- Working contact form powered by [Web3Forms](https://web3forms.com) (spam protected, bilingual status messages)
- Animated skill bars, collapsible experience cards and smooth scrolling
- Print / Save as PDF button that expands every section
- SEO ready: meta tags, Open Graph / Twitter cards, favicon set, web manifest, `robots.txt` and `sitemap.xml`
- No build step: plain HTML + Tailwind CSS (CDN) + vanilla JavaScript

## Project Structure

```
.
├── index.html            # The whole website (HTML, translations and JS)
├── assets/
│   ├── profile.png       # Profile photo
│   ├── resume.pdf        # CV downloaded by the "Download CV" button
│   ├── logo.svg / logo.png            # AM logo for light backgrounds
│   ├── logo-white.svg / logo-white.png # AM logo for dark backgrounds
│   ├── og-image.png      # Social sharing image (1200x630)
│   ├── cover.png         # README cover
│   └── icon-*.png        # App icons
├── Screenshots/          # Desktop / mobile previews (EN + AR)
├── favicon.ico / favicon.svg / favicon.png / apple-touch-icon.png
├── site.webmanifest
├── robots.txt / sitemap.xml
├── vercel.json
└── README.md
```

## Run Locally

No installation needed. Open `index.html` in your browser, or serve the folder:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Customize

1. **Texts:** every text lives in the `translations` object (`en` and `ar`) inside `index.html`.
2. **Photo:** replace `assets/profile.png`. To re-frame it, tweak `--photo-zoom`, `--photo-pos` and `--photo-origin` in the `.profile-photo` CSS rule.
3. **CV:** replace `assets/resume.pdf` (keep the file name or update the link in the hero section).
4. **Contact form:** get a free access key at [web3forms.com](https://web3forms.com) and replace the value of the hidden `access_key` input in `#contactForm`.
5. **Links, SEO and domain:** update the `canonical`, `og:url`, `og:image` and `twitter:image` tags in the `<head>`, plus `robots.txt` and `sitemap.xml`.

## Deploy

**GitHub**

```bash
git init
git add .
git commit -m "Initial commit: Ahmed Portfolio Template"
git branch -M main
git remote add origin https://github.com/<your-username>/ahmed-portfolio-template.git
git push -u origin main
```

**Vercel**

1. Go to [vercel.com/new](https://vercel.com/new) and import the GitHub repository.
2. Framework preset: **Other**. Leave build command and output directory empty.
3. Click **Deploy**. Set the project name to `ahmed-portfolio-template` to get `https://ahmed-portfolio-template.vercel.app`.

## Need This Template Customized?

I can customize this template for you (your name, photo, content, colors, Arabic / English versions) or design a **fully custom personal website** for your brand.

- WhatsApp: [+967 737 168 038](https://wa.me/967737168038)
- Email: [amralmukardi@gmail.com](mailto:amralmukardi@gmail.com)

## Credits

Template designed by **AMR AL-MUKARDI** (عمرو المكردي).

The name, photo, experience and other details inside the template are sample content.

## License

Released under the [MIT License](LICENSE).
