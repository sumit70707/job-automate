# JobAutomate 🚀

A lightweight, single-file job application automation tool built with pure HTML, CSS, and JavaScript. Fill in the HR email, company name, and position — and send a professional application email instantly with resume links included.

**Live Demo:** [job-automate-1d3c0e.netlify.app](https://job-automate-1d3c0e.netlify.app)

---

## Screenshots

> Fill in 3 fields → preview the email → hit Send. Done.

![JobAutomate UI](https://i.imgur.com/placeholder.png)

---

## Features

- One-click job application email sending
- Live email preview before sending
- Auto-fills company name and position into the email body
- Resume and cover letter links embedded via Google Drive
- Deployed on Netlify — no backend required
- Powered by [EmailJS](https://www.emailjs.com/) (free tier)

---

## Tech Stack

| Layer       | Technology          |
|-------------|---------------------|
| Frontend    | HTML, CSS, JavaScript (Vanilla) |
| Email API   | EmailJS             |
| Resume Host | Google Drive        |
| Deployment  | Netlify             |

---

## Project Structure

```
job-automate/
├── index.html        # Main application (entire app in one file)
└── README.md         # Project documentation
```

---

## How It Works

1. User enters HR email, company name, and position
2. App dynamically generates a personalized email body
3. On clicking **Send Application**, EmailJS sends the email from your Gmail
4. The email body includes Google Drive links to:
   - Resume (Java Developer)
   - CDAC Resume
   - Cover Letter

---

## Setup & Deployment

### 1. Clone the repository

```bash
git clone https://github.com/sumit70707/job-automate.git
cd job-automate
```

### 2. Configure EmailJS

Open `index.html` and replace the following constants with your own EmailJS credentials:

```javascript
emailjs.init('YOUR_PUBLIC_KEY');

await emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', { ... });
```

To get these credentials:
- Sign up at [emailjs.com](https://www.emailjs.com/)
- Create an Email Service (connect your Gmail)
- Create a Template with these variables:
  - `{{email}}` → To Email field
  - `{{subject}}` → Subject field
  - `{{message}}` → Body (Edit Content area)
- Copy your **Service ID**, **Template ID**, and **Public Key**

### 3. Update Resume Links

Replace the Google Drive links in `index.html` with your own:

```javascript
const RESUME_LINK = 'https://drive.google.com/file/d/YOUR_FILE_ID/view';
const CDAC_LINK   = 'https://drive.google.com/file/d/YOUR_FILE_ID/view';
const COVER_LINK  = 'https://drive.google.com/file/d/YOUR_FILE_ID/view';
```

Make sure each file is shared as **"Anyone with the link can view"**.

### 4. Deploy on Netlify

**Option A — Drag & Drop (easiest):**
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop `index.html`
3. Your app is live instantly!

**Option B — Connect GitHub repo:**
1. Push this repo to GitHub
2. Go to [netlify.com](https://netlify.com) → New Site → Import from GitHub
3. Select repo → Deploy (no build command needed)

---

## EmailJS Template Setup

In your EmailJS template, set:

| Field      | Value         |
|------------|---------------|
| To Email   | `{{email}}`   |
| Subject    | `{{subject}}` |
| Body       | `{{message}}` |

> Make sure **Auto-escape variables** is OFF in the Settings tab so line breaks render correctly.

---

## Customization

To change the email body, edit the `getEmailBody()` function in `index.html`:

```javascript
function getEmailBody(position, company) {
  return `Dear Hiring Team,
  
  I am writing to apply for the "${position}" position at "${company}"...
  `;
}
```

---

## License

MIT License — free to use and modify.

---

## Author

**Sumit Shelke**
- Email: sumitshelke707@gmail.com
- LinkedIn: [linkedin.com/in/sumit-shelke](https://linkedin.com/in/sumit-shelke/)
- GitHub: [github.com/sumit70707](https://github.com/sumit70707)
