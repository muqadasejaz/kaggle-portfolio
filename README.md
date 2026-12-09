# Kaggle Portfolio · Muqadas Ejaz

<div align="center">

![Kaggle portfolio preview](screenshots/hero.jpg)

### Kaggle Datasets Grandmaster · #5 in the world · Notebooks Master

[![Kaggle](https://img.shields.io/badge/Kaggle-Profile-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/muqaddasejaz)
[![Portfolio](https://img.shields.io/badge/Portfolio-muqadas--ejaz.vercel.app-FFC928?style=for-the-badge&labelColor=0B0B0A)](https://muqadas-ejaz.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-muqadasejaz-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/muqadasejaz)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muqadasejaz/)

</div>

---

## About

A one-page portfolio of my Kaggle work, in the same black and yellow style as my [main portfolio](https://muqadas-ejaz.vercel.app). It brings together my Kaggle profile, rankings, datasets, notebooks and certificates, with GitHub and Kaggle links for everything.

**Live site:** [kaggle-portfolio-Muqadas Ejaz.vercel.app](https://kaggle-portfolio.vercel.app/) <!-- update once your Vercel address is set -->

---

## What's on the page

| Section | What it shows |
|---|---|
| **Profile** | Name, Kaggle username, education, domain and location |
| **Kaggle Achievements** | Datasets Grandmaster (rank 5 of 10,598, highest #4) and Notebooks Master (rank 169 of 62,221, highest #162), 38 dataset medals, and the Kaggle leaderboard screenshot |
| **Datasets** | Top 9 of my 26 datasets with rows, columns and files, plus GitHub and Kaggle links |
| **Notebooks** | Top 9 of my 51 notebooks with Kaggle and GitHub links |
| **Certificates** | 5-Day AI Agents Intensive Course with Google, Intro to Machine Learning, Intro to AI Ethics |

---

## Screenshots

### Kaggle Achievements
![Kaggle achievements](screenshots/achievements.jpg)

### Datasets
![Top datasets](screenshots/datasets.jpg)

### Notebooks
![Top notebooks](screenshots/notebooks.jpg)

### Certificates
![Kaggle certificates](screenshots/certificates.jpg)

---

## Related repos

| Repo | What's inside |
|---|---|
| [Kaggle-Dataset](https://github.com/muqadasejaz/Kaggle-Dataset) | All 26 datasets, one folder each, with CSV files |
| [Kaggle-Notebooks](https://github.com/muqadasejaz/Kaggle-Notebooks) | All 51 notebooks with outputs, sorted by topic |

---

## Built with

- Plain HTML, CSS and JavaScript in a single `index.html`. No framework, no build step.
- Google Fonts: Instrument Serif, Manrope and JetBrains Mono
- Dark and light themes, responsive on desktop, tablet and mobile

## Project structure

```
.
├── index.html        # the whole page
├── muqadas.jpg       # profile photo
├── kaggle-rank.png   # Kaggle Dataset Rankings screenshot
├── certs/            # Kaggle certificate images
├── screenshots/      # images used in this README
└── README.md
```

## Run it locally

Open `index.html` in your browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Updating content

- **Top datasets and notebooks:** edit the `TOP_DS` and `TOP_NB` lists near the bottom of `index.html`.
- **All dataset and notebook details** live in the `DATA` object in the same script.
- **Profile, achievements and certificates** are written directly in the HTML.

## Deploy on Vercel

1. Go to [vercel.com/new](https://vercel.com/new) and sign in with GitHub.
2. Import this repo, `kaggle-portfolio`.
3. Leave **Framework Preset** as **Other** and every other setting empty, then click **Deploy**.
4. Optional: in **Settings → Domains**, set a clean address such as `muqadas-kaggle.vercel.app`.

Every push to `main` redeploys the site automatically.

---

<div align="center">

If you find my datasets or notebooks useful, please star the repos.

© 2026 Muqadas Ejaz

</div>
