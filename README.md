# ChatGPT Billing Demo

Repository: https://github.com/Gngashis/chatgpt-billing  
Live website: https://gngashis.github.io/chatgpt-billing/

An unofficial, static front-end payment simulation. It prominently states: “Unofficial Payment Simulation — Not affiliated with OpenAI.” It is not affiliated with or endorsed by OpenAI. The displayed demo customer is Benjamin Gurung with a masked sample email. The Plus price of ₹2,999 for 3 months and the one-month complimentary-access offer for another demo user are fictional simulations. Prices and payment results are fictional; it cannot create a subscription, collect or store real payment details, or transfer money.

## Edit the site

1. Open `index.html` in a text editor or an AI coding assistant such as Venice AI.
2. Describe the change you want and ask the assistant to edit this single file.
3. Keep the unofficial simulation labels visible. Do not add real card collection, payment processing, API keys, or data transmission.
4. Preview locally by opening `index.html` in a browser. The card and QR flows are local simulations.

## Redeploy

The site is hosted free with GitHub Pages. Every push to `main` automatically deploys the latest `index.html`:

```sh
git add index.html
git commit -m "Describe your change"
git push origin main
```

GitHub Actions copies `index.html` into a temporary deployment folder and publishes it to Pages. Check the **Actions** tab in the repository for deployment status. The published website is https://gngashis.github.io/chatgpt-billing/.

## Project files

- `index.html` — all page markup, styles, and simulation code
- `.github/workflows/deploy.yml` — automatic GitHub Pages deployment
