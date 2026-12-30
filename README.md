# CV Generator

ATS-friendly CV generator. Powered by LaTeX. Edit `data.tex`, get a PDF.

## 0. Preview

<img width="840" height="468" alt="image" title="Preview" src="https://github.com/user-attachments/assets/81323a68-2c61-4e30-938a-7d4c988ac5f4" />

## 1. Fork and clone

```bash
git clone https://github.com/<your-username>/cv-generator.git
cd cv-generator
```

## 2. Edit `data.tex`

Fill only the data. Layout stays in `cv.tex`.

```latex
\cvname{Jane Doe}
\cvlocation{Jakarta, Indonesia}
\cvemail{jane@example.com}
\cvlinkedin{jane-doe}
\cvgithub{janedoe}

\cvheadline{Software Engineer}
\cvkeywords{Software Engineer, TypeScript, Go}

\cvsummary{Backend engineer with 3 years of experience.}

\cvskill{Languages}{TypeScript, Go, SQL}
\cvskill{Infrastructure}{Docker, Kubernetes}

\begin{cvjob}{Acme Corp}{January 2024 to Present}{Software Engineer}{Jakarta, Indonesia}
  \item Built the billing service.
  \item Cut deploy time by 50\%.
\end{cvjob}

\begin{cvproject}{Open Source Tool}{2025}{Personal project}
  \item A CLI for scheduling jobs.
\end{cvproject}

\begin{cveducation}{Example University}{2018 to 2022}{Bachelor of Computer Science}{Depok, Indonesia}{3.50 / 4.00}
  \item \textbf{Thesis:} Something about systems.
\end{cveducation}

\cvorg{Student Union}{Staff}{2022 to 2023}

\cvlanguage{English}{Professional Working Proficiency}
```

All fields optional except `\cvname`. Empty sections are hidden.

| Command | Arguments |
| --- | --- |
| `\cvname` | name |
| `\cvlocation` | location |
| `\cvemail` | email |
| `\cvlinkedin` | LinkedIn username |
| `\cvgithub` | GitHub username |
| `\cvwebsite` | full URL |
| `\cvheadline` | PDF subject metadata |
| `\cvkeywords` | PDF keywords metadata |
| `\cvsummary` | paragraph |
| `\cvskill` | category, comma-separated items |
| `cvjob` env | company, period, role, location |
| `cvproject` env | name, period, subtitle |
| `cveducation` env | institution, period, degree, location, GPA |
| `\cvorg` | name, role, period |
| `\cvlanguage` | language, proficiency |

Use `\&`, `\%`, `\_`, `\#` for special characters. `\textbf{}` and `\href{url}{text}` work.

## 3. Push

```bash
git add data.tex
git commit -m "update cv"
git push
```

PDF appears under Actions → latest `release_cv` run → Artifacts.

## 4. Release (optional)

```bash
git tag v1
git push origin v1
```

PDF is attached to a GitHub Release.

## 5. Build locally (optional)

```bash
latexmk -pdf cv.tex
```

Output: `cv.pdf`.

## 6. S3 upload (optional)

Add these repo secrets under Settings → Secrets and variables → Actions:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION`
- `AWS_S3_BUCKET`
- `AWS_S3_ENDPOINT` (optional)

On tag push, PDF uploads to S3 as `cv_latest.pdf`. Missing secrets auto-skip the step.
