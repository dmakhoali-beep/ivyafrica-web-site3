# Ivy Africa Website — Deployment Guide

## 📁 Site Structure

```
ivyafrica.co.za/
├── index.html              # Homepage (7 divisions, hero, stats, partners)
├── training.html           # Certifications (25 courses, 4 vendors, currency toggle, Chinese language)
├── technology.html         # B2B Technology Solutions (6 categories, 6 industries, case studies)
├── education.html          # Education Division (K12, TVET, Higher Ed, SACE courses)
├── smme.html               # SMME Support (3 pricing tiers, benefits)
├── consultancy.html        # Consultancy (6 services, 4-step process)
├── innovation.html         # Innovation Lab (R&D, pilots, partnerships)
├── ai.html                 # AI & Emerging Tech (6 solutions, 4 training programmes)
├── contact.html            # Contact page (form, details, map placeholder)
├── about.html              # About Us (story, values, team)
├── careers.html            # Careers (placeholder)
├── news.html               # News & Blog (placeholder)
├── partners.html           # Partners (placeholder)
├── logo.png                # Your Ivy Africa logo (add this)
├── image.png               # Ivy icon for scroll progress (add this)
└── README.md               # This file
```

---

## 🚀 Deployment Options

### Option 1: Supabase (Recommended for Full-Stack)

Supabase offers **free static hosting** via Supabase Storage + Edge Functions.

**Step 1: Create Supabase Project**
```bash
# Install Supabase CLI
npm install -g supabase

# Login
supabase login

# Create new project (or use existing)
supabase projects create ivyafrica-website
```

**Step 2: Upload to Supabase Storage**
```bash
# Create a storage bucket for static hosting
# Go to Supabase Dashboard → Storage → New Bucket
# Name: "website" → Public: ON

# Upload all HTML files via Dashboard or CLI
supabase storage cp ./index.html supabase-website/index.html
supabase storage cp ./training.html supabase-website/training.html
# ... upload all files
```

**Step 3: Enable Custom Domain**
```
Supabase Dashboard → Settings → API → Custom Domain
Add: www.ivyafrica.co.za
Verify DNS records
```

**Step 4: Set Up Edge Functions (for form handling)**
```bash
# Create contact form handler
supabase functions new contact-form

# Deploy
supabase functions deploy contact-form
```

**Pros:** Free tier, PostgreSQL backend, auth ready, African-friendly CDN
**Cons:** Custom domain requires paid plan ($25/month)

---

### Option 2: Netlify (Easiest Static Hosting)

**Step 1: Install Netlify CLI**
```bash
npm install -g netlify-cli
```

**Step 2: Deploy**
```bash
# Navigate to your site folder
cd ivyafrica-site

# Deploy
netlify deploy --prod --dir .

# Or drag-and-drop folder at netlify.com
```

**Step 3: Custom Domain**
```
Netlify Dashboard → Domain Settings → Add Custom Domain
Enter: ivyafrica.co.za
Update DNS: Point A record to Netlify IP
```

**Pros:** Free SSL, form handling, branch previews, global CDN
**Cons:** Bandwidth limits on free tier (100GB/month)

---

### Option 3: Vercel (Best for Performance)

**Step 1: Install Vercel CLI**
```bash
npm install -g vercel
```

**Step 2: Deploy**
```bash
vercel --prod
```

**Step 3: Custom Domain**
```
Vercel Dashboard → Project Settings → Domains
Add: ivyafrica.co.za
```

**Pros:** Blazing fast global CDN, automatic HTTPS, preview deployments
**Cons:** Free tier limited to hobby projects

---

### Option 4: Cloudflare Pages (Best for Security)

**Step 1: Connect GitHub Repo**
```
cloudflare.com → Pages → Create Project → Connect Git
```

**Step 2: Deploy Settings**
```
Build Command: (leave empty for static)
Build Output: .
```

**Step 3: Custom Domain**
```
Cloudflare Dashboard → Pages → Custom Domains
Add: ivyafrica.co.za
```

**Pros:** Unlimited bandwidth, DDoS protection, edge caching, free SSL
**Cons:** Requires GitHub repo

---

### Option 5: Traditional Web Hosting (Afrihost / Xneelo)

For South African hosting with local servers:

**Recommended Providers:**
- **Afrihost** (afrihost.co.za) — R29/month shared hosting
- **Xneelo** (xneelo.co.za) — R99/month, excellent support
- **HostAfrica** (hostafrica.co.za) — R50/month, SA data centres

**Upload via FTP:**
```bash
# Using FileZilla or similar
Host: ftp.yourdomain.co.za
Username: your_ftp_user
Password: your_ftp_pass
Upload all HTML files to /public_html/
```

**Pros:** Local servers (faster for SA visitors), local support, ZAR billing
**Cons:** Manual updates, no CI/CD

---

## 🔧 Post-Deployment Checklist

### Before Going Live

