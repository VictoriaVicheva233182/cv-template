<h1 align="center">cv template</h1>

<p align="center">the CV template i use for tech jobs. one page, LaTeX, free.</p>

<p align="center">
  <a href="https://www.overleaf.com/docs?snip_uri=https%3A%2F%2Fraw.githubusercontent.com%2FVictoriaVicheva233182%2Fcv-template%2Fmain%2Fmain.tex"><img src="https://img.shields.io/badge/Open_in_Overleaf-A21517?style=for-the-badge&logo=overleaf&logoColor=FFFFFF" alt="Open in Overleaf" /></a>
</p>

<p align="center">
  <img src="preview.png" width="560" alt="Preview of the CV template" />
</p>

## option 1: fill it in yourself

1. Tap **Open in Overleaf** above and make a free account.
2. Replace all the placeholder text with your own info.
3. Click **Recompile**, then download the PDF.

## option 2: let claude write it for you

1. Copy the prompt below. The template is already inside it.
2. Paste it into Claude and swap the part under "My information" for your old CV or a few lines about you.
3. Claude gives you a zip file. In Overleaf, go to **New Project → Upload Project** and pick the zip.
4. Click **Recompile**, then download the PDF.

No zip? If Claude gives you the code instead, go to **New Project → Blank Project**, delete everything in main.tex, paste the code and click **Recompile**.

## the prompt

