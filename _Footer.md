# 🏥 ClinicConnect

**ClinicConnect** is an interactive map and resource finder for students, providers, and patients seeking:
- 🔬 **Research opportunities** (NIH SIP, NSF REUs, Amgen, SURPs, etc.)
- 🏥 **Clinical research associate programs (RA)** (Weill Cornell, UCSD EMRAP, NARAP, etc.)
- 👩‍⚕️ **Hospital shadowing & observerships** (Hopkins, MGH, UCSF, Mayo, Cleveland Clinic, CHOP, etc.)
- 🚑 **Volunteering programs** (American Red Cross across major metros)
- 🚀 **Aerospace / NASA fellowships** (OSTEM, Brooke Owens, Zed Factor)
- 🌐 **Virtual shadowing** (Pre-Health Shadowing and others)

---

## ✨ Features
- **Search bar** → keyword search (e.g., *pediatrics*, *NASA*, *RA*).
- **ZIP & location search** → enter a city or 5-digit ZIP to find nearby programs.
- **Radius filter** → show opportunities within X miles.
- **State & type filters** → narrow by program category.
- **Clickable markers** → details, eligibility, notes, and official program links.
- **Downloadable dataset** → [opportunities.csv](opportunities.csv).

---

## 🌐 How to Use
1. Open [ClinicConnect](https://yourusername.github.io/clinicconnect/).
2. Type a keyword, city, or ZIP in the filter panel.
3. Adjust filters (state, type, radius) as needed.
4. Click markers to see program details and links.

---

## ⚡ Hosting Notes
- Built with **Leaflet.js + Folium**.
- Uses **Google Maps Geocoding API** for ZIP & location search.
- To host on your own domain:
  1. Add your site domain under **Allowed Referrers** in your Google Cloud API key settings.
  2. Re-deploy the site to GitHub Pages / Netlify / Vercel.

---