- [ ] Replace `logo.png` with your actual Ivy Africa logo
- [ ] Replace `image.png` with your Ivy icon for scroll progress
- [ ] Update contact email: `info@ivyafrica.co.za`
- [ ] Update phone number: `+27 51 483 4567`
- [ ] Update physical address if different
- [ ] Add Google Analytics tracking code
- [ ] Add Google Search Console verification
- [ ] Test all internal links between pages
- [ ] Test contact form submission
- [ ] Test mobile responsiveness on real devices
- [ ] Verify BEE certificate is uploaded

### SEO Setup

```html
<!-- Add to <head> of index.html -->
<meta name="description" content="Ivy Africa — 100% Black Owned BEE Level 1 technology solutions and certification training for Southern Africa since 2016.">
<meta name="keywords" content="IT training South Africa, CompTIA, cybersecurity, cloud, BEE Level 1, technology solutions">
<meta property="og:title" content="Ivy Africa | Technology Solutions & Certifications">
<meta property="og:description" content="Building Africa's digital future since 2016.">
<meta property="og:image" content="https://ivyafrica.co.za/logo.png">
```

### Performance Optimisation

1. **Compress images** using TinyPNG before uploading
2. **Enable gzip compression** on your web server
3. **Set cache headers** for static assets:
```
Cache-Control: public, max-age=31536000
```
4. **Use a CDN** for images (Cloudflare or CloudFront)

---

## 🔗 Integration Possibilities

### 1. Contact Form → Email (Formspree / Netlify Forms)
```html
<!-- Replace <form> action with: -->
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

### 2. Live Chat (Tidio / Intercom)
```html
<!-- Add before </body> -->
<script src="//code.tidio.co/YOUR_ID.js" async></script>
```

### 3. CRM Integration (HubSpot / Salesforce)
```html
<!-- HubSpot tracking -->
<script type="text/javascript" id="hs-script-loader" async defer src="//js.hs-scripts.com/YOUR_ID.js"></script>
```

### 4. Appointment Booking (Calendly)
```html
<!-- Add to CTA buttons -->
<a href="https://calendly.com/ivyafrica/consultation" class="cta-btn">Book a Call</a>
```

### 5. Payment Gateway (PayFast for SA)
```html
<!-- For course payments -->
<form action="https://www.payfast.co.za/eng/process" method="post">
  <input type="hidden" name="merchant_id" value="YOUR_ID">
  <input type="hidden" name="amount" value="8500.00">
  <input type="hidden" name="item_name" value="CompTIA A+ Course">
</form>
```

### 6. Course Registration (Google Forms / Typeform)
```html
<a href="https://forms.gle/YOUR_FORM_LINK" class="cta-btn">Register for Course</a>
```

### 7. Newsletter (Mailchimp)
```html
<!-- Mailchimp signup -->
<form action="https://ivyafrica.us21.list-manage.com/subscribe/post" method="post">
```

### 8. Social Media Feeds
```html
<!-- Instagram feed embed -->
<script src="https://embedsocial.com/js/iframe.js"></script>
```

---

## 📝 Content Management

For easy content updates without coding:

### Option A: Static Site + Headless CMS (Netlify CMS)
```bash
# Add Netlify CMS to manage content
# Create /admin folder with config.yml
# Edit courses, blog posts, team members via UI
```

### Option B: Notion as CMS (Super.so)
```
Build pages in Notion → Publish via Super.so
Perfect for blog posts, course updates, news
```

### Option C: Google Sheets as CMS
```javascript
// Fetch course data from Google Sheets
fetch('https://sheets.googleapis.com/v4/spreadsheets/ID/values/Courses')
  .then(r => r.json())
  .then(data => renderCourses(data));
```

---

## 🛡️ Security Checklist

- [ ] Enable HTTPS (SSL certificate)
- [ ] Add Content Security Policy headers
- [ ] Set X-Frame-Options: DENY
- [ ] Set X-Content-Type-Options: nosniff
- [ ] Regular backups of all files
- [ ] Monitor uptime (UptimeRobot free tier)

---

## 📊 Analytics Setup

### Google Analytics 4
```html
<!-- Add before </head> -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### Meta Pixel (Facebook/Instagram Ads)
```html
<script>
  !function(f,b,e,v,n,t,s)
  {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};
  fbq('init', 'YOUR_PIXEL_ID');
  fbq('track', 'PageView');
</script>
```

---

## 🎯 Recommended Deployment Stack

For a production-ready Ivy Africa website:

| Component | Recommendation | Cost |
|-----------|---------------|------|
| **Hosting** | Cloudflare Pages | Free |
| **Domain** | Namecheap / DNS.co.za | R150/year |
| **Email** | Google Workspace | R85/user/month |
| **Forms** | Formspree | Free (50 subs/month) |
| **Chat** | Tidio | Free |
| **Analytics** | Google Analytics 4 | Free |
| **Images** | Cloudflare Images | Free tier |
| **CDN** | Cloudflare (built-in) | Free |
| **Uptime** | UptimeRobot | Free |

**Total monthly cost: R0 – R85**

---

## 📞 Support

For deployment assistance:
- Email: info@ivyafrica.co.za
- Phone: +27 51 483 4567

---

*Last updated: August 2026*
*Built with ❤️ for Africa*
