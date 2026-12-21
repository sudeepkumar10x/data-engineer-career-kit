# Section Playbook

Rules, limits and examples for each section.

**Every number in every example below is made up to show the shape of a good line. Never copy one into a person's profile, and never offer one as a starting guess they can agree to. Their numbers come from them.**

---

## Photo

A clear head-and-shoulders shot. The shoulders show, there is a little space above the head, and the head is not cut off at the top. A face filling the whole circle, or a head cropped at the top, is the most common fix and takes two minutes.

Use a plain or neutral background and a natural smile, so they look friendly and professional.

---

## Headline: 220 characters

Give **up to 4 options** and let them pick. Each must carry: the job title a recruiter searches for, 2-3 tools, and proof (an outcome, the current employer, or one certificate that matches the target role).

Lead with the title. LinkedIn search weighs the headline heavily, and the title is what a recruiter types. **Core keywords:** the job title first, then the key tools.

**Patterns**

- `Data Engineer | Snowflake, dbt, Airflow | Building pipelines that cut reporting lag from days to hours`
- `Analytics Engineer | Turning raw events into models analysts trust | dbt, BigQuery, SQL`
- Switching in: `Data Engineer | [n] years of SQL reporting in [industry] | Python, Airflow, dbt | Open to DE roles` (only if their employer may see it; for a quiet search, drop "Open to DE roles")

**Cut these**: "aspiring", "passionate", "seeking opportunities", "hard-working", long chains of "Ex-", rows of emoji, anything that does not help a search.

**On "aspiring"**: it tells a recruiter "not hireable yet". If they have real projects, lead with "Data Engineer" and let the experience section tell the truth about years. If they have built nothing, lead with their current real title and show direction.

Claude counts the characters and shows what would be cut. Never ask someone to count.

---

## About: 2,600 characters total

Shape: **opening line, then the story, then proof, then the stack, then one call to action.**

- **Core keywords**: in the opening lines and again in the stack line.
- **Opening**: one line, a real result or a sharp statement. Never "I am a passionate data professional."
- **Story**: 3-5 short paragraphs, first person, short lines with blank lines between them. LinkedIn renders long blocks badly on a phone.
- **Proof**: the two or three numbers they are proudest of.
- **Stack**: one plain stack line, keyword-rich but readable. Take the keywords from the job posts they are aiming for, and use only the ones that are true.
- **What they want next**: one line naming the role they are aiming for. **Check first if they are employed.** Colleagues and their manager can read the profile, so a line like "Open to Data Architect roles" tells their employer they are looking. If the search is quiet, leave this line out, and put the aim in job-seeking preferences instead. Ask; never decide for them.
- **Call to action**: one. "DM me about DE roles" or an email address. Not three options.
- **One human line (optional)**: a short line on a hobby or how they spend free time, near the end, if they are comfortable. It makes the profile read like a person and gives an interviewer an easy opener.

**The visible window before "see more" varies by device**: roughly 200 characters on desktop and less on a phone, and LinkedIn does not publish the figure. So write the **first 200 characters to stand alone**, and tell them to check it on their phone. Claude shows where the likely cut falls.

**Good opening examples** (shape only, not their numbers):

- "I cut a nightly load from hours to minutes, and the finance team stopped starting their day with an apology."
- "Three years writing SQL for dashboards taught me what breaks upstream. Now I build the pipelines that stop it."

---

## Experience

One summary line per role, then 3-5 bullets. Each bullet is **action + tool + impact**: a number when they know one, otherwise the highest rung of the ladder below that they can back up.

**Core keywords:** in several bullets, wherever they are true. Never rename a job title to add one.

Start from their experience bank or resume, then expand. **Titles, companies and dates must match the resume exactly.** A recruiter who sees two versions stops trusting both.

| Before | After (example shape) |
|---|---|
| Created data pipelines in Airflow | Built 40+ Airflow DAGs moving 2TB daily from Oracle to Snowflake, cutting load time from 6 hours to 45 minutes |
| Worked on data quality | Added dbt tests across 120 models, dropping failed downstream reports from around 15 a week to under 2 |
| Supported reporting team | Rebuilt the sales mart used by 60+ analysts, replacing 9 spreadsheets with one modelled source |
| Did cloud migration | Migrated 300+ tables from on-prem SQL Server to BigQuery over 5 months with no reporting downtime |

**When the business number is not visible to them.** Most engineers never see the money their work saved. Work down this ladder and stop at the first rung they can honestly support:

1. Money saved or earned, if they know it or can ask a manager or the account team
2. Time saved: hours of manual work removed, runtime before and after, days to onboard before and after
3. Volume or reach: customers, sites, sources, tables or users it now covers
4. What the customer could do afterwards that they could not before
5. What it led to: "the base for the wider rollout to N more sites"
6. Scope in words, as a plain phrase in the copy, such as "across 40+ source tables". The tag `[no metric - scope: ...]` is only for notes in the context file, never in copy they paste.

A good question to ask them: "What could the customer or team do after your work that they could not do before?" The answer is often the impact line.

**Every bullet gets an impact.** Do not stop at what they built. For each bullet, add what changed for the customer or team because of it.

**For switchers**: name the transferable work rather than hiding the old role. SQL reporting, Excel automation, process ownership, stakeholder work: all of it counts and all of it is searchable. A support engineer who automated ticket reporting in SQL has more to show than a fresher with a tutorial project.

---

## Skills

Two different things, often confused:

