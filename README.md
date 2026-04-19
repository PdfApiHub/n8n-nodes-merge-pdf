# n8n-nodes-merge-pdf

[![NPM Version](https://img.shields.io/npm/v/n8n-nodes-merge-pdf.svg)](https://www.npmjs.com/package/n8n-nodes-merge-pdf)
[![License](https://img.shields.io/npm/l/n8n-nodes-merge-pdf.svg)](LICENSE.md)

> Combine up to 25 PDF files into a single document — from URLs, base64, or binary input.

This is an [n8n](https://n8n.io/) community node powered by **[PDF API Hub](https://pdfapihub.com)**.

---

## 🚀 Install

1. Go to **Settings → Community Nodes** in n8n
2. Enter `n8n-nodes-merge-pdf`
3. Click **Install**

## 🔑 Setup

1. Sign up at [pdfapihub.com](https://pdfapihub.com) (free tier available)
2. Copy your API key
3. In n8n → **Credentials → New → PDF API Hub API** → paste your key

---

## ✨ Features

| Parameter | Description |
|-----------|-------------|
| **Input Type** | URLs (up to 25) or Binary files from previous nodes |
| **Output Format** | URL (hosted 30 days), Base64, or Binary File |
| **Output Filename** | Custom filename for the merged PDF |
| **Metadata** | Set title, author, subject, and keywords on the output PDF |

---

## 💡 Use Cases

- **Invoice bundles** — combine monthly invoices into one PDF
- **Report compilation** — merge multiple report sections
- **Document packages** — combine contracts, appendices, and cover pages
- **Batch processing** — merge files from cloud storage or APIs

## 📚 Resources

- [PDF API Hub Docs](https://pdfapihub.com/docs)
- [n8n Community Nodes](https://docs.n8n.io/integrations/community-nodes/)

## License

[MIT](LICENSE.md)
