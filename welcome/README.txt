SOLARI — LANDING PAGE  (/welcome)
=================================

A single interactive screen, built for the Instagram bio link. The full
scrolling site stays exactly where it is at solaridubai.com — this lives
alongside it at solaridubai.com/welcome and links back to it.

WHAT HAPPENS
  0.0–2.4s  Black. The gold swirl rises out of the darkness, rotating.
  2.4–4.2s  The swirl arcs up to the top-right corner, still turning.
  3.5–5.2s  The darkness lifts into turquoise water on a sand beach.
  5.2s      Wordmark top-left, socials bottom-centre, both buttons appear.
  then      Moving the cursor (or dragging a finger) carves a message into
            the sand. It smooths over after a few seconds and the next
            pass brings up a different one — six messages, shuffled, none
            repeating until all have shown.

  Skip button during the intro. Repeat visits in the same browsing
  session go straight to the beach. Reduced-motion users skip it too.

  On phones, if nobody touches the screen for 2.6 seconds the message
  reveals itself with an animated sweep, so the page is never blank.

VISUAL LANGUAGE
  Rebuilt to match the Welcome Gift Presentation deck. The backdrop is
  the deck's own artwork: champagne satin folds and the clean concentric
  plate, lifted out of the PDF, recomposed into one wide plate and given
  a 46-second drift. Over it sit a palm-frond gobo shadow extracted from
  the gift spreads (two layers, swaying on different cycles), soft god
  rays from the upper left, and the swirl blown up as the concentric
  brand watermark. Type is Jost light, letterspaced caps, in the deck's
  deep teal — pressed into the satin with a warm shadow and a lit rim.

  NOTE: the earlier version had a literal turquoise sea and shoreline.
  The deck has no sea, so the water is now only the cool teal wash in
  the upper right. Say the word if you want the shoreline back.

FILES
  welcome/index.html   the whole page — one file, no libraries
  ../assets/wg-plate.jpg   the composed champagne/satin backdrop
  ../assets/wg-palm.png    palm gobo shadow, upper left
  ../assets/wg-palm2.png   palm gobo shadow, upper right
  (logo, swirl and favicon are reused from ../assets/)

BEFORE LAUNCH
  1. FORM DELIVERY — same as the main site. Open index.html, find
     "REPLACE_WITH_YOUR_ACCESS_KEY" near the bottom and paste your
     Web3Forms key. Until then the contact form opens a pre-filled
     WhatsApp message to +971 52 997 4496 instead, so nothing is lost.

  2. CHECK THE DISPLAY FONT ON SCREEN
     The sand messages use "Aref Ruqaa" — Latin letterforms with an
     Arabian calligraphic feel, loaded from Google Fonts. I could not
     see it rendered while building (no font access from my end), so
     look at it before launch. To swap it, change the family in the
     DISPLAY constant near the top of the script AND in the fonts
     <link> in <head>. Good alternates, all on Google Fonts:
     Mirza, Rakkas, Lalezar, Marhey, Amiri.
     The headline is uppercased in code (ln.toUpperCase()); delete that
     call if sentence case suits the face better.

  3. PORTUGUESE COPY — the PT-BR strings are in the COPY object near the
     top of the script. Have Inaye or Lubna read them before launch; I
     drafted them but a native speaker should have the last word on
     marketing language.

  4. MESSAGES — the six sand messages are in that same COPY object, as
     COPY.en.messages and COPY.pt.messages. Each is a pair of lines:
     a short headline and a supporting line. Keep them short; long lines
     wrap badly at this size. Add or remove entries freely, the shuffle
     adapts. Message [0] is always the welcome and is never shuffled.

  5. SOCIAL LINKS — four <a> tags in the #socials nav. Add LinkedIn,
     TikTok or Facebook there whenever you want them.

WHAT'S DELIBERATELY NOT HERE
  No scroll, no gallery, no service lists. Anyone who wants the detail
  clicks "Full site" bottom-left or the wordmark top-left. That is also
  where the SEO lives — this page carries a hidden text block and
  structured data for crawlers, but a canvas-based page will never rank
  the way the full site does. That is the trade, and it is the right one
  for a bio link.
