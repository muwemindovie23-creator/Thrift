# ThriftDesk – Deployment Guide (Phone-Friendly)

## What's in this folder
- `index.html` — Your complete ThriftDesk app
- `vercel.json` — Tells Vercel how to serve the site

---

## How to Deploy on Vercel Using Your Phone

### Step 1 – Create a GitHub account (if you don't have one)
1. Go to **github.com** on your phone browser
2. Tap **Sign up** and create a free account

### Step 2 – Upload your files to GitHub
1. After signing in, tap **+** (top right) → **New repository**
2. Name it `thriftdesk`, set it to **Public**, tap **Create repository**
3. Tap **uploading an existing file** (link on the page)
4. Upload both `index.html` and `vercel.json`
5. Scroll down, tap **Commit changes**

### Step 3 – Deploy on Vercel
1. Go to **vercel.com** on your phone
2. Tap **Sign up** → choose **Continue with GitHub**
3. After signing in, tap **Add New Project**
4. Find your `thriftdesk` repository and tap **Import**
5. Leave all settings as default, tap **Deploy**
6. Wait about 30 seconds — Vercel will give you a live link like:
   `https://thriftdesk-yourname.vercel.app`

### Step 4 – Open & bookmark your site
1. Open the link Vercel gave you
2. Bookmark it on your phone's home screen:
   - **iPhone**: Tap Share → "Add to Home Screen"
   - **Android**: Tap menu (⋮) → "Add to Home Screen"

---

## Features of ThriftDesk

| Feature | What it does |
|---|---|
| 🏠 Dashboard | Revenue stats, recent orders, 7-day chart |
| 📦 Orders | Add, track, update status (Pending→Paid→Delivered) |
| 👗 Items | Manage your thrift inventory with categories & sizes |
| 👥 Customers | Save customer details with WhatsApp numbers |
| 💬 Messages | Send WhatsApp messages directly from the app |

## Your data is saved in your browser (localStorage).
To access it from another device, you would need to re-enter data.
For shared access across devices, consider upgrading to a database later.
