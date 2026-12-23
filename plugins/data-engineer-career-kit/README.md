# Data Engineer Career Kit

Two tools in one plugin, built for data engineers, analytics engineers, and anyone moving into data from another field:

- **LinkedIn profile optimizer**: your profile gets scored, then rewritten section by section, with your approval at every step.
- **Resume writer**: an ATS-friendly resume tailored to one job post, built only from your real experience.

Both read the same context file, so your resume and your profile never disagree.

Most profile advice stops at "add more keywords". This asks you the right questions first, pulls the real numbers out of your work, learns how you write so the result does not sound like a robot, and refuses to make up a single number you cannot back up in an interview.

## Install

In Claude Code:

```
/plugin install data-engineer-career-kit --marketplace sudeepkumar10x/data-engineer-career-kit
```

In Claude chat or Cowork, open **Customize > Plugins > Add > Add marketplace**, enter `sudeepkumar10x/data-engineer-career-kit`, then add **data-engineer-career-kit**.

## Start here

Paste this into Claude, with your profile text after it:

> Fix my LinkedIn. Here is my profile:

Or attach the PDF: on a desktop browser open your own profile, click **More** (or the three-dot menu under your photo), then **Save to PDF**. That option is not in the mobile app.

The PDF leaves out Featured, Projects, Recommendations and most of your Skills, so paste those too, or send screenshots. Have 2 or 3 job posts you would apply to ready as well: your keywords come from them.

You get a score and the three highest-value fixes straight away, no form to fill in first.

## What you can ask for

- "fix my LinkedIn": the whole thing
- "review my profile": score only, no rewriting
- "quick profile review": a top-to-bottom walkthrough with your next 5 fixes
- "which keywords should I use for AWS data engineer": 2 to 3 core keywords for your target role, placed everywhere
- "rewrite my headline": one section
- "build my linkedin context": the interview that makes everything after it better
- "write my resume" or "tailor my resume to this job": paste the job post, get a resume built for it
- "make my resume ATS friendly": 2 to 3 core keywords from the job post, placed where they count
- "I am a fresher, how do I fix my LinkedIn": scored fairly for someone with no job yet

## How it works

**1. Score out of 100.** Every section checked against a clear test. If a section is missing from what you shared, the kit asks for it before scoring, instead of guessing. If you have no job yet, the kit tells you which low scores are expected at your stage and the one fix that unlocks them.

**2. Interview, 15 minutes.** Your target role, two real numbers from your work, one thing you have written, one link. Saved as a file you keep.

**3. Rewrite.** Headline (a few options to choose from), About, experience, skills, Featured, banner brief, projects, certificates, recommendation requests, URL and settings. One at a time, and it checks in with you after every third one, so you can stop after the three that matter most and still have something finished.

**4. Measure.** Your LinkedIn numbers recorded today, ready to compare in 30 days.

## Five rules it will not break

1. One clear niche
2. Proof up front
3. One call to action everywhere
4. Your voice, not AI's
5. **Never invent a number, and never overstate anything, including where you live**

Rule 5 matters most. You will be pushed hard for real numbers, and a gap gets left blank with a note on where to find the number, rather than filled in with something that sounds good. An invented metric is the fastest way to lose an interview.

## Your context file

The interview produces one file: **`my-linkedin-context.md`**: your voice, your career stories, your target roles, your proof links. Two more sections get added as you work: your profile as it reads today, and your tracked numbers.

**Keep that file.** Download it, and attach it at the start of your next LinkedIn or resume chat. Otherwise the interview starts over every time.

If you use Projects, you can add it to a Project's knowledge instead and every chat there reads it automatically. Use a **private** Project. Anyone who can open a shared or team Project can read your career stories.

Bring a new project back later and it gets added to the file, not written over.

## Before you start

**Keep client names, confidential incident details and anything under NDA out of it.** This file feeds a public profile. Describe the client as "a retail client", round the volumes, and never record salary.

## What you need

Nothing to connect, and no paid plan. Pasting your profile text is enough.

Works better if:
- **Your Claude can show clickable questions**: the interview is faster. Without it, the same questions come as plain text with lettered options.
- **Projects are available**: the best place to keep your context file.
- **Browser tools are available**: your profile can be read from its URL instead of pasted. Note that LinkedIn's terms restrict automated access, so this is your call, and pasting gives the same result.

Claude never edits your LinkedIn, saves a change or posts anything. You paste the copy in yourself.

Privacy: the kit has no server and sends your data nowhere. See [PRIVACY.md](PRIVACY.md).

## Your resume

Say "write my resume" and paste the job post. The resume writer picks 2 to 3 core keywords from the post, takes only the parts of your experience that match it, and writes a plain one-column resume an ATS can read: summary, skills, experience, projects, certifications. It tells you which skills the post asks for that you do not have, and never adds them for you.

## About the creator

Built by **Sudeep Kumar**, Data Engineering Career Mentor and founder of DataSkillsUp.ai.

- LinkedIn: https://www.linkedin.com/in/sudeepkumar10x/
- YouTube: https://youtube.com/@sudeepkumar10x
- Website: https://dataskillsup.ai/

Moving into data engineering, or want a mentor to review your profile or resume? Book a discovery call: https://topmate.io/sudeepkumar10x/new/dnbpZv8kDE

## Source of truth

This plugin follows Sudeep Kumar's LinkedIn profile optimization playbook and resume writing playbook. When a playbook changes, the plugin is updated to match.

---

Built by Sudeep Kumar · [DataSkillsUp.ai](https://dataskillsup.ai)
