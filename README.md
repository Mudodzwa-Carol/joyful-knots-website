# Joyful Knots (portfolio demo)

A static website for Joyful Knots, a handmade crochet brand selling hats, scrunchies and bags.
It has a home page with a hat slideshow, a custom orders gallery, a shop with 8 products, a cart,
a bulk order quote form and a checkout. It is plain HTML, CSS and JavaScript.

**This is a demo. Checkout runs in PayFast sandbox (test) mode only. No real payments are taken
and no real orders are placed.** A banner at the top of every page says so.

## Try the checkout

1. Go to the shop, add something to the cart and press **Proceed to Checkout**.
2. Fill in the form and press **Pay with PayFast (test mode)**.
3. You land on the PayFast sandbox. It does not use cards. Sign in with a sandbox test buyer account
   (see PayFast's sandbox testing guide) and pay from its wallet.
4. After paying you come back to `success.html` and the cart is cleared. If you cancel instead, you
   come back to `cancel.html` and your cart is still there.

The cart is saved in the browser (localStorage), which is how it survives the trip to PayFast and back.

## Files

| File | What it is |
| --- | --- |
| `index.html` | Home page, hat slideshow, custom orders gallery, bulk order form |
| `shop.html` | All products, filters, cart, checkout |
| `success.html` | Where PayFast sends you after a test payment |
| `cancel.html` | Where PayFast sends you if you cancel |
| `images/` | Product and custom order photos, resized for the web |

## What is not real yet

- Prices are worked out in the browser. That is fine for a demo and unsafe for a real shop.
- The delivery details in the checkout form are not sent or stored anywhere.
- The bulk order form does not send anything.
- The reviews on the home page are placeholder text, not real customers.
- There is no payment confirmation. `success.html` only means PayFast sent the browser back, not that
  the money arrived.
- The pages are laid out for desktop screens. There is no mobile layout yet (the demo banner does wrap
  on small screens).

## What is next

The real version will use the `joyful-knots-api` backend:

1. The browser sends only product ids and quantities. The API looks up the real prices and works out the
   total, so a visitor can never change what they pay.
2. The API creates the order, signs the PayFast request with a passphrase and sends the customer to
   PayFast.
3. PayFast calls a `notify_url` on the API when payment happens. The API checks that call is genuine and
   the amount matches, then marks the order as paid.
4. `success.html` then shows the real order status instead of assuming it worked.
