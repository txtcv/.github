# txtcv

**A better `$HOME` for your CV**

txtcv is a CLI-first plaintext CV builder for software developers. Keep your CV in YAML
or JSON following the [JSON Resume schema], edit it in your favorite `$EDITOR`, and
track changes in version control. Keep job applications alongside your CV as Markdown
files.

Validate your CV offline, preview it locally, and save it as a PDF from your browser. No
account, watermark, or export limit.

## 🚀 Quick start

Install with [Homebrew](https://brew.sh) on macOS or Linux:

```sh
brew install --HEAD txtcv/tap/txtcv
```

This builds the latest `main` branch from source, with Go installed as a build
dependency.

Create a sample CV, replace the placeholder details in `cv.yaml`, then validate and
preview it:

```sh
txtcv init
txtcv validate
txtcv serve
```

Prefer JSON? Use `txtcv init --format json` to create `cv.json` instead.

Open http://localhost:9090. The preview reloads when you save your CV.

## 🎨 Choose a theme

Choose from `default`, `minimal`, `code`, or `creative` in your CV:

```yaml
meta:
  txtcv:
    theme: code
```

Or override it for a preview with `txtcv serve --theme creative`.

## 📄 Save as PDF

Use your browser's **Print to PDF**. The preview includes A4 print styles with margins
and page-break rules. Use 100% scale, disable browser headers and footers, and enable
background graphics to preserve colors.

PDF creation happens locally in your browser.

## 💼 Track job applications

From your CV directory, add an application, list your applications, and show one by ID:

```sh
txtcv jobs add --company Acme --role "Software Engineer" --status applied
txtcv jobs
txtcv jobs show acme-software-engineer
```

Edit `jobs/acme-software-engineer.md` to update the status or add interview notes. With
`txtcv serve` running, choose **Jobs** above your CV and select a role to read its
details. Refresh the page after editing an application.

[JSON Resume schema]: https://jsonresume.org
