# Tea4u

A website for Tea4u, a tea shop. Customers can browse the menu, filter and sort teas, add items to a cart, find a tea by mood, and place an order on WhatsApp. Each order is also saved to a Firebase database.

Live site: https://tea4us.netlify.app

## Features

- Menu with filters (All, Hot, Iced, Take home) and price sorting
- Add-to-cart with a live total
- Order form for name and phone number
- "Send order on WhatsApp" with the order details filled in
- Orders saved to Firebase Firestore
- Menu loaded from Firebase, with a built-in fallback
- Tea finder that suggests a drink based on mood
- Responsive layout for phones, tablets, and computers

## Project structure

```
tea4u-site/
└── index.html    # the whole website (HTML, CSS, and JavaScript in one file)
```

## Running locally

No install is needed. Open `index.html` in a browser.

For automatic refresh while editing, use VS Code with the **Live Server** extension, then right-click `index.html` and choose **Open with Live Server**.

The page loads fonts and Firebase from the internet, so you need a connection.

## Editing the site

Open `index.html` and search for:

| What to change | Search for |
|---|---|
| WhatsApp number | `WHATSAPP_NUMBER` |
| Menu items and prices | `const MENU` (built-in fallback) |
| Filter names | `const CATS` |
| Tea finder moods | `const MOODS` |
| Address, hours, phone | `Your street address`, `Monday to Friday`, `+91` |
| Colors and fonts | the `<style>` block near the top |

The menu is stored in Firebase. Add, edit, or remove items in the Firebase console under **Firestore Database > menu**. Each item needs these fields: `name` (string), `desc` (string), `price` (number), `unit` (string), and `cat` (string: `hot`, `iced`, or `pack`).

## Firebase setup

1. Create a project at https://console.firebase.google.com.
2. Create a **Firestore Database** (Standard edition).
3. Register a **Web app** under Project settings, and copy its `firebaseConfig` into the `firebaseConfig` section of `index.html`.
4. In the **Rules** tab, publish rules that:
   - allow anyone to **read** `menu`, but not write to it;
   - allow anyone to **create** an `orders` document with a valid name, phone number, items, and total, but not read, update, or delete orders;
   - lock everything else.

Orders are read only in the Firebase console. Keep console access private, because orders include customer names and phone numbers.

## Deploying

The site is a single static file, so it can be hosted on any static host.

**Netlify:**
1. Put `index.html` in a folder by itself.
2. Drag the folder onto the **Deploys** page of your Netlify site.

## Privacy

Orders include customer names and phone numbers. Use them only to fulfil orders, and keep them private.

## License

All rights reserved. Replace this section with your chosen license.
