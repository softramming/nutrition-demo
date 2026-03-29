# ✦ Nutritionist & Dietitian Website Template
### By Skiltec.org

A complete, professional website template for registered dietitians, nutrition coaches, and gut health practitioners.  
**Zero coding required — edit one file, your entire site updates instantly.**

---

## 🚀 Quick Start

1. Download and unzip the template
2. Open `config.json` in any text editor (Notepad, TextEdit, VS Code)
3. Replace the sample content with your business details
4. Open `index.html` in your browser to preview
5. Upload both files to your hosting (GitHub Pages, Netlify, or any web host)

---

## 🎨 Color Themes

In `config.json`, find `"preset"` and change it to one of these:

| Preset | Look | Best for |
|---|---|---|
| `blush` | Rose pink | Warm, nurturing, feminine brands *(default)* |
| `sage` | Soft green | Natural, holistic, plant-based focus |
| `ocean` | Deep blue | Clinical, professional, evidence-based brands |
| `gold` | Warm amber | Luxury, premium, high-ticket coaching |
| `lavender` | Soft purple | Mindful eating, spiritual wellness, holistic |
| `midnight` | Dark forest | Bold, editorial, modern aesthetics |

```json
"theme": {
  "preset": "blush"
}
```

> **Tip:** Your clients can also switch themes live using the ◑ button in the bottom-right corner of the preview.

---

## ✏️ Customising Your Content

All content lives in **`config.json`**. Here's what each section does:

### `site` — Core business info
```json
"site": {
  "title": "Your Business Name",
  "logo": "Your Logo Text",
  "tagline": "Short tagline",
  "bookingLink": "https://calendly.com/yourbusiness",
  "bookingLabel": "Book a free call"
}
```

### `home.hero` — Your front page
- `badge` — Your credentials/location tag (e.g. "Registered Dietitian · Austin, TX")
- `headline` — Split into 2 lines using `\n`
- `stats` — Three trust numbers (clients helped, years of experience, rating)

### `services.items` — Your programs
Up to 5–6 programs. Each needs:
- `icon` — A symbol (◎ ◈ ◇ ◉ ◆ ◐)
- `title` — Program name
- `description` — 2–3 sentences
- `duration` — e.g. `"12 weeks"`
- `sessions` — e.g. `"12 sessions"`
- `price` — e.g. `"From $1,800"`
- `includes` — List of what's included

### `about` — Your story
- `name` — Your full name and credentials (e.g. "Naomi Chen, RD")
- `role` — Your title
- `bio1` — First paragraph (shown prominently in serif)
- `bio2` + `bio3` — Additional paragraphs
- `credentials` — 4 certifications or achievements
- `values` — 3 core values with icon, label, and description

### `testimonials.items` — Client reviews
Up to 6 reviews. Each needs name, location, role, star rating (1–5), text, and program name.

### `blog.posts` — Blog/journal articles
Up to 6 posts. Title, excerpt, date, read time, and tag.

### `contact` — How to reach you
Address, phone, email, business hours, and social media links (leave blank `""` to hide).

---

## 📸 Adding Your Real Photo

To show your actual photo in the About section:

1. Add your photo to the folder, name it `photo.jpg`
2. In `index.html`, find both lines that say:
   ```html
   <div class="about-img-placeholder" ...>🌱</div>
   ```
3. Replace each with:
   ```html
   <img src="photo.jpg" style="width:100%;aspect-ratio:4/5;object-fit:cover;border-radius:12px;" />
   ```

---

## 📄 Pages Included

| Page | What it contains |
|---|---|
| **Home** | Hero, programs preview, about teaser, testimonials, CTA |
| **About** | Full bio, credentials, values, philosophy |
| **Programs** | All programs with full details and pricing |
| **Testimonials** | All client reviews |
| **Blog** | Journal/article listing |
| **Contact** | Contact form, details, hours, social links |

---

## 🌐 Going Live (Free Options)

### Option A — GitHub Pages (Recommended)
1. Create a free account at [github.com](https://github.com)
2. Create a new repository
3. Upload `index.html` and `config.json`
4. Go to Settings → Pages → Enable GitHub Pages
5. Your site is live at `https://yourusername.github.io/reponame`

### Option B — Netlify (Drag & drop)
1. Go to [netlify.com](https://netlify.com) and create a free account
2. Drag your project folder onto the Netlify dashboard
3. Live instantly with a free subdomain

### Option C — Custom Domain
Buy a domain at Namecheap (~$10/year) and connect to Netlify or GitHub Pages.

---

## 💡 Niche Customisation Tips

This template works beautifully for:
- **Gut health specialists** — Update hero headline to focus on bloating/digestion
- **Hormone & PCOS coaches** — Swap services to cycle syncing, hormone testing, PCOS programs
- **Intuitive eating counselors** — Remove pricing-heavy language, focus on freedom & peace
- **Sports nutritionists** — Change stats to athletes coached, competitions supported
- **Postpartum nutritionists** — Add postpartum recovery focus to hero and bio

---

## 💬 Need Help?

Your template was personalised by the Skiltec.org team.  
For questions, reach out via your order message thread at **skiltec.org**

---

*Template by Skiltec.org — Built for real women running real businesses.*
