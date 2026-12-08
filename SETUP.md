# Setting up the profile README

This guide covers publishing the profile, replacing placeholders and turning on the stats that update themselves. It takes about 10 minutes.

## What's in this folder

| Path | Purpose |
|---|---|
| `README.md` | The profile page |
| `assets/banner.svg` | Animated hero banner (name, role, neural-network motif) |
| `assets/divider.svg` | Gradient section divider |
| `assets/icons/*.svg` | Self-hosted technology and social icons, all in the same tile style |
| `.github/workflows/snake.yml` | Builds the contribution heatmap snake every day |
| `.github/workflows/profile-summary-cards.yml` | Builds the stats, languages and activity-graph cards every day |

The icons are stored in the repo, so they don't depend on any icon service staying online.

## 1. Create the profile repository

1. On GitHub, create a **public** repository whose name is **exactly your GitHub username** (for example `hinduja-simadhari/hinduja-simadhari`). GitHub shows a "special repository" notice when the name is right.
2. Upload everything in this folder, including the hidden `.github` folder, to the `main` branch.

   ```bash
   git init -b main
   git add .
   git commit -m "Add profile README"
   git remote add origin https://github.com/YOUR_GITHUB_USERNAME/YOUR_GITHUB_USERNAME.git
   git push -u origin main
   ```

## 2. Replace the placeholders

`README.md` contains four placeholders. Replace every occurrence:

| Placeholder | Replace with | Example |
|---|---|---|
| `YOUR_GITHUB_USERNAME` | Your GitHub username | `hinduja-simadhari` |
| `YOUR_LEETCODE_USERNAME` | The name in your LeetCode profile URL, `leetcode.com/u/<name>/` | `hinduja_s` |
| `YOUR_LINKEDIN_ID` | The part after `linkedin.com/in/` in your LinkedIn URL | `hinduja-simadhari` |
| `YOUR_PORTFOLIO_URL` | Your full portfolio link, including `https://` | `https://hinduja.dev` |

The examples are made up. Use your own values.

To replace them all at once, run one of these in this folder after editing the values:

```powershell
# PowerShell (Windows)
(Get-Content README.md -Raw) `
  -replace 'YOUR_GITHUB_USERNAME', 'your-github-username' `
  -replace 'YOUR_LEETCODE_USERNAME', 'your-leetcode-username' `
  -replace 'YOUR_LINKEDIN_ID', 'your-linkedin-id' `
  -replace 'YOUR_PORTFOLIO_URL', 'https://your-portfolio.com' |
  Set-Content README.md -Encoding utf8
```

```bash
# Git Bash / macOS / Linux
sed -i \
  -e 's/YOUR_GITHUB_USERNAME/your-github-username/g' \
  -e 's/YOUR_LEETCODE_USERNAME/your-leetcode-username/g' \
  -e 's/YOUR_LINKEDIN_ID/your-linkedin-id/g' \
  -e 's#YOUR_PORTFOLIO_URL#https://your-portfolio.com#g' \
  README.md
```

The email address in the Connect section (`hindujasimhadri@gmail.com`) comes from the resume. Change it in both places if you want a different one shown.

If you don't have a portfolio site yet, delete the line containing `YOUR_PORTFOLIO_URL` in the Connect section rather than leaving a broken link.

## 3. Turn on the automatic stats

Both workflows run every day and can also be run by hand. They need two one-time settings.

### a. Allow workflows to push

Go to **Settings → Actions → General → Workflow permissions**, choose **Read and write permissions**, then click **Save**.

### b. Add a token for the analytics cards

The analytics cards read your contribution data through the GitHub API, so they need a personal access token.

1. Open <https://github.com/settings/personal-access-tokens/new> to create a **fine-grained token**.
   - **Expiration:** 90 days is a good choice. Set a calendar reminder to renew it.
   - **Repository access:** *Public repositories (read-only)*.
   - Leave the account permissions at their defaults.

   A **classic token** also works: create it at <https://github.com/settings/tokens/new> with the `public_repo` and `read:user` scopes.
2. Copy the token. GitHub only shows it once.
3. In your profile repository, go to **Settings → Secrets and variables → Actions → New repository secret**.
4. Name the secret **`SUMMARY_GITHUB_TOKEN`**, paste the token and save.

Never paste the token into a file. The workflow reads it from the secret.

