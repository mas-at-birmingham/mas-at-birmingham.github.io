# Multi-Agent Systems @ Birmingham (MAS@B)

This repository hosts the official website for **Multi-Agent Systems @ Birmingham (MAS@B)**, served via GitHub Pages at [`https://mas-at-birmingham.github.io`](https://mas-at-birmingham.github.io).

The site is built with pure Markdown and Jekyll to keep it clean, fast, text-focused, and easy for any group member to update via standard GitHub Pull Requests.

## 📁 Website Structure & File Directory

The site structure is intentionally flat and straightforward:

```text
mas-at-birmingham.github.io/
├── _config.yml        # Site metadata, footer details, theme, and header navigation
├── Gemfile            # Local Ruby dependencies matching GitHub Pages
├── index.md           # Homepage (/)
├── members.md         # Member profiles & research interests (/members)
├── schedule.md        # Session schedule (/schedule)
├── funding.md         # Funding calls and joint proposals (/funding)
├── sessions/          # One page per session that needs details or a write-up
├── assets/main.scss   # Small style tweaks on top of the Minima theme
├── assets/slides/     # Slide PDFs from past talks
└── README.md          # Repository documentation & local setup guide
```

## 🤝 How to Contribute

Group members are encouraged to keep their profiles and seminar schedules up to date.

### Adding Yourself to `members.md`

The easiest way is to fill in the [MAS@B sign-up form](https://forms.cloud.microsoft/e/wggZN2L0xD) and we'll add you. Or do it yourself:

1. Fork this repository or create a new branch.
2. Open `members.md` and add your profile under the right section (PhD Researchers, Postdocs or Faculty), in alphabetical order by first name (the name as written):
```markdown
### Your Name
* **Focus Areas:** Cooperative MARL, Swarm Robotics, Game Theory
* **Contact:** [username@bham.ac.uk](mailto:username@bham.ac.uk)
* [Website](https://your-website.com)
```
No titles (Dr., Prof.) or job titles are needed: the section says it. If you hold another position, add `* **Also:**` (e.g. Senior Research Engineer). Organisers have `{: .organiser}` on the line under their name, which adds a small "organiser" tag.

3. Submit a **Pull Request**.

### Adding a Session to `schedule.md`

1. Add a row to the **Upcoming Sessions** table in `schedule.md` with the date, session title, speakers and location. (All sessions start at 11:00, so there's no time column.)
2. Submit a **Pull Request**.

After a session, move its row to the **Past Sessions** table.

### Adding Slides or a Write-up

* **Slides:** add the PDF to `assets/slides/`, named `YYYY-MM-DD-surname.pdf` (e.g. `2026-11-19-wentzel.pdf`). Then link it in the session's **Materials** cell: `[Slides](assets/slides/2026-11-19-wentzel.pdf)`.
* **Session page or write-up:** copy `sessions/2026-12-03-panel.md`, name it `YYYY-MM-DD-short-name.md`, and link it from the session title in the table. Fill in **What We Discussed** after the session.

## 🛠️ Running the Site Locally

Follow these steps to preview changes on your computer before pushing to GitHub.

### 1. Prerequisites
GitHub Pages dependencies (specifically Jekyll and Liquid) require an older version of Ruby to build properly. Install **Ruby 3.1** and **Git** for your operating system:

* **macOS:** 
  Use Homebrew to install Ruby 3.1:
  ```bash
  brew install ruby@3.1 git
  ```

* **Linux (Ubuntu/Debian):**
  ```bash
  sudo apt update && sudo apt install ruby3.1 ruby3.1-dev build-essential zlib1g-dev git
  ```

* **Windows:**
Download and install [RubyInstaller with DevKit](https://rubyinstaller.org/). (We recommend choosing a **Ruby 3.1.x** version).

Ensure ruby is added to your system path. On macOS:
```bash
echo 'export PATH="$(brew --prefix ruby@3.1)/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```
You can verify your active version by running `ruby -v` in your terminal.

### 2. Clone the Repository

```bash
git clone https://github.com/mas-at-birmingham/mas-at-birmingham.github.io.git
cd mas-at-birmingham.github.io
```

### 3. Install Dependencies

Ensure `Gemfile` is in the repository root, then run:

```bash
gem install bundler
bundle install
```

> *Note for macOS/Linux:* If you hit permission issues, run `bundle config set --local path 'vendor/bundle'` before `bundle install` to install gems inside the project folder without root permissions.

### 4. Start the Local Server

```bash
bundle exec jekyll serve --livereload
```

### 5. View in Browser

Open **`http://localhost:4000`** in your web browser. The server will automatically reload when you make changes to any `.md` file.
