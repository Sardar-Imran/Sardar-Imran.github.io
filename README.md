# Sardar Al Imran: personal academic website

This folder is a complete website. It needs no server, database or paid plan.

```
index.html                     page design (you never need to edit this)
content.js                     ALL your text: bio, notes, publications, projects, contact key
assets/photo.jpg               your portrait
assets/Sardar_Al_Imran_CV.pdf  the CV visitors download
```

---

## 1. Put the site online (free, about 10 minutes)

Recommended host: **GitHub Pages**. It is free, permanent and widely used for academic
sites, and you can edit the site in your browser later.

1. Create a free account at **github.com**. Pick your username carefully, because it
   becomes your web address. For example, the username `sardaralimran` gives
   `https://sardaralimran.github.io`.
2. Click **+ → New repository**.
   - Repository name: exactly `USERNAME.github.io` (your own username)
   - Visibility: **Public**
   - Click **Create repository**.
3. On the new page, click **uploading an existing file**.
   Drag in `index.html`, `content.js`, `README.md` **and the `assets` folder**.
   Click **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment*, set
   *Source* to **Deploy from a branch**, *Branch* to **main** and **/(root)**, then **Save**.
5. Wait 1 to 2 minutes, then open `https://USERNAME.github.io`. Your site is live.

Add this address to your email signature, Google Scholar, ORCID, LinkedIn and your
BRAC University profile.

**Own domain (optional).** If you later buy a domain such as `sardaralimran.com`,
enter it under *Settings → Pages → Custom domain* and follow GitHub's DNS steps.

---

## 2. Change anything, whenever you need

All the text is in **content.js**. You never need to touch `index.html`.

1. Open your repository on github.com and click **content.js**.
2. Click the **pencil icon** (Edit this file).
3. Make your change, then click **Commit changes**.
4. The live site updates in about a minute. Refresh the page to see it.

### Add a publication
Copy one existing line in the `publications:` list, paste it at the top of the list,
and change the text:

```js
{ year: 2027, type: "article", authors: "Imran, S. A., Coauthor, B.", title: "Your title", venue: "Journal name", details: "12(3), 45–60", url: "https://doi.org/10.xxxx/xxxxx" },
```

`type` can be `"article"`, `"chapter"`, `"abstract"` or `"commentary"`.
Your name is highlighted automatically, and the filters and counts update themselves.

### Add a note
Copy one `{ date: ..., title: ..., text: ..., link: ... },` block in `notes:` and edit it.
Use the date format `"2027-01-31"`. Notes are sorted by date automatically.
Leave `link: ""` empty if there is nothing to link to.

### Replace the CV or photo
In the repository, open the `assets` folder, click **Add file → Upload files** and upload
the new file **with exactly the same name** (`Sardar_Al_Imran_CV.pdf` or `photo.jpg`).
It replaces the old one.

### Three rules that keep the page working
- Keep every piece of text inside `"double quotes"`. If the text itself needs a
  double quote, type `\"`.
- Keep the comma at the end of each item.
- If the page ever shows the orange message "content.js has an error", open content.js,
  click **History**, and restore the previous version, or fix the missing comma or quote.

---

## 3. The contact form

Messages are delivered by **Web3Forms** (free plan: 250 messages a month) to the
email address you registered the access key with. The key is already set in
`content.js` (`web3formsKey`). It is designed to be public, so it is safe in the code.

- Send yourself a test message once the site is live.
- If the first message lands in spam, mark it **Not spam** so later ones arrive in your inbox.
- Turn on email notifications on your phone to see messages instantly.
- The form cannot send from the claude.ai preview; it works on the live site.

## 4. Preview on your own computer

Double-click `index.html` to open it in your browser. Everything except the
fonts (which need internet) works offline.
