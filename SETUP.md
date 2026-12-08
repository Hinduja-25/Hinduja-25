# Setting up the profile README

Everything is already filled in with your real accounts:

| | |
|---|---|
| GitHub | [Hinduja-25](https://github.com/Hinduja-25) |
| LeetCode | [712AJPwTl6](https://leetcode.com/u/712AJPwTl6/) |
| LinkedIn | [hinduja-simhadri-965419316](https://www.linkedin.com/in/hinduja-simhadri-965419316/) |
| Portfolio | <https://myportfolio-8l1x.onrender.com/> |
| Email | hindujasimhadri@gmail.com |

Publishing takes about 5 minutes.

## What's in this folder

| Path | Purpose |
|---|---|
| `README.md` | The profile page |
| `assets/banner.svg` | Animated hero banner (name, role, neural-network motif) |
| `assets/divider.svg` | Gradient section divider |
| `assets/icons/*.svg` | Self-hosted technology and social icons, all in the same tile style |
| `.github/workflows/snake.yml` | Builds the animated contribution snake every day |

## 1. Create the profile repository

1. On GitHub, create a **public** repository named exactly **`Hinduja-25`**. GitHub shows a "special repository" notice when the name is right. Don't add a README there, because you're uploading this one.
2. From this folder, push everything, including the hidden `.github` folder, to the `main` branch:

   ```bash
   git init -b main
   git add .
   git commit -m "Add profile README"
   git remote add origin https://github.com/Hinduja-25/Hinduja-25.git
   git push -u origin main
   ```

As soon as it's pushed, the profile shows your live GitHub stats, streak, activity graph and LeetCode stats. Only the snake needs the next step.

## 2. Turn on the contribution snake

1. In the repository, go to **Settings → Actions → General → Workflow permissions**, choose **Read and write permissions**, then click **Save**.
2. Open the **Actions** tab. If GitHub asks, enable workflows.
3. Select **Contribution snake** and click **Run workflow**.

After about a minute the snake is published to a new branch called `output`, and the image appears on your profile. From then on it updates every day at 00:00 UTC. It uses GitHub's built-in token, so no secret is needed.

## 3. Recommended: set your display name

Your GitHub account has no display name set, so the activity-graph card shows `Hinduja-25` as its title. To show your name instead, open <https://github.com/settings/profile>, enter **Hinduja Simadhari** in **Name**, and save. The card picks it up within a few hours.

## 4. Where each statistic comes from

Every number on the profile is read from live data. None of it is typed in by hand.

| README section | Shows | Source |
|---|---|---|
| Hero | Profile views | [github-profile-views-counter](https://github.com/antonkomarev/github-profile-views-counter) (counts from the day you publish) |
| Hero | Typing animation | [readme-typing-svg](https://github.com/DenverCoder1/readme-typing-svg) |
| GitHub Analytics | Stars earned, total commits, pull requests, issues | [github-profile-summary-cards](https://github.com/vn7n24fzkq/github-profile-summary-cards) |
| GitHub Analytics | Most used languages | github-profile-summary-cards |
| GitHub Analytics | Total contributions, current streak, longest streak | [github-readme-streak-stats](https://github.com/DenverCoder1/github-readme-streak-stats) |
| Contribution Activity | Heatmap and snake animation | [Platane/snk](https://github.com/Platane/snk) (your workflow) |
| Contribution Activity | Activity graph | github-profile-summary-cards |
| Problem Solving | Problems solved by difficulty, submission heatmap | [LeetCode Stats Card](https://github.com/JacobLinCool/LeetCode-Stats-Card) |

GitHub caches README images for a few hours, so a new commit or solved problem can take a while to show.

To count private work, open <https://github.com/settings/profile>, go to **Contribution settings**, and turn on **Include private contributions on my profile**.

### Why some popular widgets aren't used

As of December 2026, the public instances of `github-readme-stats` and `github-readme-activity-graph` are switched off (they return *deployment paused* or *payment required*). github-profile-summary-cards provides the same information and is working.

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

**Hide a language from the language card.** Add `&exclude=` to the `most-commit-language` URL, for example `&exclude=dart,html`.

**Snake colours.** Edit `color_snake` and `color_dots` in `snake.yml`. `color_dots` must have exactly five colours: an empty cell first, then low to high activity.

**Add a technology icon.** Download `https://skillicons.dev/icons?i=<name>` (the [list of names](https://github.com/tandpfun/skill-icons#icons-list) is in its README), save it as `assets/icons/<name>.svg` and add an `<img>` line to the right table cell, copying an existing one.

**Keep the details current.** Every so often, update "third-year", the CGPA and the LeetCode count in the Achievements section. The LeetCode card itself always shows the live number.

## 6. Troubleshooting

| Symptom | Fix |
|---|---|
| The snake image is broken | Run the **Contribution snake** workflow from the Actions tab (step 2) and check that it finished green. |
| The snake workflow fails with `403` when pushing | Workflow permissions are still read-only (step 2.1). |
| A card shows old numbers | GitHub caches images for a few hours. |
| The LeetCode card is empty | Make sure your LeetCode profile is public. |
| A hosted card goes down | The cards run on their authors' free servers. github-profile-summary-cards can also run as a GitHub Action in your own repo, and the streak and LeetCode cards can be self-hosted; see the links in section 4. |