```text
Fill in my CV using the LaTeX template at the bottom of this message.

Rules:
1. Keep the template exactly as it is: same packages, commands, spacing and section order. Only replace the placeholder text.
2. Use only facts from my information below. Never invent jobs, dates, numbers, tools or results. If something important is missing, ask me before you write the CV.
3. Rename the "Your Specialty" section and the first skills row after my field.
4. In that section, start every bullet with a short bold claim, then prove it: what I did, the tools I used, and the result with a number where I have one.
5. Delete entries or sections I have nothing for. To add one, copy an existing block.
6. Aim for one page.
7. Write these characters with a backslash: \& \% \$ \# \_
8. When it's ready, give me a .zip file with main.tex inside that I can upload to Overleaf (New Project > Upload Project). If you can't create files, give me the full main.tex in one code block.

My information:
(paste your current CV, your LinkedIn, or a few lines about your jobs, projects, education, skills and languages)

The template:
% ==========================================================
%  CV TEMPLATE
%  1. Replace all the placeholder text with your own.
%  2. To add a job, project or skill row, copy one of the blocks
%     between the dashed lines. Delete what you don't need.
%  3. Write these characters with a backslash: \& \% \$ \# \_
%  4. Click Recompile, then download the PDF.
% ==========================================================

\documentclass[10pt, a4paper]{article}

\usepackage[
    ignoreheadfoot,
    top=1.8cm,
    bottom=1.8cm,
    left=1.8cm,
    right=1.8cm,
    footskip=1.0cm,
]{geometry}
\usepackage{titlesec}
\usepackage{tabularx}
\usepackage{array}
\usepackage[dvipsnames]{xcolor}
\definecolor{primaryColor}{RGB}{0, 0, 0}
\usepackage{enumitem}
\usepackage{amsmath}
\usepackage{etoolbox}
\usepackage[
    pdftitle={CV},
    pdfauthor={YOUR NAME},
    colorlinks=true,
    urlcolor=primaryColor
]{hyperref}
\usepackage[pscoord]{eso-pic}
\usepackage{calc}
\usepackage{bookmark}
\usepackage{lastpage}
\usepackage{changepage}
\usepackage{paracol}
\usepackage{ifthen}
\usepackage{needspace}
\usepackage{iftex}

\ifPDFTeX
    \input{glyphtounicode}
    \pdfgentounicode=1
    \usepackage[T1]{fontenc}
    \usepackage[utf8]{inputenc}
\fi

\usepackage{charter}

\raggedright
\AtBeginEnvironment{adjustwidth}{\partopsep0pt}
\pagestyle{empty}
\setcounter{secnumdepth}{0}
\setlength{\parindent}{0pt}
\setlength{\topskip}{0pt}
\setlength{\columnsep}{0.15cm}
\pagenumbering{gobble}

\titleformat{\section}{\needspace{4\baselineskip}\bfseries\large}{}{0pt}{}[\vspace{1pt}\titlerule]

\titlespacing{\section}{-1pt}{0.28cm}{0.18cm}

\renewcommand\labelitemi{$\vcenter{\hbox{\small$\bullet$}}$}

\newenvironment{highlights}{
    \begin{itemize}[topsep=0.08cm, parsep=0.08cm, partopsep=0pt, itemsep=0pt, leftmargin=0cm + 10pt]
}{
    \end{itemize}
}

\newenvironment{highlightsforbulletentries}{
    \begin{itemize}[topsep=0.08cm, parsep=0.08cm, partopsep=0pt, itemsep=0pt, leftmargin=10pt]
}{
    \end{itemize}
}

\newenvironment{onecolentry}{
    \begin{adjustwidth}{0cm + 0.00001cm}{0cm + 0.00001cm}
}{
    \end{adjustwidth}
}

\newenvironment{twocolentry}[2][]{
    \onecolentry
    \def\secondColumn{#2}
    \setcolumnwidth{\fill, 4.5cm}
    \begin{paracol}{2}
}{
    \switchcolumn \raggedleft \secondColumn
    \end{paracol}
    \endonecolentry
}

\newenvironment{header}{
    \setlength{\topsep}{0pt}\par\kern\topsep\centering\linespread{1.5}
}{
    \par\kern\topsep
}

\let\hrefWithoutArrow\href

\begin{document}
    \newcommand{\AND}{\unskip
        \cleaders\copy\ANDbox\hskip\wd\ANDbox
        \ignorespaces
    }
    \newsavebox\ANDbox
    \sbox\ANDbox{$|$}

    \begin{header}
        \fontsize{25pt}{25pt}\selectfont YOUR NAME

        \vspace{4pt}

        \normalsize
        \mbox{\hrefWithoutArrow{mailto:you@email.com}{you@email.com}}%
        \kern 5.0pt%
        \AND%
        \kern 5.0pt%
        \mbox{\hrefWithoutArrow{tel:+00000000000}{+00 000 000 000}}%
        \kern 5.0pt%
        \AND%
        \kern 5.0pt%
        \mbox{\hrefWithoutArrow{https://www.linkedin.com/in/your-name}{linkedin.com/in/your-name}}%
        \kern 5.0pt%
        \AND%
        \kern 5.0pt%
        \mbox{\hrefWithoutArrow{https://github.com/your-username}{github.com/your-username}}%
        \kern 5.0pt%
        \AND%
        \kern 5.0pt%
        \mbox{\hrefWithoutArrow{https://your-portfolio.com}{Portfolio}}

        \vspace{2pt}

        \small
        CITIZENSHIP OR WORK PERMIT \textbullet{} CITY, COUNTRY \textbullet{} AVAILABILITY (E.G. FULL-TIME FROM MONTH YEAR)
    \end{header}

    \vspace{4pt - 0.3cm}

    % ──────────────────────────────────────────
    \section{Professional Summary}

    \begin{onecolentry}
        \begin{highlightsforbulletentries}
        Who you are in a few words (e.g. Data Engineer). Your strongest proof first: what you built or owned, for whom, and the result with a number. Then a second proof from another job or project, with the tools you used. One sentence on the part of the work you care about most. Your degree, and what you are doing right now.
        \end{highlightsforbulletentries}
    \end{onecolentry}

    % ──────────────────────────────────────────
    % Rename this section after your field (e.g. Machine Learning & Data)
    \section{Your Specialty}

    \begin{onecolentry}
        \begin{highlights}
            \item \textbf{Start with a short bold claim of what you did.} Then prove it: the task, the tools you used and the result, with a number if you have one (e.g. accuracy from X\% to Y\%)
            \item \textbf{Show the hard part, not just the task.} One line on the real challenge (people who disagreed, messy data, a tight deadline) and how you handled it
            \item \textbf{Show that you shipped it.} How it went live: where it runs, who uses it, what it replaced
            \item \textbf{Show how you measured it.} The test, dataset or metric you used to prove it actually worked
        \end{highlights}
    \end{onecolentry}

    % ──────────────────────────────────────────
    \section{Work Experience}

    \begin{twocolentry}{MON YEAR -- MON YEAR}
        \textbf{JOB TITLE} -- COMPANY, CITY, COUNTRY
    \end{twocolentry}

    \vspace{0.04cm}
    \begin{onecolentry}
        \begin{highlights}
            \item What you owned or delivered, in one line
            \item A system, tool or analysis you built, and what it did
            \item Who you worked with or presented to (team, client, stakeholders)
        \end{highlights}
    \end{onecolentry}

    \vspace{0.18cm}

    \begin{twocolentry}{MON YEAR -- MON YEAR}
        \textbf{JOB TITLE} -- COMPANY, CITY, COUNTRY \textit{(internship)}
    \end{twocolentry}

    \vspace{0.04cm}
    \begin{onecolentry}
        \begin{highlights}
            \item Your role and what you were responsible for
            \item What you built and the main tools you used
            \item \textbf{A result worth putting in bold (e.g. a grade or a number)}
        \end{highlights}
    \end{onecolentry}

    % ──────────────────────────────────────────
    \section{Projects}

    \begin{onecolentry}
        \begin{highlights}
            \item \textbf{PROJECT NAME} \href{https://your-project-link.com}{[Link]} - What it is in one line, what you built, and where it is now (deployed, users, award)
            \item \textbf{PROJECT NAME} - The problem it solves, how you built it, and one result
        \end{highlights}
    \end{onecolentry}

    % ──────────────────────────────────────────
    \section{Technical Skills}

    \begin{onecolentry}
        \textbf{Your Specialty:} Skill, Skill, Skill, Skill, Skill
    \end{onecolentry}

    \vspace{0.08cm}

    \begin{onecolentry}
        \textbf{Engineering:} Skill, Skill, Skill, Skill, Skill
    \end{onecolentry}

    \vspace{0.08cm}

    \begin{onecolentry}
        \textbf{Data \& Tools:} Skill, Skill, Skill, Skill, Skill
    \end{onecolentry}

    % ──────────────────────────────────────────
    \section{Education}

    \vspace{0.18cm}

    \begin{twocolentry}{YEAR -- YEAR}
        \textbf{UNIVERSITY NAME}, DEGREE (E.G. B.Sc. Computer Science)
    \end{twocolentry}

    \vspace{0.08cm}
    \begin{onecolentry}
        \begin{highlights}
            \item \textbf{Honours or GPA}, plus an award or a project worth naming
        \end{highlights}
    \end{onecolentry}

    % ──────────────────────────────────────────
    \section{Languages}

    \begin{onecolentry}
        LANGUAGE (Native) \textbullet{} LANGUAGE (C1) \textbullet{} LANGUAGE (B1)
    \end{onecolentry}

\end{document}
```

<p align="center">made by <a href="https://www.instagram.com/vikszzzzzz">@vikszzzzzz</a></p>
