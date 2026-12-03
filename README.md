# Web Dev I — Lab Assignment 2: Personal Portfolio Website (CSS Core)

**Author:** Bhargav Shekhar Taid  
**Institution:** KR Mangalam University  

## Description
This project builds on Lab Assignment 1 by linking an external stylesheet (`Assignment2.css`) inside `Assignment2.html`. It applies core CSS styling principles—including a cohesive color palette (`#004aad`, `#003380`, `#f4f6f9`), box model spacing, CSS positioning (`sticky` header and `fixed` Back to Top button), styled tables, cards, and hover transitions.

---

## Key Styling Features Applied
- **External Stylesheet:** Linked cleanly in `<head>` via `<link rel="stylesheet" href="Assignment2.css">`.
- **Color Theme & Typography:** Uses royal blue (`#004aad`), deep navy hover accents (`#003380`), light gray-blue page background (`#f4f6f9`), crisp `#ffffff` content containers, and `'Times New Roman', Times, serif` typography with `1.6` line height.
- **Sticky Navigation Bar:** `<header>` uses `position: sticky; top: 0;` with padded navigation links and smooth background hover transitions.
- **Box Model & Visual Separators:** Uses `padding`, `margin`, borders, subtle `box-shadow` elevation, and `<hr>` section dividers (`height: 1px; background-color: #cccccc;`).
- **Circular Profile Image:** `.profile-img` applies `border-radius: 50%`, `object-fit: cover`, and a drop shadow.
- **Skills Table Styling:** `.skills-table` centers the table (`max-width: 500px; border-collapse: collapse;`), styles `#004aad` headers, and alternates row shading (`#eaf2ff`).
- **Project Cards & Contact Form:** `.project-card` containers add rounded borders and soft shadows; `.contact-form` aligns label/input pairs cleanly using `.form-group` (`display: flex`) with a styled `.btn` hover transition.
- **Fixed Back-to-Top Button & Smooth Scrolling:** `.back-to-top` is pinned with `position: fixed; bottom: 20px; right: 20px;`, paired with `html { scroll-behavior: smooth; }`.

---

## Verification: All Sections Styled
- [x] **Header & Navigation:** Styled with `#004aad` background, white text, sticky positioning, padded `nav a` links, and `#003380` hover state.
- [x] **About Me (`#About`):** Centered section padding, heading color `#004aad`, and circular `.profile-img` with box shadow.
- [x] **My Skills (`#skills`):** Centered `.skills-table` with bordered cells, blue header row, and alternating `#eaf2ff` even rows.
- [x] **My Projects (`#projects`):** Updated project descriptions (*Restaurant webpage* and *Mini Calculator*) inside white `.project-card` boxes with `border-radius: 8px` and shadow.
- [x] **Contact Me (`#contact`):** Bordered `.contact-form` card with Flex-aligned labels/inputs, `required` attributes, and hover-animated `.btn` submit button.
- [x] **Visual Separators & Utilities:** Styled `<hr>` dividers between sections and a fixed `↑ Back to Top` button in the bottom-right corner.

---

## Project Files
- `Assignment2/Assignment2.html` — Lab 2 HTML structure
- `Assignment2/Assignment2.css` — Lab 2 external CSS stylesheet
- `Assignment2/profilephoto.jpeg` — Profile image stored alongside `Assignment2.html`

---

## Steps to View & Verify
1. Open `Assignment2/Assignment2.html` in a modern web browser.
2. Scroll down to verify the sticky header stays pinned at the top and the `↑ Back to Top` button stays fixed in the bottom-right corner.
3. Hover over navigation links, the `Send` button, and `↑ Back to Top` to verify smooth color transitions, and test form validation on the contact form.
