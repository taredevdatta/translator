# 🇮🇳 Indian Languages Translator (21 Languages Batch Web App)

A lightweight, single-file static web application that translates any input text simultaneously across **21 Indian languages** and their standard Google Translate ISO-639 codes—built specifically for zero-cost hosting on **GitHub Pages**.

---

## ✨ Features

- **21 Indian Languages & ISO Codes:** Translates simultaneously into Assamese (`as`), Bengali (`bn`), Bhojpuri (`bho`), Dogri (`doi`), Gujarati (`gu`), Hindi (`hi`), Kannada (`kn`), Konkani (`gom`), Maithili (`mai`), Malayalam (`ml`), Manipuri / Meiteilon (`mni-Mtei`), Marathi (`mr`), Mizo (`lus`), Nepali (`ne`), Odia (`or`), Punjabi (`pa`), Sanskrit (`sa`), Sindhi (`sd`), Tamil (`ta`), Telugu (`te`), and Urdu (`ur`).
- **Dual Display Modes:**
  - **Card Grid View:** Clean, searchable cards with individual **Copy** and **Refresh** actions.
  - **Spreadsheet Row View:** Mirrors a horizontal Google Sheets / Excel layout (`Language Name` → `ISO Code` → `Translated Text`) with a one-click **Copy Row** button for direct pasting into spreadsheets.
- **CSV Export (UTF-8 BOM):** Download a ready-to-open `.csv` file formatted with proper UTF-8 encoding so regional Indian scripts render cleanly in Microsoft Excel and Google Sheets.
- **Proper Script & RTL Support:** Uses `Noto Sans` typography and automatic right-to-left (`dir="rtl"`) alignment for Urdu (`ur`) and Sindhi (`sd`).
- **Zero Backend / Zero API Keys:** Runs 100% client-side in the visitor's browser—each user gets their own isolated session with no multi-user edit collisions.

---

## 📋 Supported Languages & ISO Codes

| # | Language | ISO Code | Script Direction | # | Language | ISO Code | Script Direction |
| :- | :--- | :--- | :--- | :- | :--- | :--- | :--- |
| 1 | **Assamese** | `as` | LTR | 12 | **Marathi** | `mr` | LTR |
| 2 | **Bengali** | `bn` | LTR | 13 | **Mizo** | `lus` | LTR |
| 3 | **Bhojpuri** | `bho` | LTR | 14 | **Nepali** | `ne` | LTR |
| 4 | **Dogri** | `doi` | LTR | 15 | **Odia (Oriya)** | `or` | LTR |
| 5 | **Gujarati** | `gu` | LTR | 16 | **Punjabi** | `pa` | LTR |
| 6 | **Hindi** | `hi` | LTR | 17 | **Sanskrit** | `sa` | LTR |
| 7 | **Kannada** | `kn` | LTR | 18 | **Sindhi** | `sd` | RTL |
| 8 | **Konkani** | `gom` | LTR | 19 | **Tamil** | `ta` | LTR |
| 9 | **Maithili** | `mai` | LTR | 20 | **Telugu** | `te` | LTR |
| 10 | **Malayalam** | `ml` | LTR | 21 | **Urdu** | `ur` | RTL |
| 11 | **Manipuri (Meiteilon)** | `mni-Mtei` | LTR | | | | |

---

## 🚀 How to Deploy on GitHub Pages

1. **Create a GitHub Repository:**
   - Sign in to [GitHub](https://github.com) and create a new **Public** repository (e.g., `indian-languages-translator`).
2. **Upload the Files:**
   - Upload `index.html` and this `README.md` file to the root directory of your repository.
3. **Enable GitHub Pages:**
   - Open your repository **Settings** → **Pages**.
   - Under **Build and deployment**, set **Source** to **Deploy from a branch**.
   - Select the `main` branch and `/ (root)` folder, then click **Save**.
4. **Access Your Live Site:**
   - Wait 1–2 minutes and refresh the Pages settings page to find your live URL:
     ```text
     https://<your-username>.github.io/indian-languages-translator/
     ```

---

## 🛠️ Project Structure

```text
indian-languages-translator/
├── index.html      # Complete self-contained HTML, Tailwind CSS, and JS app
└── README.md       # Documentation and deployment instructions
```

---

## 💡 Usage Tips

- **Keyboard Shortcut:** Press `Ctrl + Enter` (or `Cmd + Enter` on Mac) inside the text box to translate immediately.
- **Auto-Detect Source:** Leave the source dropdown on **Auto-detect** to translate from English or any regional language into all 21 Indian languages.
- **Rate Limits:** Requests are automatically batched in waves of 7 to avoid browser or endpoint throttling. If an individual card fails due to a temporary network hiccup, click **Refresh** on that card.

---

## 📄 License

Open-source and free to use, modify, and share for educational, research, and localization workflows.