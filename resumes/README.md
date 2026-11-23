# Application resumes

Two independently written profiles, each in English and Chinese. These are not
print styles or shortened exports of the web CV.

| Profile | Source | Download |
| --- | --- | --- |
| Research, English | `research-en.tex` | `pdf/Zhexiang_Li_Research_Resume.pdf` |
| Research, 中文 | `research-zh.tex` | `pdf/李哲骧_研究岗位简历.pdf` |
| AI Engineer, English | `ai-engineer-en.tex` | `pdf/Zhexiang_Li_AI_Engineer_Resume.pdf` |
| AI Engineer, 中文 | `ai-engineer-zh.tex` | `pdf/李哲骧_AI工程师简历.pdf` |

The web CV lives in `../cv.html` and `../cv_zh.html`, with its own `../cv.css`.
It retains the broader professional record and puts technical skills last.
Resume downloads appear in the experience archive, not the homepage header.
Public PDF filenames include the applicant's name and target role and are ready
for submission. Keep these names stable when rebuilding; short language/profile
identifiers are only used for source and intermediate files.

## Editorial rules

- Research: emphasize research questions, methods, evaluation, papers, and teaching.
- AI Engineer: emphasize what was built and the technical contribution.
  Test/check/file counts do not substitute for accomplishments and should stay
  out of the application resumes.
- Lead with what is being done and what was done, not with results. Describe
  unfinished work, such as the HAIL project, as ongoing. Leave out outcome
  metrics (accuracy, AUROC, perplexity) and volume counts (endpoints, tables,
  checks, yields, datasets, records); keep only numbers that state the task,
  such as 5,000+ documents or 11 languages. Say what a system does, for whom,
  and which key design choice it makes.
- Keep skills near the top of both resumes, ordered for the intended role.
- Write English and Chinese separately. Keep dates, affiliations, links, publication
  status, and factual claims aligned; sentence structure need not match.
- Keep CrAIg Capital and Game Theory in the full CV, not these one-page resumes.
- Preserve the USC-only bachelor's education entry; UCSC may appear in teaching.
- Do not invent impact numbers or imply that submitted papers are accepted.
- AI Doctor has no public link. Fridge Manager links to https://howtoeat.food;
  its video-to-recipe pipeline appears only inside that entry, never on its own.
- Retain the internship window until the owner changes it.
- When space is short, keep real roles before personal projects, and cut the
  project whose signal another entry already carries.

## Layout and writing references

