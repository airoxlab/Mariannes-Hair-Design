# Marianne's Hair Design: sample site

A one-page sample website for **Marianne’s Hair Design LLC**, Marianne Thomas's hair salon at 160 S 2nd St, Byesville, Ohio. Phone and text: (740) 680-7793.

Live URL: https://mariannes-hair-design.apps.airoxlab.com/

## What's here

- `index.html`: the whole site in one file (inline CSS and JS, Google Fonts Tenor Sans + Commissioner). Mobile-first and dark-mode aware, with a sticky Call/Text bar on phones.
- Sections: hero (the decorated shop window), info strip, "Every appointment starts with a call" (how booking works), services, retail and gift certificates, recent work, the salon, the team, client words, a text-a-question form, and how to find the salon.
- There is **no online booking** on purpose. Every button is Call or Text, and the form only opens the visitor's texting app with a question for the salon (name, phone, what they're thinking about, a note about their hair, a good time to get back to them). If the texting app doesn't open, the message is shown with a Copy button.
- `img/`: WebP photos, `og.jpg` (1200x630 share image), favicon and Apple touch icon.
- Sendra tracking: the tracker script, `data-section` / `data-track` names, and a `Quote request sent · <service>` event when the form is sent.

## Sources

- The salon's Facebook page: https://www.facebook.com/people/Mariannes-Hair-Design-LLC/61551531569933/ (address, posts, photos, team introductions, reviews).
- The salon's Google listing: https://maps.google.com/?cid=8403137618252807991 (address, phone, storefront photo, accessibility).
- Byesville Business Association's Business of the Month post, April 2026.
- Photos are the salon's own. No stock photos. Reviews and comments are quoted word for word from Facebook.
- Hours and prices aren't published anywhere current, so the site shows neither and points people to the phone.

## Deploy

Static files only. Upload the folder to any static host (GitHub Pages, Netlify, nginx) with `index.html` at the root. No build step. Canonical, Open Graph and JSON-LD already point at the live URL above.