The snake workflow uses GitHub's built-in token and needs no secret.

### c. Run both workflows once

1. Open the **Actions** tab of the repository. If GitHub asks, enable workflows.
2. Select **Contribution snake**, click **Run workflow**, then do the same for **Profile summary cards**.
3. After about 2 minutes:
   - the snake is on a new branch called `output`
   - the cards are committed to `profile-summary-card-output/tokyonight/` on `main`

Until that first run finishes, those images show as broken on the profile. That's expected.

### Optional: count private work

To include contributions from private repositories in the totals, open <https://github.com/settings/profile>, go to **Contribution settings**, and turn on **Include private contributions on my profile**. Then give the token read access to those repositories. Repository names are never shown on the cards.

## 4. Where each statistic comes from

Every number on the profile is generated from live data. None of it is typed in by hand.

| README section | Shows | Source |
|---|---|---|
| Hero | Profile views | [komarev/github-profile-views-counter](https://github.com/antonkomarev/github-profile-views-counter) (counts from the day you publish) |
| Hero | Typing animation | [readme-typing-svg](https://github.com/DenverCoder1/readme-typing-svg) |
| GitHub Analytics | Stars earned, total commits, pull requests, issues | `3-stats.svg` from [github-profile-summary-cards](https://github.com/vn7n24fzkq/github-profile-summary-cards) (workflow) |
| GitHub Analytics | Most used languages | `2-most-commit-language.svg` (workflow) |
| GitHub Analytics | Total contributions, current streak, longest streak | [github-readme-streak-stats](https://github.com/DenverCoder1/github-readme-streak-stats) |
| Contribution Activity | Heatmap and snake animation | [Platane/snk](https://github.com/Platane/snk) (workflow) |
| Contribution Activity | Activity graph | `0-profile-details.svg` (workflow) |
| Problem Solving | Problems solved by difficulty, submission heatmap | [LeetCode Stats Card](https://github.com/JacobLinCool/LeetCode-Stats-Card) |

For the LeetCode card to work, your LeetCode profile must be public.

### Why some popular widgets aren't used

As of December 2026, the public instances of `github-readme-stats` and `github-readme-activity-graph` are switched off (they return *deployment paused* or *payment required*). Those cards are generated by your own workflow instead, which is more reliable.

## 5. Customising

**Colour palette.** Everything uses one palette, taken from the `tokyonight` theme:

| Role | Hex |
|---|---|
| Card background | `#1A1B27` |
| Purple accent | `#BF91F3` |
| Blue accent | `#70A5FD` |
| Cyan accent | `#38BDAE` |
| Muted text | `#A9B1D6` |

**Typing lines.** Edit the `lines=` part of the typing-SVG URL in `README.md`. Lines are separated by `;` and spaces are written as `+`. Encode `&` as `%26`, `,` as `%2C` and `@` as `%40`.

**Hide a language from the language card.** In `profile-summary-cards.yml`, set `EXCLUDE: "Jupyter Notebook,HTML"` (or similar).

**Snake colours.** Edit `color_snake` and `color_dots` in `snake.yml`. `color_dots` must have exactly five colours: an empty cell first, then low to high activity.

**Add a technology icon.** Download `https://skillicons.dev/icons?i=<name>` (the [list of names](https://github.com/tandpfun/skill-icons#icons-list) is in its README), save it as `assets/icons/<name>.svg` and add an `<img>` line to the right table cell, copying an existing one.

**Keep the details current.** Update "third-year", the class year and the CGPA in the Achievements section as they change.

## 6. Troubleshooting

| Symptom | Fix |
|---|---|
| Snake or analytics images are broken | Run both workflows from the Actions tab (step 3c) and check that they finished green. |
| Profile summary cards workflow fails with `401` or `Bad credentials` | The token has expired or the secret name is wrong. Create a new token and update `SUMMARY_GITHUB_TOKEN`. |
| Workflow fails with `403` when pushing | Workflow permissions are still read-only (step 3a). |
| A card shows old numbers | GitHub caches images for a few hours. The cards refresh daily. |
| The LeetCode card says the user isn't found | Check the username in your LeetCode profile URL and make sure the profile is public. |
| A hosted card (streak, LeetCode, typing, views) goes down | These run on their authors' servers. Both the streak and LeetCode projects can be self-hosted for free; see the links in section 4. |