The current revision follows the useful conventions in
[MIT's resume checklist](https://capd.mit.edu/resources/resume-checklist/),
[MIT's accomplishment-statement guide](https://capd.mit.edu/resources/resumes-writing-about-your-skills/),
and its [CS master's samples](https://capd.mit.edu/resources/sample-resumes/).
[Stanford's resume handout](https://careered.stanford.edu/sites/g/files/sbiybj22801/files/media/file/developing_your_resume_handout.pdf)
also informs the typography and emphasis.

- Use a single text column, 11 pt body text, 0.6 inch side margins, and
  0.55 inch top/bottom margins. Keep contact details on one line, with the
  website, GitHub, and LinkedIn as clickable labels; the PDFs are read on screen.
- Set section headings in small capitals over a hairline rule (they extract as
  uppercase text). Write `\role{Organization}{Role}{Location}{Dates}` for
  positions and projects, use en dashes in date ranges, and tie `±` values to
  their numbers. Chinese resumes use FandolSong for text and FandolHei for
  headings and bold, with upright roles and a full-width separator.
- Keep most bullets within one or two lines: contribution, method, then
  outcome or scope. Use only numbers already supported by the owner’s record.
- Give more space to relevant research/engineering evidence; do not add
  unrelated entries merely to fill the page.
- Align dates, use reverse chronology within experience sections, and
  reserve bold emphasis for headings and paper names.
- Verify selectable text and reading order in the exported PDFs; this is not
  a guarantee of compatibility with every applicant tracking system.

## Build

Install Python 3.10+, TeX Live / MacTeX (XeLaTeX, latexmk, fontspec, xeCJK,
enumitem, titlesec, needspace, hyperref, TeX Gyre and Fandol fonts) and Poppler.
The template uses TeX-distributed fonts rather than machine-specific fonts.

From the repository root:

```sh
python -m pip install -r resumes/requirements.txt
python resumes/build.py
```

The shell wrapper `bash resumes/build.sh` is also available; set `PYTHON` to
select a Python interpreter if needed. The build checks one-page Letter PDFs,
missing glyphs, overfull boxes, paper links, and meaningful text extraction with
both pypdf and Poppler before replacing any public PDFs. It embeds missing
Fandol ToUnicode maps from the installed source fonts, so Chinese text does not
depend on a reader's external Adobe character maps. It validates the Chinese
phrases in each source, not merely whether the extracted text is nonempty.
Temporary output stays in the ignored `build/` directory. Visually inspect all
four PDFs after changing content or typography, and commit regenerated PDFs
with their sources.

## Evidence and scope

- Pre-Scoring: [arXiv v4](https://arxiv.org/abs/2505.11040v4): integrated with
  HyperAttention and evaluated on ChatGLM at 131k-token contexts under a fixed
  interaction budget. Describe the evaluation, not a speedup.
- MedTokenBudget: under review; link no arXiv version from the site or the
  resumes (`build.py` allows only the Pre-Scoring arXiv link). Evaluated on
  ISIC 2019; the router is post-backbone and the frozen backbone is unchanged.
  Do not equate token reduction with end-to-end compute savings.
- Mass-Conservation: under review at AAAI 2027, as the owner reports; author
  order and numerical results have not been supplied. Do not infer either.
- PMAOS delivery/deployment status, business impact, and additional clinical
  workflow outcomes must not be inferred from code or test counts.
- Magna Cum Laude and GPA 3.76: USC transcript, "USC Degrees Awarded".
- HAIL: ongoing. CGM data from many public and clinical sources has been
  merged into one release and screened for recordings duplicated across
  sources; benchmarks are being built and no model has results yet. Write it
  as work in progress, without dataset, record, or check counts.
- Drug discovery: a collaboration with a Ph.D. student; describe the
  benchmarking and SHAP analysis. The poster holds the model comparison.
- AI Doctor: a FastAPI backend on WeChat Cloud Hosting, five-role access with
  doctor confirmation, RAG with BGE embeddings, ChromaDB, and keyword fallback,
  an asyncio queue with global, per-user, and per-API limits, a web-search tool
  that returns cited sources, a model registry (DeepSeek, reasoning, GLM
  vision), and a staff triage queue for patient intakes. Write
  "implemented RAG" and "deployed backend"; the cloud image skips the vector
  dependencies, so do not claim vector RAG in production.
- Fridge Manager is the live howtoeat.food app, built solo; inventory
  recognition and recipe import run as background jobs, and its offline
  pipeline turns cooking videos into structured recipes. The investment-analysis agent skill
  drafts evidence-backed reports and checks each section with a Python QA harness.
- CrAIg Capital: Aug 2025 – May 2026 (candidate profile); a three-person team
  in which the owner led technology; piloted during undergrad, not continued.
- Selection (late November 2026, following the application workspace's AI-role
  resumes): the AI Engineer resume keeps HAIL, PMAOS, and Piezolab, then AI
  Doctor, Fridge Manager, and the agent skill, with Pre-Scoring as its only
  paper. Terlingua, Synaptics, and the business-card app stay in the full
  CV/archive.
- The two solo papers (MedTokenBudget, Mass-Conservation) carry little weight,
  in the owner's view: list them after Pre-Scoring on the research resume, keep
  them in the CV and archive, and leave them off the homepage and AI resume.
- The research resume prioritizes papers and research experience; its
  Additional Experience keeps Piezolab, the medical-domain LLM work, and UCSC
  teaching. PMAOS and the broader industry record stay in the full CV.

Further writing references: [CMU's 2026 graduate guide](https://www.cmu.edu/career/documents/sample-resumes-cover-letters/graduate_student_resume_guide_2026.pdf)
and [DeepMind's role descriptions](https://deepmind.google/careers/).

Shared typography and contact information: `resume.sty`. Role descriptions and
education are maintained independently in each `.tex` file. When facts change,
update the two CVs, relevant archive entries, and all applicable resume variants.
