# HTML contact form starter

A one-page contact form for any static site. No backend, no build step, no dependencies. Messages are delivered by [Formpit](https://formpit.com), a form backend with a reply inbox: you get each message by email and can reply from the dashboard.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/jeyk333/formpit-html-contact-form)
[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/jeyk333/formpit-html-contact-form)

## Setup (2 minutes)

1. Create a free form at [formpit.com](https://formpit.com). The free plan covers 500 submissions a month on unlimited forms, no card needed.
2. Copy your form's endpoint, which looks like `https://formpit.com/f/abc123`.
3. In `index.html`, replace `YOUR_FORM_ID` with your form's id.
4. Open `index.html` in a browser, or deploy it anywhere: GitHub Pages, Vercel, Netlify, Cloudflare Pages.

## What's included

- Name, email and message fields with browser validation
- Sends with `fetch`, so visitors stay on the page and see a success or error message
- Still works without JavaScript: the form posts normally and Formpit shows a thank-you page
- A hidden honeypot field (`_gotcha`) that catches simple bots
- A `_subject` field that sets the subject of the email you receive

## Customize

- **Add a field:** add any input with a `name`, for example `<input name="phone">`. It shows up in your submissions automatically.
- **Change the email subject:** edit the `_subject` value.
- **Send visitors to your own thank-you page:** add `<input type="hidden" name="_redirect" value="https://yoursite.com/thanks">` and remove the `<script>` block.
- **Replies:** the `email` field is used as the reply-to address, so you can answer from your Formpit inbox.

## More guides

- [Formpit docs](https://formpit.com/docs)
- [Contact form for a portfolio site](https://formpit.com/blog/portfolio-contact-form)
- [Contact form on Vercel, Netlify and Cloudflare Pages](https://formpit.com/integrations)

## License

MIT
