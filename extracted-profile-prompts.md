# Извлечённые промпты для сбора информации о кандидате

Этот документ собирает **все промпты и вопросы**, которые фреймворк использует, чтобы узнать всё о человеке (кандидате). Источники — команды в `.claude/commands/`. Текст промптов приведён в оригинале (английский), как в коде.

Карта источников:

| Команда | Роль в сборе профиля |
|---|---|
| `/setup` (`setup.md`) | Основной онбординг — прямые вопросы человеку (Path C), извлечение из документов (Path A/B), добор пробелов |
| `/expand` (`expand.md`) | Обогащение профиля из документов и онлайн-присутствия (GitHub, портфолио) |
| `/reset` (`reset.md`) | Очистка профиля (вопросы про объём сброса и подтверждение) |

---

## 1. `/setup` — Онбординг профиля

### 1.1. Шаг 0 — Приветствие и выбор пути

**Вариант, если в `documents/` есть файлы (ведёт с Path A):**

> **Welcome to the AI Job Search setup!**
>
> I'll help you build your professional profile so Claude can evaluate job postings, tailor CVs, write cover letters, and prepare you for interviews.
>
> I see files in your `documents/` folder: [list per subfolder, e.g. "2 in cv/, 1 in linkedin/, 3 in references/"]. Three ways to start:
>
> **Path A: Read my documents folder** (recommended for what you have) - I'll read everything in `documents/`, cross-reference for consistency, and build your profile from real source materials. Idempotent and safe to re-run as you add more documents.
>
> **Path B: Single CV import** - Paste or @-mention a single CV/resume here. I'll extract it and ask follow-up questions for what's missing.
>
> **Path C: Interview mode** - I'll walk you through structured questions section by section.
>
> Which would you like?

**Вариант, если `documents/` пуст или отсутствует:**

> **Welcome to the AI Job Search setup!**
>
> I'll help you build your professional profile so Claude can evaluate job postings, tailor CVs, write cover letters, and prepare you for interviews.
>
> Three ways to start:
>
> **Path A: Documents folder** (best signal if you have several materials) - Drop your CV / LinkedIn export / diplomas / reference letters in the `documents/` folder, then say "go". I'll read everything and build your profile from it. See `documents/README.md` for the folder layout.
>
> **Path B: Single CV import** - Paste or @-mention a single CV/resume here. I'll extract it and ask follow-up questions for what's missing.
>
> **Path C: Interview mode** - I'll walk you through structured questions section by section. Good if you're starting from scratch.
>
> Which would you like?

---

### 1.2. Path A — Папка с документами (извлечение + добор пробелов)

Path A читает документы, а не задаёт вопросы напрямую. Но у него есть промпты кросс-проверки, подтверждения и добора пробелов.

**Кросс-проверка несоответствий (Step A4):**

> ## Cross-Reference Issues Found
>
> These need to be resolved before I continue. For each one, tell me which version is correct.
>
> 1. **Role title mismatch - [COMPANY]:**
>    CV says: "[TITLE_A]"
>    LinkedIn says: "[TITLE_B]"
>    Which is correct?
>
> 2. ...

**Подтверждение аддитивных изменений (Step A6):**

> **Apply all additive changes?** These add new content without touching anything already in the files.
> Reply **yes** to apply all, or list the numbers you want to skip.

**Разрешение конфликтов — по одному (Step A6):**

> ## Conflict 1 of [N]: Job title - [COMPANY]
>
> **Current in 01-candidate-profile.md:**
> [TITLE_A] - [COMPANY] ([START]-[END])
>
> **Proposed (from LinkedIn export):**
> [TITLE_B] - [COMPANY] ([START]-[END])
>
> Options:
>   [keep] Keep the existing text
>   [replace] Replace with the version from the document
>   [manual] I'll edit this myself - skip for now

**Добор пробелов после записи (Step A7)** — вопросы к человеку о том, чего нет в документах:

- Career goals and target role types
- What excites the user in their next role
- Deal-breakers and must-haves
- Salary expectations / baseline (optional)
- Commute or location constraints (if not visible from CV)
- Job search configuration (использует вопросы из Path C, Section 9 — см. ниже)

