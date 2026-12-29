# VIKAA RESTRO POS - Setup

## Ek baar ka kaam
1. console.firebase.google.com par project banayein. Authentication me Email/Password chalu karein.
2. Firestore Database banayein (production mode). Rules tab me `firestore.rules` paste karke Publish karein.
3. Authentication me owner ka user banayein aur uski UID copy karein.
4. Firestore me collection `users`, Document ID = owner UID, fields:
   `rid` (string) = r1, `role` (string) = owner, `active` (boolean) = true
   Har naye restaurant ke liye alag `rid` rakhein (r2, r3...).
5. Firebase config (project restaurant-ef36d) `index.html` me pehle se daala hua hai.
6. `index.html` aur `menu.html` ek hi HTTPS folder me upload karein. Domain ko Authentication > Authorized domains me jodein.

## Owner
Login > Admin: demo items, menu edit. Settings: logo, naam, address, GSTIN, GST %, UPI ID, tables, on/off. Staff: login banayein.

## Bechne se pehle test
- [ ] Owner, cashier, waiter, kitchen login
- [ ] KOT ek phone se bhejein, doosre ki Kitchen par dikhe
- [ ] Bill banayein: serial number, CGST/SGST, logo, print
- [ ] Bill ka UPI QR scan karke naam aur amount dekhein (paise bhejne se pehle)
- [ ] Table QR scan > order > Confirm
- [ ] Loyalty points, bill cancel, password badalna

## Abhi shamil nahi
Inventory, purchase, accounts, payroll, attendance, AI reports, multi-outlet, Super Admin, installable PWA, offline billing.

## Online order (naya)
1. `firestore.rules` dobara Publish karein (zaroori).
2. `index.html`, `menu.html`, `order.html` ek hi HTTPS folder me upload karein.
3. Owner > Settings > Online order: dukaan me khade hokar location set karein, km chunein, ON karein.
4. "Order link" copy karke grahak ko WhatsApp karein.
5. Order Delivery tab me aayega. Confirm karein, phir POS se bill banayein.

UPI payment apne aap verify nahi hota: UTR bank app me check karein. Location phone se aati hai, isliye address bhi call karke confirm karein.

## Bill Hold
Rules dobara Publish karein. POS me item jodein > Bill Hold karein > naya bill banayein > baad me 'Wapas nikalein'. Wapas nikalne ke liye internet chahiye.

## Naya user page
1. Rules dobara Publish karein. Authentication > Sign-in method me Google ON karein.
2. order.html, app.webmanifest, sw.js, icon-192.png, icon-512.png bhi upload karein.
3. Menu ya Dashboard me har item ki category likh kar Save karein.

## Product photos (updated)
- Owner/Manager > Menu me product name, category, rate aur photo select karein.
- Photo browser me WebP format me compress hokar Firestore menu document ke `image` field me save hoti hai.
- Customer online order aur table QR menu par photo automatically dikhegi.
- Recommended: 900px se badi photo ki zaroorat nahi; clear, square/landscape product photo use karein.
- Firestore document size limit ka dhyan rakhein; photo compression ke baad bhi save fail ho to chhoti image use karein.

## Responsive UI refresh
- Admin POS navigation, forms, cards and dashboard are optimized for narrow mobile screens and desktop.
- Customer ordering page uses a modern food-delivery inspired layout with mobile two-column product cards, search, category filters, product photos and sticky cart summary.
- Product photos are resized to a maximum 620px and compressed before saving. For a large production catalog, migrate images to Firebase Storage and keep only download URLs in Firestore.

## Is update me
- Fix: POS ka syntax error. Fix: bill cancel par loyalty points wapas.
- Naya: Vendor khata, loyalty settings. Rules dobara Publish karein.

## Testing report
JavaScript syntax check hua. Firebase ke saath live test nahi hua.
