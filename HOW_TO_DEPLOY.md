# How to Deploy Your Portfolio (10 minutes, $0)

This `deploy` folder contains everything — and ONLY everything — you need to put your portfolio live on the internet.

## What's in this folder

```
deploy/
├── index.html                        ← The website
├── Chris_McPherson_Portfolio_2026.pdf ← The downloadable portfolio
├── HOW_TO_DEPLOY.md                  ← This file
└── img/
    └── case/                         ← Case study visuals (7 images)
        ├── dealbook.png
        ├── food_festival.png
        ├── netflix_creator.png
        ├── niecy_nash.png
        ├── queue_tiktok.png
        ├── selling_fysee_reel.png
        └── skip_intro.png
```

That's 9 files total. GitHub accepts that without complaint.

---

## The 10-minute setup

### 1. Add your headshot (2 min)

- Drop a square photo of yourself into `img/` and name it exactly `headshot.jpg`
  (or `headshot.png` / `headshot.webp` — the site auto-detects)
- Crop it square first if you can — 800×800 or 1000×1000 is plenty
- The site will pick it up automatically

### 2. Create a GitHub account (2 min)

- Go to **github.com** and sign up (free)
- Pick a username — `chrismcpherson` if it's available; this becomes part of your default URL
- Verify your email when prompted

### 3. Create the repo (2 min)

- Click the **+** in the top right → **New repository**
- Name it: `portfolio`
- Set it to **Public**
- Click **Create repository**
- On the next screen, click **uploading an existing file**
- Drag and drop ALL 9 files from this `deploy` folder (including the `img` folder)
- Click **Commit changes**

### 4. Deploy with Vercel (3 min)

- Go to **vercel.com** and **Sign up with GitHub**
- Click **Add New Project**
- Find your `portfolio` repo and click **Import**
- Don't change any settings — just click **Deploy**
- 30 seconds later, you'll see a live URL like `portfolio-yourname.vercel.app`

**Your portfolio is now live on the internet.** 

### 5. (Optional) Buy a real domain (1 min + $12/yr)

- Go to **cloudflare.com** or **namecheap.com**
- Buy `chrismcpherson.com` (or similar) — about $12/year
- In Vercel: **Your Project → Settings → Domains → Add** → enter your domain
- Vercel walks you through the DNS settings; copy/paste them into Cloudflare/Namecheap
- Within an hour, **chrismcpherson.com** points to your portfolio

---

## How to edit your portfolio later

Anytime you want to update copy, swap a photo, or add a new case study:

### Quick edits (text changes)

1. Go to **github.com/yourname/portfolio**
2. Click `index.html` to open it
3. Click the **pencil icon** (top right) to edit
4. Make your changes — use **Cmd+F** (Mac) or **Ctrl+F** (Windows) to find specific text
5. Scroll to the bottom and click **Commit changes**
6. Vercel auto-deploys in ~30 seconds. Refresh your live site.

### Replace a photo

1. Go to **github.com/yourname/portfolio**
2. Navigate into the `img/` folder
3. Click the photo you want to replace → click the **trash icon** to delete it
4. Click **Add file → Upload files** → drag in the new photo with the **same filename**
5. Commit. Site updates automatically.

### Add a new case study

This requires editing HTML — easy if you have AI help. Open `index.html`, find an existing `<article class="case">` block, copy it, paste below, change the text inside. (Happy to do this for you anytime — just bring me the new campaign and I'll write the block.)

---

## Common gotchas

**"My site looks broken — fonts are wrong"**
The fonts load from Google Fonts, which is blocked on some networks (China, some corporate VPNs). Add this to the start of `<head>` if needed:
```html
<meta http-equiv="Content-Security-Policy" content="upgrade-insecure-requests">
```

**"My headshot isn't showing"**
- Filename must be exactly `headshot.jpg`, `headshot.png`, `headshot.jpeg`, or `headshot.webp`
- Must be inside the `img/` folder (not anywhere else)
- Hard-refresh the page (Cmd+Shift+R / Ctrl+Shift+R) to bust the cache

**"Vercel says deployment failed"**
- Make sure `index.html` is in the ROOT of the repo, not inside a subfolder
- If your files ended up in `deploy/index.html` on GitHub, click into the `deploy` folder, select all files, and move them to the root

---

## Why this stack?

- **GitHub** = where your files live (free, professional, version-controlled)
- **Vercel** = the host that makes them appear on the internet (free, fast, auto-deploys)
- **Cloudflare/Namecheap** = where you optionally buy a domain (~$12/year)

This is the same stack used by senior product engineers and modern marketing teams. Knowing it, even at this beginner level, is a quiet plus on a senior marketing CV.

---

## Need to make bigger changes?

If you want a visual drag-and-drop editor (no HTML), the next step up is **Decap CMS** — free, open-source, gives you a Notion-like editor that pushes changes to GitHub for you. Setup adds about 30 minutes once. Ask me to wire it up when you're ready.
