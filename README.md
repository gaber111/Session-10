![Session 10 – 57357 Hospital Landing Page](banner.jpg)

# Session 10 – 57357 Hospital Landing Page

**A hospital landing page built with Flexbox, from the top bar down to the services cards.**

![HTML5](https://img.shields.io/badge/HTML5-1f2937?style=flat-square) ![CSS3](https://img.shields.io/badge/CSS3-1f2937?style=flat-square)

🔗 **Live demo:** [https://gaber111.github.io/Session-10/](https://gaber111.github.io/Session-10/)

## 📖 1. Project Overview

This session moved from floats to Flexbox, using a full landing page for 57357 Hospital as the exercise.

The page has a top bar with the contact details and a navigation row, a hero with the hospital message, and a services area where each service is a card with an image, a title and a short paragraph. Every row on the page is a flex container, which is what makes the cards wrap and stay aligned when the window narrows.

## 📁 2. Project Structure

```text
📦 Session-10
 ┣ 📜 NOTES.pdf
 ┣ 📜 OUTPUT.pdf
 ┣ 📜 index.html
 ┣ 📂 css/
 ┃ ┗ 📜 style.css
 ┣ 📂 img/
 ┃ ┣ 📜 15.jpg
 ┃ ┣ 📜 20180521150848885.jpg
 ┃ ┣ 📜 57357-pic-2.jpg
 ┃ ┣ 📜 back.jpg
 ┃ ┣ 📜 beautiful-color-ui-gradients-backgrounds-virgin-america.png
 ┃ ┣ 📜 contact-us.gif
 ┃ ┣ 📜 egy9998811.jpg
 ┃ ┣ 📜 html-color-codes-color-tutorials-hero-00e10b1f.jpg
 ┃ ┗ 📜 images.png
```

### File Description

| File / Folder | Description |
| --- | --- |
| `NOTES.pdf` | Written notes for the session. |
| `OUTPUT.pdf` | Rendered output of the page. |
| `index.html` | Page markup. |
| `css/` | Stylesheets. |
| `img/` | Images used by the page. |

## 🛠️ 3. Concepts Used

### 3.1 Flex containers

Rows that hold several items side by side are `display: flex`. `justify-content` spreads them and `align-items` keeps them on one line vertically.

| Tag / Property | Description |
| --- | --- |
| `display: flex` | Turns the element into a flex container. |
| `justify-content` | Distributes the items along the row. |
| `align-items` | Aligns the items across the row. |

```css
.nav-home {
    background-color: #222;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 18px 40px;
}
```

### 3.2 Wrapping the cards

The services row is allowed to wrap, so the cards fall onto a new line instead of squeezing when there is not enough width.

| Tag / Property | Description |
| --- | --- |
| `flex-wrap` | Lets the items move to the next line. |
| `gap / margin` | The space between the cards. |

```css
.children-content {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-evenly;
}
```

### 3.3 Responsive breakpoints

A media query changes the row direction and the type sizes on smaller screens, so the same markup works on a phone.

| Tag / Property | Description |
| --- | --- |
| `@media` | Applies the rules only below a given width. |
| `max-width` | The breakpoint itself. |

```css
/* mobile screens */
@media (max-width: 700px) {
    .nav-home {
        flex-direction: column;
        gap: 12px;
    }
```

### 3.4 Hover transitions

Cards and buttons react to the pointer with a short transition rather than a jump.

| Tag / Property | Description |
| --- | --- |
| `transition` | Animates the change over time. |
| `:hover` | The state that triggers it. |

```css
.nav-home div a:hover {
    color: #2fa384;
}
```

## ✅ 4. What I Learned

- How Flexbox replaces float for a whole page.
- Wrapping a row of cards without writing a single breakpoint.
- Using media queries for the type scale, not only the layout.
- That a transition makes a hover state feel deliberate.

## 🧰 5. Technologies

| Technology | Used for |
| --- | --- |
| HTML5 | Page structure |
| CSS3 | Flexbox, media queries, transitions |

## 🖼️ 6. Screenshots

| Desktop | Mobile |
| --- | --- |
| ![Desktop](screenshot.jpg) | ![Mobile](mobile.jpg) |

## ▶️ 7. How to Run

Open `index.html` in any modern browser — no install and no build step.

## 👤 Author

**Ahmed Gaber** — Computer Science Student

<p>
  <a href="https://github.com/gaber111"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-gaber111-181717?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/ahmed-gaber-0424bb344"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Ahmed%20Gaber-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:ahmed.kh.gaber@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-ahmed.kh.gaber%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

- GitHub: [github.com/gaber111](https://github.com/gaber111)
- LinkedIn: [ahmed-gaber-0424bb344](https://www.linkedin.com/in/ahmed-gaber-0424bb344)
- Email: [ahmed.kh.gaber@gmail.com](mailto:ahmed.kh.gaber@gmail.com)

---

*Course work for the Creativa Front-End track.*
