# World Clock Zone

A **beautiful, responsive World Clock website** built using **HTML, CSS, and JavaScript**.  
This project displays the **current real-time clock** for multiple cities across the world using the **JavaScript `Intl.DateTimeFormat` API**.

---

## ✨ Features

- **Real-time clock** (updates every second)
- **7 international cities**
- **Clean and modern UI**
- **Fully responsive design**
- **Single-file project** (HTML + CSS + JavaScript)
- **Accurate time zones** using IANA standards

---

## Cities Covered

- 🇮🇳 **Pune, India** _(IST)_
- 🇸🇬 **Singapore, Singapore** _(SGT)_
- 🇵🇭 **Manila, Philippines** _(PHT)_
- 🇺🇸 **Los Angeles, CA, USA** _(PST)_
- 🇨🇴 **Cali, Colombia** _(COT)_
- 🇺🇸 **Atlanta, GA, USA** _(EST)_
- 🇬🇧 **London, UK** _(BST)_

---

## Technologies Used

- **HTML5** – Structure and layout
- **CSS3** – Styling, animations, and responsiveness
- **JavaScript (ES6)** – Logic and real-time updates
- **Intl.DateTimeFormat API** – Time zone handling

---

## Design & Color Palette

This project uses a soft and minimal color palette inspired by ColorHunt.

Palette link:  
https://colorhunt.co/palette/f6f0f0f2e2b1d5c7a3bdb395

Colors used:

- #F6F0F0
- #F2E2B1
- #D5C7A3
- #BDB395

## 🔤 Fonts

This project uses a cursive font from Google Fonts to enhance the overall UI and readability.

Font source:  
https://fonts.google.com/

## ⚙️ No External Libraries

The entire application is built using **pure HTML, CSS, and JavaScript**.

---

## 🚀 How It Works

- JavaScript creates a new **`Date` object**
- Each city uses its **IANA time zone**
- **`Intl.DateTimeFormat()`** formats the local time
- **`setInterval()`** updates the time every **1 second**
- The updated time is displayed inside each **city card**

---

## Responsive Design

- ## **Mobile:** Single-column

![Responsive view on mobile](image/mobileview.png)
![Responsive view on mobile](image/moibileview1.png)

- ## **Tablet:** Two-column layout

  ![Responsive view on  tablet](image/tabletview.png)

## **Desktop:** Multi-card grid layout

![desktop view](image/Destopview.png)
![desktop view](image/Destopview..png)

Implemented using **Flexbox** and **media queries**.

---

## Preview

Open the `index.html` file in any modern web browser  
_(Chrome, Edge recommended)_

---

## Learning Outcomes

- Understanding **JavaScript Date & Time**
- Working with **time zones**
- Using **Intl.DateTimeFormat**
- Creating **real-time UI updates**
- Building **responsive web layouts**

---
