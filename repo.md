# Yanai Elazar's Academic Website Repository

This repository contains the source code for Yanai Elazar's academic website, hosted at [yanaiela.github.io](https://yanaiela.github.io). The website showcases research publications, presentations, blog posts, and other academic activities.

## Repository Structure

```
yanaiela.github.io/
├── index.html              # Main homepage
├── publications.html       # Publications page
├── talks.html             # Invited talks page
├── group.html             # Research group page
├── data/                 # publications.json, the list of papers
├── bibtex/               # BibTeX citation files
├── papers/               # PDF files of papers
├── presentations/        # Presentation slides and posters
├── posts/               # Blog posts and articles
├── figs/                # Images and figures
├── css/                 # Stylesheets
├── js/                  # JavaScript files
├── vendor/              # Third-party libraries (Bootstrap, jQuery)
└── useful/              # Utility files
```

## Website Features

- **Responsive Design**: Built with Bootstrap for mobile-friendly viewing
- **Publications Management**: Organized by year with links to papers, code, and resources
- **BibTeX Integration**: Each publication has an associated BibTeX file for citations
- **Blog Posts**: Academic blog posts and tutorials
- **Presentations**: Collection of slides and posters from conferences and talks
- **Research Group**: Information about current and past group members

## Adding a New Paper

Follow these steps to add a new publication to the website:

### 1. Prepare Required Files

Before adding the paper to the website, gather the following:

- **Paper PDF** (optional): If available, place in the `papers/` directory
- **BibTeX citation**: Create a `.bib` file in the `bibtex/` directory
- **Code repository link** (optional)
- **Demo/webpage link** (optional)
- **Presentation slides** (optional): Place in the `presentations/` directory

### 2. Create BibTeX File

1. Create a new `.bib` file in the `bibtex/` directory with a descriptive filename (e.g., `my-paper-title.bib`)
2. Format the BibTeX entry following this template:

```bibtex
@inproceedings{unique-key-name,
  title={Your Paper Title},
  author={Author One and Author Two and Yanai Elazar and Author Four},
  booktitle={Conference/Journal Name},
  year={2026}
}
```

**Important Notes:**
- Use a unique key name for the citation
- Ensure "Yanai Elazar" appears in the author list
- Use the full conference/journal name

### 3. Add the Paper to `data/publications.json`

The publications page is generated from `data/publications.json` by `js/publications.js`, so there is no HTML to edit. Add an object to the list:

```json
{
  "title": "Your Paper Title",
  "authors": "Author One, Author Two, Yanai Elazar, Author Four",
  "venue": "Conference/Journal Name 2026",
  "year": 2026,
  "bibtex": "/bibtex/my-paper-title.bib",
  "paperType": "long",
  "links": {
    "paper": "https://arxiv.org/abs/paper-id",
    "code": "https://github.com/username/repo",
    "slides": "presentations/my-paper-slides.pdf"
  }
}
```

`title`, `authors`, `venue`, `year` and `bibtex` are required. Leave out any other field or link that the paper doesn't have. The file must stay valid JSON: separate entries with commas, and don't put a comma after the last field.

**Order:** The page groups papers by `year`, newest first, and creates the year headings itself. Within a year, papers appear in the same order as in the file.

### 4. Links and Badges

Each key under `links` becomes a badge:

| Key | Badge |
| --- | --- |
| `paper` | Paper page (arXiv, ACL Anthology, etc.) |
| `code` | Code repository |
| `resource` | Dataset or other resource |
| `models` | Released models |
| `featured` | Featured coverage |
| `demo` | Live demo |
| `webpage` | Paper webpage |
| `blog` | Blog post |
| `projectPage` | Project page |
| `slides` | Slides or poster; set `slidesLabel` next to it (e.g., `"poster"`) to change the label |
| `video` | Recorded talk |

The `bibtex` badge is added automatically from the `bibtex` field.

### 5. Author Names

- **Yanai Elazar**: Write the name in plain text. The page underlines and italicizes it.
- **Equal contribution**: Put an asterisk before each name: `*Author One, *Author Two`

### 6. Optional Fields

These go next to `title`, not under `links`:

- `paperType`: `"long"`, `"short"`, `"journal"` or `"workshop"`. Use `paperTypeUrl` to make this badge a link.
- `award`: Text shown after the venue, e.g., `"🏆 Best Paper Award"`
- `note`: An extra line under the venue (may contain HTML)
- `press`: Press coverage, as a list of `{"name": "...", "url": "..."}`
- `extraDemos`: More demo badges, as a list of `{"label": "...", "url": "..."}`

For a preprint, set `venue` to `"arxiv"`.

### 7. File Organization Tips

- **Paper PDFs**: Use descriptive filenames (e.g., `bias-amplification-paradox.pdf`)
- **BibTeX files**: Match the filename to the paper topic (e.g., `bias-amplification-paradox.bib`)
- **Presentations**: Include conference/venue in filename (e.g., `my-paper-emnlp24.pdf`)

### 8. Testing Your Changes

1. Run `npm start` (see [Local Development](#local-development)) and open http://localhost:3000/publications.html. Opening the file directly doesn't work, because the browser can't load the JSON that way.
2. Refresh the page after editing the JSON file; only HTML and CSS changes reload automatically
3. Check that the paper appears under the right year and that its links work
4. Click its bibtex badge and check that the citation appears
5. Check the page at a mobile width

## Development Setup

### Local Development

1. Clone the repository:
```bash
git clone https://github.com/yanaiela/yanaiela.github.io.git
cd yanaiela.github.io
```

2. Install dependencies:
```bash
npm install
```

3. Start the local development server:
```bash
npm start
```

This serves the site at http://localhost:3000 and reloads the page when an HTML or CSS file changes.

`npm start` also replaces everything in `vendor/` with the versions set in `package.json`. To upgrade Bootstrap or jQuery, change the version there, run `npm install` and `npm start`, and commit the result. Don't edit files in `vendor/` by hand.

### Dependencies

The website uses:
- **Bootstrap 5**: CSS framework for responsive design
- **jQuery**: JavaScript library for interactive features
- **Font Awesome**: Icon fonts
- **Academicons**: Academic-specific icons
- **MathJax**: Mathematical notation rendering
- **Highlight.js**: Code syntax highlighting

## Maintenance Notes

- The website is automatically deployed via GitHub Pages when changes are pushed to the `main` branch
- All external links should be verified periodically
- BibTeX files should be validated for proper formatting
- Images should be optimized for web delivery
- The website includes Google Analytics tracking

## Contact

For questions about the website or repository, contact Yanai Elazar or create an issue in the repository.