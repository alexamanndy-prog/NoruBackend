# Barcodes — Norú Luxury

Every product size in the store has its own **EAN-13 barcode**. Barcodes are used for stock checks, the admin scanner, and supermarket tills.

## How barcodes are created

| Option | When to use | Example |
|---|---|---|
| **Generate** (in-store code) | Our own products, sold in our shop or in partner stores that accept our list | `2000000000084` |
| **Type or scan an existing code** | The box already has a barcode printed on it | `6151234567890` |

- Generated codes start with **`20`**, the range reserved for a shop's own barcodes.
- The last digit is a **check digit**, so scanners can detect misreads.
- Each size gets a **different** barcode, and a number can never be used twice.

## What a barcode contains

A barcode holds **only a number** — no name, price or link.
The scanner types the number like a keyboard and presses **Enter**.
The product details come from **our database**, looked up by that number.

| Where it is scanned | What appears |
|---|---|
| Admin → **Scan barcode** | Product picture, name, brand, size, price, stock |
| Product form → Barcode field | The number fills the field |
| Shop search box | The matching product |
| Partner supermarket till | Our product and price — **after** they import our CSV |
| Anywhere else | Just the digits |

## Admin workflow

1. **Admin → Products → Add product.** Leave the barcode empty and click **Generate**, or save.
2. Click **Labels** on a size to print stickers (barcode, name, size, price, verification QR code).
3. **Admin → Scan barcode.** Scan with a USB/Bluetooth scanner or the camera to look a product up.
4. **Generate missing barcodes** gives every older product size a barcode.

## Supermarkets

1. Ask the supermarket whether it accepts **non-GS1 barcodes** starting with `20`.
2. Send them the CSV from **Admin → Scan barcode → Download barcode list (CSV)**. Ask them to check that none of our numbers clash with their own codes.
3. They import the CSV into their till system. Scanning our sticker then shows our product and price.
4. Send an **updated CSV** whenever products or prices change.

> Large chains often require official GS1 barcodes. If a store refuses `20…` codes, the product needs a GS1 Nigeria number entered in its Barcode field instead.

## Technical notes

- Backend: `src/barcodes/` (number generation and check digit, SVG/PNG rendering with `bwip-js`).
- Lookup endpoint: `GET /api/perfumes/barcode/:code` (admin only).
- CSV export: `GET /api/perfumes/barcodes/export`.
- Frontend scanner: `src/components/admin/barcode-scanner.tsx` (USB input and camera via `@zxing/browser`).
- Labels: `src/app/print/labels/[id]/page.tsx`.