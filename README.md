# Ivy Africa Website

[![Website](https://img.shields.io/badge/Website-Live-green)](https://ivyafrica.co.za)
[![BEE Level 1](https://img.shields.io/badge/BEE%20Level%201-100%25%20Black%20Owned-green)](https://ivyafrica.co.za)
[![Built](https://img.shields.io/badge/Built-2026-blue)](https://ivyafrica.co.za)

> **Technology Solutions & Certifications for Southern Africa**
> 
> 100% Black Owned — BEE Level 1 Certified | Founded 2016 | Bloemfontein, Free State

---

## 🌐 Live Site

**Primary Domain:** [https://ivyafrica.co.za](https://ivyafrica.co.za)

**GitHub Pages:** [https://yourusername.github.io/ivyafrica-website](https://yourusername.github.io/ivyafrica-website)

---

## 📁 Site Structure

```
ivyafrica-website/
├── index.html              # Homepage — 7 divisions, hero, stats
├── training.html           # Certifications — 25 courses, 4 vendors
├── technology.html         # B2B Technology Solutions
├── education.html          # Education Division
├── smme.html               # SMME Support
├── consultancy.html        # Consultancy Services
├── innovation.html         # Innovation Lab
├── ai.html                 # AI & Emerging Tech
├── contact.html            # Contact page with form
├── about.html              # About Us
├── careers.html            # Careers (placeholder)
├── news.html               # News & Blog (placeholder)
├── partners.html           # Partners (placeholder)
├── logo.png                # Ivy Africa logo
├── image.png               # Ivy icon for scroll progress
├── README.md               # This file
└── .github/
    └── workflows/
        └── deploy.yml      # Auto-deploy to GitHub Pages
```

---

## 🚀 Quick Start (GitHub Pages)

### Step 1: Create a New Repository

1. Go to [github.com/new](https://github.com/new)
2. Name it: `ivyafrica-website`
3. Make it **Public**
4. Click **Create repository**

### Step 2: Upload Files

**Option A — Drag & Drop (Easiest)**
1. Download all files from this repo
2. Go to your new GitHub repo
3. Click **"Add file" → "Upload files"**
4. Drag all HTML files + logo.png + image.png
5. Commit with message: `Initial site upload`

**Option B — Command Line**
```bash
# Clone your new repo
git clone https://github.com/YOUR_USERNAME/ivyafrica-website.git
cd ivyafrica-website

# Copy all site files here
# Then push
git add .
git commit -m "Initial site upload"
git push origin main
```

### Step 3: Enable GitHub Pages

1. Go to **Settings** → **Pages** (left sidebar)
2. Under **Source**, select **Deploy from a branch**
3. Select **main** branch, **/ (root)** folder
4. Click **Save**
5. Wait 1-2 minutes
6. Your site is live at: `https://yourusername.github.io/ivyafrica-website`

### Step 4: Add Your Custom Domain

1. In GitHub Pages settings, enter: `www.ivyafrica.co.za`
2. Go to your domain registrar (DNS.co.za / Namecheap / Afrihost)
3. Add these DNS records:

| Type | Host | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | yourusername.github.io |

4. Back in GitHub, check **"Enforce HTTPS"**
5. Wait up to 24 hours for DNS propagation

---

## 🔄 Making Updates

After your initial upload, updating is easy:

```bash
# Edit files locally, then:
git add .
git commit -m "Updated training prices"
git push origin main
```

GitHub Pages will **automatically redeploy** your site within 1-2 minutes.

---

## 🛠️ Customisation Checklist

Before going live, update these:

- [ ] Replace `logo.png` with your actual Ivy Africa logo
- [ ] Replace `image.png` with your Ivy icon
- [ ] Update email: `info@ivyafrica.co.za`
- [ ] Update phone: `+27 51 483 4567`
- [ ] Update address in `contact.html` if changed
- [ ] Add Google Analytics tracking code
- [ ] Add Meta Pixel for Facebook/Instagram ads
- [ ] Verify all course prices are current
- [ ] Test contact form submission
- [ ] Test all internal links
- [ ] Test on mobile devices

---

## 📊 Analytics Setup

Add this before `</head>` in `index.html`:

```html
<!-- Google Analytics 4 -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

---

## 🤝 Integrations

| Feature | Tool | Setup |
|---------|------|-------|
| Contact Forms | Formspree | Replace form action with your Formspree URL |
| Live Chat | Tidio | Add Tidio script before `</body>` |
| Booking | Calendly | Link CTA buttons to your Calendly URL |
| Payments | PayFast | Add PayFast form to course pages |
| Newsletter | Mailchimp | Embed Mailchimp signup form |

---

## 📞 Support

- **Email:** info@ivyafrica.co.za
- **Phone:** +27 51 483 4567
- **Address:** Bloemfontein, Free State, South Africa

---

## 📄 License

© 2026 Ivy Africa. All rights reserved.

---

*Built with ❤️ for Africa. 100% Black Owned — BEE Level 1.*
