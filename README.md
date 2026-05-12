# Advanced Next.js SEO Project (Without Public Folder)

This is a **Next.js App Router SEO project** built for an **Onsite SEO assignment**.  
It includes complete SEO setup such as:

* Meta Titles & Descriptions  
* Canonical URLs  
* Robots.txt  
* Sitemap.xml  
* OpenGraph & Twitter Cards  
* JSON-LD Schema (Organization)  
* SEO Central Config System  
* Works without `/public` folder by using external image URLs  

---

##  Project Structure

```bash
seo-project/
│── app/
│   │── layout.jsx
│   │── page.jsx
│   │── about/page.jsx
│   │── services/page.jsx
│   │── contact/page.jsx
│   │── robots.js
│   │── sitemap.js
│
│── components/
│   │── Navbar.jsx
│   │── Footer.jsx
│   │── JsonLd.jsx
│
│── lib/
│   │── seoConfig.js
│
│── styles/
│   │── globals.css
│
│── next.config.js
│── package.json
│── README.md
