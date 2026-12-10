# White Palace Marriage Hall, Mau - Demo 3, warm modern

Live: https://mriarc-08.github.io/white-palace-d3/
Older Netlify mirror, badge in the corner: https://white-palace-warm.netlify.app

One page, one file (index.html), no build step. Open index.html in any browser at 390px wide.

## What this is
A design concept for the hall, not its website. The footer says so on the page.

## The form is demo grade
On submit the form shows a confirmation state and stops. There is no backend, no endpoint and no
third party: nothing is sent anywhere and no data leaves the browser. With JavaScript off the form
falls back to its action, which opens a WhatsApp chat with the hall's number.

## Facts on the page
Name, address, phone number, 4.1 stars from 592 Google reviews, "since 2012", 24-hour opening,
50 cars with valet, changing room, outside caterer allowed, outside decor and DJ not allowed, the
two halls with the capacity bands from their public listings (air-conditioned 200-500, open air
500+), and one review quoted verbatim.

Left out because it could not be verified: prices, availability, an email address, per-hall
capacity as a single number, seating style, catering, and any claim about a stage, mandap or floor.

## Photographs
Seven, all from the venue's own public Google listing, in colour. The hero is the same courtyard
frame as Demo 1, cropped to a tall strip and bled off the right edge.

## Fonts
Fraunces and Space Grotesk, latin subsets, self-hosted woff2, preloaded. 90KB total. No Google
Fonts request, no third-party request at all.

## Motion
Same plan as Demo 1: hero settles, text rises on load, blocks fade up on entry through one
IntersectionObserver, CSS press states. The gallery is a native horizontal snap-scroll strip, so
swiping it costs no JavaScript. Without JavaScript the page is fully readable.

## Hosting
Netlify free tier. noindex is set three ways: the meta robots tag, an X-Robots-Tag header in
_headers, and robots.txt.
