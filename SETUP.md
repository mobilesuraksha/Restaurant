# VIKAA RESTRO POS - Setup

## Ek baar ka kaam
1. console.firebase.google.com par project banayein. Authentication me Email/Password chalu karein.
2. Firestore Database banayein (production mode). Rules tab me `firestore.rules` paste karke Publish karein.
3. Authentication me owner ka user banayein aur uski UID copy karein.
4. Firestore me collection `users`, Document ID = owner UID, fields:
   `rid` (string) = r1, `role` (string) = owner, `active` (boolean) = true
   Har naye restaurant ke liye alag `rid` rakhein (r2, r3...).
5. Project settings > Web app ka config `index.html` me `config` ki jagah paste karein (ya pehli screen par paste karein).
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
