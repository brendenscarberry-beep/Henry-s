# Henry's Heating & Cooling — Deployment Guide

## 1. Host Live on Netlify (Free)
1. Create a free GitHub repository and upload all files in this folder (`index.html`, `assets/`, `data/`, `admin/`).
2. Log in to **Netlify** (https://www.netlify.com/), click **Add new site -> Import an existing project**, and select your GitHub repo.
3. Under **Site settings -> Domain management**, connect your custom domain (e.g., `henrysheatingandcooling.com`).

## 2. Enable Real Contact Form Emails (Formspree)
1. Create a free account at **Formspree** (https://formspree.io/) and create a new form pointing to `henrysheatingandcooling@gmail.com`.
2. Copy your Formspree form ID (e.g., `mnqkyzpw`) and replace `YOUR_FORMSPREE_ID` in `index.html`.

## 3. Enable `/admin` Backend Editing (Decap CMS)
1. In your Netlify dashboard, go to **Site configuration -> Identity -> Enable Identity**.
2. Under **Services -> Git Gateway**, click **Enable Git Gateway**.
3. Invite yourself as a user, then visit `yourdomain.com/admin` to log in and manage site details and Field Notes.
