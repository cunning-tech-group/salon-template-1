# Lumière Beauty Studio Website Template

A ready-to-use static website template for a **beauty salon**. Built with plain **HTML, CSS, and JavaScript** so buyers can edit it without installing a complicated framework.

Created by **Cunning Tech Group** for small business website template sales.

---

## What is included

```text
beauty-salon-template/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
├── assets/
│   └── images/
│       ├── hero.svg
│       ├── gallery-1.svg
│       ├── gallery-2.svg
│       ├── gallery-3.svg
│       ├── gallery-4.svg
│       ├── gallery-5.svg
│       └── gallery-6.svg
├── README.md
└── LICENSE.txt
```

---

## How to open the website

1. Unzip the template folder.
2. Open the folder on your computer.
3. Double-click `index.html` to view the website in your browser.

No build tools are required.

---

## How to edit the business name

Open `index.html` and search for:

```html
Lumière Beauty Studio
```

Replace it with your business name.

Also update the page title inside the `<title>` tag near the top of `index.html`.

---

## How to update the services

In `index.html`, search for this section:

```html
<section class="section" id="services">
```

Each service is inside a card like this:

```html
<article class="service-card reveal">
  <div class="service-icon">01</div>
  <h3>Service Name</h3>
  <p>Service description goes here.</p>
</article>
```

Change the service title and description to match your business.

---

## How to update prices

In `index.html`, search for:

```html
<section class="section" id="pricing">
```

Each pricing card contains:

```html
<h3>Package Name</h3>
<span class="price">$99+</span>
<p>Package description.</p>
```

Change the package name, price, and description.

---

## How to change colors

Open:

```text
css/styles.css
```

At the top of the file, you will see:

```css
:root {
  --color-bg: #fff7f8;
  --color-surface: #fffdfc;
  --color-dark: #21151a;
  --color-accent: #c76d86;
  --color-accent-dark: #8f3e56;
}
```

Change these color values to match your brand.

---

## How to replace images

The images inside this template are SVG placeholders.

To replace them:

1. Open `assets/images/`.
2. Add your real photos to that folder.
3. In `index.html`, update the image file name.

Example:

```html
<img src="assets/images/hero.svg" alt="Business photo" />
```

Change it to:

```html
<img src="assets/images/my-photo.jpg" alt="Business photo" />
```

Recommended image sizes:

- Hero image: 1200px wide or larger
- Gallery images: 900px wide or larger
- Use `.jpg`, `.png`, `.webp`, or `.svg`

---

## How to update the contact information

In `index.html`, search for:

```html
<section class="section section-light" id="contact">
```

Update the phone number, email address, business address, and contact text.

Example:

```html
<a href="tel:+15550000000">☎ (555) 210-1144</a>
<a href="mailto:hello@lumierebeauty.com">✉ hello@lumierebeauty.com</a>
<span>⌖ 124 Blossom Ave, Your City</span>
```

---

## Important note about the contact form

The contact form is a front-end demo. It does not send real messages by default.

To make the form work, connect it to a service such as:

- Formspree
- Netlify Forms
- Getform
- Basin
- Typeform
- Calendly
- Square Appointments
- Acuity Scheduling

You can also replace the form button with a direct booking link.

Example:

```html
<a class="btn btn-dark" href="https://your-booking-link.com">Book Now</a>
```

---

## How to publish on GitHub Pages

1. Create a new GitHub repository.
2. Upload all template files to the repository.
3. Go to **Settings**.
4. Click **Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose the `main` branch and `/root` folder.
7. Click **Save**.
8. GitHub will create a public preview link.

---

## How to package this for Gumroad

Recommended Gumroad product description:

> A ready-to-use beauty salon website template built with HTML, CSS, and JavaScript. Includes a responsive homepage, service cards, gallery, pricing section, contact form layout, placeholder images, and buyer-friendly setup instructions.

Recommended Gumroad files:

- Upload the full `.zip` file.
- Add screenshots from your GitHub Pages preview.
- Include a note that images are placeholders and buyers should replace them with their own photos.

---

## Customization checklist

Before publishing a finished client website, update:

- [ ] Business name
- [ ] Logo/brand mark
- [ ] Page title and meta description
- [ ] Hero headline and call to action
- [ ] Services
- [ ] Prices/packages
- [ ] Gallery images
- [ ] Contact information
- [ ] Booking link or form provider
- [ ] Footer copyright text

---

## Support note for buyers

This is a static website template. It does not include hosting, a backend dashboard, database storage, payment processing, or automatic booking management.

---

## License

See `LICENSE.txt` for usage rights.
