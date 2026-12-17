ASICS GEL-1130 STORE - COMPLETE WEBSITE PACKAGE
================================================
Built by Samuel. Open index.html in any browser (double-click it) to see the website.

WHAT IS INSIDE
--------------
index.html            The finished website. Everything (photos, video, music) is built into this one
                      file, so it works wherever you put it. SUBMIT / SHARE THIS FILE.
source/index-linked.html
                      The same website, but it points to the files in the assets folder instead of
                      having them built in. Easier to read and edit. Keep the folders together.
assets/
  images/products/    One folder per colour (main.jpg is the card photo, the others are extra angles)
      black-silver/         pair, left, right, back, sole, on-feet, unboxing
      white-dark-teal/      main
      mint-green-silver/    main
      white-navy/           main
      white-pink/           main
      slate-green-black/    main, flatlay
  images/site/        video-poster.jpg (the still frame shown before the video plays)
  video/showcase.mp4  Your ASICS ad video
  audio/music.mp3     Background music (128 kbps copy of your track)
catalog/              The product cards as data: products.csv (opens in Excel) and products.json
originals/            Your files exactly as you uploaded them (full quality photos, video, music)
references/           The assignment note and the two design references you gave me

FEATURES
--------
Colour chooser and 6 product cards, cart with promo code, 5 currencies, payment methods, order tracking
with a live delivery map (demo mode), Sole Bot chatbot (chat and voice), video and music showreel,
size guide, contact buttons, and tab/scroll animations.

THINGS TO EDIT (search for these words inside index.html)
---------------------------------------------------------
1. Prices and colour names ..... find  data-price=  and  data-name=  (each card). Change the number
                                 in data-price AND the "GH" price shown in the card text.
2. Promo code .................. find  PROMOS  (WELCOME5 = 5% off is only a sample)
3. Sample orders ............... find  ORDER_DB  (GEL1001, GEL1002, GEL1003 are demo orders).
                                 status 0 = received, 1 = paid, 2 = packed, 3 = out for delivery,
                                 4 = delivered
4. Currency rates .............. find  RATES  (rough rates from early November 2026)
5. Google Maps key + live feed . find  MAPS  (apiKey and feedUrl). Without a key the map runs in demo
                                 mode. Restrict your key to your website's address in Google Cloud.
6. WhatsApp number / email ..... find  233597762078  and  aboagyeodrey@gmail.com
7. Chatbot answers ............. find  shop assistant chatbot
8. Tags "Popular" and "New" .... find  class="tag"  (they are samples, remove or move them)

GOOD TO KNOW
------------
- The cart, saved colours and order numbers are remembered only in the browser on that device.
- There is no real payment system or server behind the shop. Orders are sent to you on WhatsApp.
- Voice in the chatbot works in Chrome or Edge, and needs microphone permission.
- Photos are product photos for a class project. Use your own photos if the site ever goes online
  for real selling.
