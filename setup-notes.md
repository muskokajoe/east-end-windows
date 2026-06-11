# East End Windows — Setup Notes

## Step 1: Hosting (Cloudflare Pages + GitHub)

1. Create a free account at github.com and create a **private repository** called `east-end-windows`
2. Upload the entire `site/` folder to the repository (drag and drop works in GitHub's web UI)
3. Create a free account at cloudflare.com
4. Go to **Workers & Pages → Create → Pages → Connect to Git**
5. Connect your GitHub account and select the `east-end-windows` repository
6. Set **Root directory** to `site` (or leave blank if you uploaded site/ contents directly)
7. Click **Save and Deploy** — Cloudflare gives you a free `*.pages.dev` URL instantly

**To update the site later:** edit any file directly in GitHub's web editor → Cloudflare redeploys automatically within ~30 seconds.

---

## Step 2: Custom Domain

1. Buy a `.ca` domain (e.g. `eastendwindows.ca`) — Cloudflare Registrar is cheapest (~$14/yr)
2. In Cloudflare Pages, go to your project → **Custom Domains → Set up a custom domain**
3. Follow the prompts — SSL is automatic and free

---

## Step 3: Connect Quote Form to Google Sheets (Option A — Google Forms)

1. Go to forms.google.com → create a new form
2. Add fields: Name, Phone, Address, Service, Timing, Notes
3. Click the **Responses** tab → click the Google Sheets icon → create a new spreadsheet
4. From your form, click **⋮ (More) → Get pre-filled link**
5. Fill in dummy data → click **Get link** → copy the URL
6. From the URL, extract each field's `entry.XXXXXXXX` ID
7. In `index.html`, change `<form action="YOUR_URL" method="POST">` and update each `name="entry.XXXXXXXX"` attribute
8. Remove the `e.preventDefault()` line in the JavaScript at the bottom

**Tip:** The Google Form URL format is `https://docs.google.com/forms/d/e/XXXXX/formResponse`

---

## Step 4: Connect Quote Form to Google Sheets (Option B — Formspree, easier)

1. Sign up at formspree.io (free up to 50 submissions/month)
2. Create a new form → copy your endpoint URL (looks like `https://formspree.io/f/XXXXXXXX`)
3. In `index.html`, change `<form action="https://formspree.io/f/XXXXXXXX" method="POST">`
4. Remove the `e.preventDefault()` line in the JavaScript at the bottom
5. Done — submissions land in your Formspree dashboard and email

---

## Step 5: Connect D2D App Logs to Google Sheets

This uses a Google Apps Script webhook. The app already saves logs to the device (localStorage), but this sends a copy to a shared Google Sheet so founders can see all reps' logs in one place.

### Apps Script setup:

1. Go to script.google.com → click **+ New Project**
2. Replace the default code with this:

```javascript
function doPost(e) {
  try {
    const data = JSON.parse(e.postData.contents);
    const sheet = SpreadsheetApp.openById('YOUR_SHEET_ID').getActiveSheet();
    sheet.appendRow([
      data.ts,
      data.address,
      data.outcome,
      data.notes || ''
    ]);
    return ContentService.createTextOutput('OK');
  } catch(err) {
    return ContentService.createTextOutput('Error: ' + err);
  }
}
```

3. Create a Google Sheet at sheets.google.com — add headers in row 1: `Timestamp | Address | Outcome | Notes`
4. Copy the Sheet's ID from its URL (the long string between `/d/` and `/edit`)
5. Replace `YOUR_SHEET_ID` in the script above
6. In Apps Script: **Deploy → New deployment → Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
7. Click **Deploy** → copy the web app URL
8. In `site/app/index.html`, find this line: `const WEBHOOK_URL = '';`
9. Replace it with: `const WEBHOOK_URL = 'https://script.google.com/macros/s/XXXXX/exec';`

After this, every lead logged in the app will appear in your Google Sheet within seconds.

---

## TODO Checklist (fill these in before launching)

- [ ] **WhatsApp number:** Search for `1XXXXXXXXXX` in `index.html` and replace all 4 instances with your number (digits only, no spaces — e.g. `14161234567`)
- [ ] **Pricing:** Search for `$TBD` in `index.html` and set your three package starting prices
- [ ] **Hero photo:** Replace the placeholder div in `index.html` with `<img src="assets/hero.jpg" ...>` — save a compressed crew photo to `site/assets/hero.jpg`
- [ ] **Before/after photo:** Same process for the testimonials section placeholder
- [ ] **Testimonials:** Replace the placeholder quotes with real customer quotes (get permission!)
- [ ] **Insurance details:** Search for `[liability coverage details` in `app/index.html` and fill in your actual coverage
- [ ] **D2D Pricing:** In `app/index.html`, update the `PRICING` object at the top of the script with your actual per-window rates
- [ ] **Form connection:** Follow Step 3 or Step 4 above to connect the quote form to a real backend
- [ ] **Logs webhook:** Follow Step 5 above to connect the D2D app's lead log to Google Sheets