---

### 1.3. Path B — Импорт одного CV

Промпты Path B:

1. Read the document thoroughly.
2. Extract all structured information: name, contact, education, experience, skills, publications, awards.
3. Present a summary of what was extracted.
4. **Ask follow-up questions for gaps** (behavioral profile, career goals, deal-breakers, salary expectations, references).

---

### 1.4. Path C — Интервью (основные прямые вопросы человеку)

Это ядро сбора информации — структурированные вопросы по секциям.

**Section 1: Identity & Contact**
- Full name
- Location (city, country)
- Phone, email, LinkedIn, GitHub
- Languages spoken (with proficiency levels)
- Current employment status
- Family/commute constraints (if any)

**Section 2: Education** (для каждой степени)
- Level (PhD, MSc, BSc, etc.), field, institution, years
- Thesis topic (if applicable)
- Key coursework or topics
- Also ask about certifications (online courses, professional certs).

**Section 3: Professional Experience** (для каждой роли, от свежих к старым)
- Job title, company, dates, location
- Key responsibilities (3-5 bullets)
- Key achievements or projects
- Technologies/tools used
- Also ask about independent projects, freelance work, or side projects.

**Section 4: Technical Skills**
- Programming languages + proficiency level
- ML/AI frameworks and tools
- Domain expertise
- Software tools and platforms
- Any other technical skills

**Section 5: Publications & Awards (optional)**
- Peer-reviewed papers, conference presentations
- Hackathons, competitions, awards
- Skip if not applicable

**Section 6: Behavioral Profile (optional)**

Если есть формальная оценка (PI, DISC, Myers-Briggs, StrengthsFinder):
- Ask them to describe or share the results

Если нет — поведенческие вопросы:
- "What work environments do you thrive in?"
- "What drains your energy at work?"
- "How do you prefer to work in teams?"
- "How do you make decisions, quickly or deliberately?"
- "What's your communication style?"

**Section 7: Career Goals & Preferences**
- Target roles and industries
- What excites you in work
- Deal-breakers and must-haves
- Salary expectations/baseline (optional)
- What environments to avoid
- Commute/location constraints

**Section 8: References (optional)** (для каждой рекомендации)
- Name, title, company, email, phone
- Relationship to the user

**Section 9: Job Search Configuration**
- **Role titles to search for:** "What job titles should I search for? For example: Data Scientist, ML Engineer, Geophysicist." Collect 3-8 specific titles.
- **Key skills as search terms:** "Which of your skills are most likely to appear in job postings?" Pick 3-5 that are distinctive and searchable.
- **Target companies (optional):** "Are there specific companies you'd like to monitor for openings?"
- **Geographic scope:** "Which cities or regions should I search in? How far are you willing to commute?"
- **Job portals:** "The framework ships country-agnostic search CLIs (`linkedin-search`, `freehire-search`) plus Danish portal demos (Jobindex, Jobbank, Jobdanmark, Jobnet). `/scrape` auto-discovers whatever portal skills are installed under `.agents/skills/`. Which of these fit your market, and do you use other job boards?"
- **CV language:** "Should your CVs be written in English (the default, accepted in most markets), or in your market's language?"

**Проактивные подсказки ролей (в конце Section 9):**
- If they have strong Python + domain expertise: "Have you considered roles like 'Technical Consultant' or 'Solutions Engineer' in your domain?"
- If they have ML + a specific industry: "Companies in adjacent industries also hire for these skills. Should I include searches for [adjacent sector]?"
- If they have project management experience alongside technical skills: "Would you also want to search for 'Technical Project Manager' or 'Team Lead' roles?"

---

### 1.5. Step 4 — Подтверждение завершения

