# Awadallah Business — One-page website

A responsive Arabic/English one-page company website built with plain HTML, CSS and JavaScript. Ready for static deployment on Vercel.

## Preview locally

Open `index.html` in a browser, or run a local static server from this folder:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deploy to Vercel

1. Upload this folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Framework Preset: **Other**.
4. Build Command: leave empty.
5. Output Directory: `.`
6. Deploy.

You can also use the Vercel CLI from this folder with `vercel`.

## Before publishing

Open `script.js` and update `SITE_CONFIG`:

```js
const SITE_CONFIG = {
  whatsappNumber: "249XXXXXXXXX", // country code + number, digits only
  companyEmail: "hello@example.com",
  phone: "+249 ..."
};
```

The WhatsApp form intentionally does not open a chat until a real company number is configured. Update the contact details and the city/address in the page if you want to display them.

## Content notes

- The Elite software modules and features are based on the details provided for the project.
- The electronic archiving section uses general positioning and avoids claiming unconfirmed product features. Confirm the final feature list before making detailed product promises.
- The dashboard and software illustrations are CSS mockups for the website design, not screenshots of the actual software. Replace them with approved product screenshots when available.
- No pricing, phone number, email address, or street address has been invented.

## SEO

The page includes a title, meta description, keywords, Open Graph metadata, semantic section structure and basic SoftwareCompany JSON-LD. Update metadata and add the final official contact/address information before launch.