- **Top skills**: choose **5**. They appear under the About section. Match them to the target role, and pin the core keywords here.
- **The Skills list**: up to 50. The first 3 show before "Show all", so order it deliberately.

**Link each skill to where it was used.** LinkedIn lets a skill be attached to an experience entry or a project. A skill shown against a real project reads as proof. A loose list reads as a claim.

**Name the cloud's own services.** If the target cloud is AWS, list Glue, Redshift, S3 and the rest they have used, not just "AWS". Same for GCP (BigQuery, Dataflow, Composer) and Azure (Data Factory, Synapse, Databricks).

**Endorsements**: once the skills are in place, ask a few colleagues to endorse the top ones. It is a lighter ask than a recommendation.

Order the list: core (SQL, Python) → warehouse (Snowflake, BigQuery, Redshift, Databricks) → orchestration and transform (Airflow, dbt, Dagster) → cloud (GCP, AWS, Azure) → processing and streaming (Spark, PySpark, Kafka) → practice (Data Modeling, ETL, CI/CD, Git) → soft skills last, they rank nothing.

---

## Featured

Proof before any offer. Put the core keywords in item titles where true. Four or five items:

1. A project with a working repository
2. A certificate or course completion
3. A talk, article or post that did well, such as their best-performing LinkedIn post
4. Contact or offer: last, not first

Check every link loads. A dead Featured link is worse than an empty section.

---

## Banner

1584 x 396 px, a 4:1 shape. Three parts: who they help, the outcome, the call to action.

**Keep the text in the centre band.** The profile photo covers the bottom-left on desktop, and both the left and right edges get trimmed on narrower screens and phones. The centre is the only part that reliably shows.

**It must say they work in data.** A stock image, a city skyline or a picture from an unrelated industry tells a recruiter nothing. In one look, the banner should show who they are, their main skills and why someone should hire them.

Hand over a written brief (text, layout, colours), not a finished image, unless they ask for the image. If they want to make it themselves, a free Canva LinkedIn banner template for data professionals is a quick start.

---

## Projects

Three or four only. Put the core keywords in project titles where true. Each one: what it does, their role, the stack, the scale, the outcome, and a link.

**Every project needs its own GitHub repo**, linked from the project entry, so a recruiter can see the code. Notebooks that live only in a workspace such as Databricks can be lost. Connect the workspace to GitHub and keep each project in a repo.

One end-to-end project beats five tutorial notebooks. End-to-end means a real source, ingestion, transformation, a warehouse, a schedule, and something a human can look at.

State the scale honestly. "Processes 50k rows nightly" is fine. "Big data" is not.

---

## Certificates and education

Keep what matches the target role. **Record the expiry date**: most certificates expire, often after two years, and exam versions get replaced. Flag anything lapsed and either renew it or drop it.

**Practice badges count.** Badges from SQL or coding practice sites belong in Licenses and certifications. Earning one is also an easy, honest LinkedIn post.

Drop unrelated certificates. A 2019 digital marketing certificate on a DE profile raises a question nobody wants asked.

For freshers, education goes above experience. For anyone with 2+ years, below.

---

## Recommendation requests

Draft 2-3 messages they can send today. For each, name:

- Who to ask: a manager, a senior who reviewed their code, an analyst who used their data
- Why that person: what they saw first-hand
- What to ask them to mention: one specific project and one number

To send a request: from the profile, use **Add profile section**, then **Recommendations**, then **Ask for a recommendation**. Pick the person and how they worked together. Menu names change now and then, so check what the screen shows.

"Great to work with" is worth nothing. "Rebuilt our sales mart and the numbers finally matched" is worth a lot. Ask for the second.

---

## Activity and keeping it current

A profile that stays quiet gets seen less.

- Join a few data engineering groups and follow people whose work they respect.
- Comment on posts and share their own learning often: a project, a badge, a lesson.
- Update the profile the day a project ships or a certificate lands, not months later.

---

## What the profile shares with the resume

The profile and the resume copy the same facts from one experience bank: every role, project, tool and result, written once.

- Same titles, companies and dates in both.
- Keywords come from the job posts they are aiming for.
- The resume is tailored to one post and stays plain for ATS. The profile stays broad, first person, and built to be found.

For the resume itself, use the `de-resume-writer` skill in this plugin. It reads the same context file.

---

## Custom URL and settings

**Custom URL**: `linkedin.com/in/firstname-lastname`, or add the role if the name is taken. Avoid digits.

**Location: this must be true.** Set it to the metro they actually live in or can genuinely relocate to. Putting a city they do not live in is a false statement on a profile recruiters screen against, and it falls apart at the relocation or right-to-work stage, wasting an interview loop and contradicting their own resume. If they want roles elsewhere, do it the honest way:
- Add the target cities to LinkedIn's job-seeking preferences, which is built for exactly this
- Add one line to About: "Open to relocating to Bangalore or Hyderabad"

**Open to work**: lay out both options and let them choose.
- Recruiter-only is less visible, but **LinkedIn does not guarantee that recruiters at their own employer will not see it**. Someone on a notice period, or on a services-company bench, can lose standing internally.
- The green photo ring reaches everyone, including their employer and their whole network.

Never choose this one for them.

**Verification**: if LinkedIn offers them identity or workplace verification, complete it. The badge shows next to their name.

**Job-seeking preferences**: fill in the roles, locations and start date. This is where the aspiration belongs.

**Note**: LinkedIn removed the Creator mode toggle in early 2024. Creation tools and the Follow button are available to everyone now, so there is nothing to switch on. Do not send anyone looking for it.
