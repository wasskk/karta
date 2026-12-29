# كارطة · Karta

![The menu's cover, with a drawn plate of couscous](cover.jpg)

**[شوف المثال · Voir l'exemple · See the example](https://wasskk.github.io/karta/)** · **[الاستوديو · Studio](https://wasskk.github.io/karta/#edit)**

منيو QR مجاني للمطاعم. الزبون يمسح الـ QR ويشوف الأطباق ويحضر طلبو، وصاحب المحل يبدل الأسعار والصور وحدو.

Une carte de restaurant par QR code, gratuite, avec son propre éditeur. Sans abonnement et sans serveur.

A free QR code menu for restaurants, with its own editor. No subscription and no server.

## For the guest

- Dishes by section, with price, description, "no meat" and "spicy" labels
- An order with its total, the table number and a note
- **Show the waiter** in large letters, or **send by WhatsApp** if the restaurant gave a number
- Arabic (Darija), French and English

## For the owner

Add `#edit` to the end of the address to open the studio:

- Change the name, hours, colours, dishes and prices, and see the result live
- Add a photo to a dish, or keep the drawn plate
- Mark a dish as sold out
- Print A4 sheets of table cards, each with its own QR code (up to 120 tables)

Changes stay in the owner's browser until the new `menu.js` is put on the site.

## Make your own

1. Copy this repository (Fork, or Code → Download ZIP) and turn on GitHub Pages.
2. Open your page with `#edit` at the end and change what you want.
3. In the last tab, download `menu.js` and upload it here in place of the old one.
4. In the QR tab, check the address of your page, then print the cards.

## Good to know

- There is no server: an order is not sent to the kitchen by itself. The guest shows it or sends it by WhatsApp.
- Anyone can open the studio, but only the person who can edit the repository can change the real menu.
- Tabsi, its dishes and its prices are a fictional example.

## How it is made

`index.html` is the page and the studio, `menu.js` is the content. Plain JavaScript, no library. The plates are drawn by code, and so are the QR codes. The generator was tested with a separate QR reader on 30 addresses of different lengths, and all 30 were read.
