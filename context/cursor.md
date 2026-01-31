
# **cursor.md (POSTAL)**

## Purpose

This guide defines how to implement the **OBA Kitchen Catering and Restaurant Website Template** into a structured codebase using **HTML, CSS, and vanilla JavaScript**.

POSTAL = *Personal Operational Steps and Technical Action Log*

---

## **1. Project Setup**

### Step 1: Create Project Folder

```
oba-kitchen-website/
```

### Step 2: Create Required Files

```
index.html
about.html
menu.html
gallery.html
blog.html
blog-details.html
contact.html
reservation.html   (optional)
assets/css/style.css
assets/js/main.js
assets/js/gallery.js    (optional)
assets/images/
```

---

## **2. HTML Structure Guide**

### Common Layout (ACROSS ALL PAGES)

* Header

  * Logo
  * Navigation menu with:

    * Home
    * About
    * Menu
    * Gallery
    * Blog
    * Contact
    * (Optional) Reservation
* Main content
* Footer

  * Contact details, social links, copyright

Re-use same header and footer in all pages.

---

## **3. Homepage Implementation**

### Sections

* Hero banner
* Business introduction
* Featured menu items
* Services highlights
* Testimonials preview
* Call to action (“Book Table”, “Order Now”)
* Footer

**Goal:** Provide inviting first impression and conversion CTAs.

---

## **4. About Page**

* Section for OBA Kitchen story and West African Nigerian food heritage
* Team or chef sections
* Counters or numbers (experience, customers, events served)
* Images of venue/brand

---

## **5. Menu Page Logic**

* Use HTML/CSS grid or flexbox for menu items
* Each item:

  * Image
  * Title
  * Price
  * Short description
* Consider categorized sections (soups & swallow, rice dishes, proteins, sides, drinks)

---

## **6. Gallery / Portfolio Page**

* Display grid of images
* Images stored in: `assets/images/gallery`
* Optional lightbox with JS for click preview

main tasks in `gallery.js`:

* Handle click
* Show modal with image
* Change next/previous

---

## **7. Blog Section**

### blog.html

* Static list of posts
* Each card links to blog-details page

### blog-details.html

* Full content of a blog post
* Back to blog link

---

## **8. Contact & Reservation Pages**

### Contact Page

* Contact form with:

  * Name
  * Email
  * Message
* Validate form client-side
* Send to server (PHP or endpoint) for email

### Reservation Page (optional)

* Fields:

  * Name
  * Email
  * Phone
  * Date/Time
  * Number of guests
* Validate before submission
* Use JS for interactive date/time inputs

---

## **9. Styling Guide**

* Use consistent colors
* Smooth animations and hover interactions
* Responsive grid layouts
* Clean typography
* Bootstrap utility classes if needed

---

## **10. JavaScript Responsibilities**

### main.js

* Navigation menu toggle on mobile
* Smooth scrolling
* Header sticky on scroll
* Back to top button

### gallery.js

* Image lightbox modal
* Next/prev navigation logic

---

## **11. Testing Checklist**

* All pages load without console errors
* Images scale correctly on mobile
* Navigation works on internal links
* Contact and reservation form validation
* Gallery click previews open modal
* Forms submit successfully to server endpoint

---

## **12. Deployment**

Possible options:

* GitHub Pages (static pages)
* Netlify
* Vercel
* Shared hosting (if using PHP endpoint)

Steps:

1. Push repo to GitHub
2. Connect hosting service
3. Configure backend endpoint (if using PHP)
4. Deploy and test live forms

---

## **13. Personal Notes Section**

Document:

* Errors encountered
* Fixes applied
* UI improvements
* Ideas for future features

---

## **End**

This `cursor.md` is your implementation and development reference for building and maintaining the **OBA Kitchen Catering and Restaurant Website** using **HTML, CSS, and JavaScript**.

---