> **Setup complete!** Here's what was generated:
> - `CLAUDE.md` - Your full candidate profile
> - `.claude/skills/job-application-assistant/01-candidate-profile.md` - Structured profile
> - `.claude/skills/job-application-assistant/02-behavioral-profile.md` - Behavioral assessment
> - `.claude/skills/job-application-assistant/04-job-evaluation.md` - Personalized evaluation framework
> - `.claude/skills/job-application-assistant/05-cv-templates.md` - CV templates with your profile statements
> - `.claude/skills/job-application-assistant/07-interview-prep.md` - STAR examples from your experience
> - `cv/main_example.tex` - Your LaTeX CV template
> - `.claude/skills/job-scraper/search-queries.md` - Job search queries for `/scrape`
>
> **Try it out:**
> - Run `/scrape` to search for matching jobs right now
> - Run `/apply` with a job posting URL to see the full application workflow
> - Run `/setup --section search` later to update your search queries as your priorities evolve

---

## 2. `/expand` — Обогащение профиля из документов и онлайн-присутствия

`/expand` в основном **извлекает** компетенции из источников (не задаёт человеку прямых вопросов), но имеет ключевой промпт выбора действия.

**Источники сканирования (Step 1):**
- `documents/cv/` — курсы/модули, сертификаты, буллеты обязанностей, проекты, волонтёрство
- `documents/linkedin/` — Licenses & Certifications, Skills & endorsements, Volunteer, Projects
- `documents/diplomas/` — курсы из транскриптов, тема диплома, специализация
- `documents/references/` — язык компетенций рекомендателя, названные проекты/инструменты
- **GitHub Profile** — публичный профиль, pinned + все репозитории, README, языки, топики
- **Other URLs in Profile** — портфолио, персональный сайт, Kaggle, Google Scholar, ResearchGate

**Промпт выбора действия (Step 4):**

> ## /expand found [N] new competency signals across [M] sources
> [сгруппированный список найденных компетенций по источникам]
>
> **How would you like to proceed?**
>
> - **`all`** — Add everything above to your profile
> - **`review`** — I'll walk you through each source group one at a time
> - **`skip`** — Cancel without writing anything
>
> Or list specific groups to skip (e.g. "skip GitHub, add everything else").

---

## 3. `/reset` — Сброс данных профиля

`/reset` не собирает информацию, но управляет данными профиля через вопросы.

**Выбор объёма сброса (Step 0):**

> **What would you like to reset?**
>
> - **`profile`** — Clears candidate data from the skill files (profile, behavioral, STAR examples, profile statements). The framework structure and writing rules are preserved. Use this to re-run `/setup` from scratch.
> - **`documents`** — Deletes all files you've placed in the `documents/` folder (CV PDFs, LinkedIn export, diplomas, references, past applications). The folder structure and `README.md` are preserved.
> - **`all`** — Both of the above.
>
> Reply with `profile`, `documents`, or `all`.

**Подтверждение (Step 2):**

> **This cannot be undone.**
>
> Type **`RESET`** (all caps) to confirm, or anything else to cancel.

---

## 4. Итог: что именно узнаётся о человеке

Сводка всех категорий данных, которые собираются о кандидате:

- **Идентичность и контакты:** имя, город/страна, телефон, email, LinkedIn, GitHub, языки (с уровнем), статус занятости, ограничения по коммьюту/семье
- **Образование:** степени (уровень, направление, вуз, годы), тема диплома, ключевые курсы, сертификаты
- **Опыт работы:** должность, компания, даты, локация, обязанности, достижения, использованные технологии; независимые/фриланс-проекты
- **Технические навыки:** языки программирования (с уровнем), ML/AI фреймворки, доменная экспертиза, ПО и платформы
- **Публикации и награды:** статьи, доклады, хакатоны, конкурсы, награды
- **Поведенческий профиль:** формальные ассессменты (PI/DISC/MBTI/StrengthsFinder) или синтез из вопросов о среде, энергии, работе в команде, стиле решений и коммуникации
- **Карьерные цели и предпочтения:** целевые роли/индустрии, что мотивирует, дил-брейкеры, зарплатные ожидания, чего избегать
- **Рекомендации:** имя, должность, компания, контакты, отношение к кандидату
- **Конфигурация поиска работы:** названия ролей, ключевые навыки-запросы, целевые компании, гео-охват, порталы, язык CV
