# 🚀 Data Engineer Career Kit

A free Claude plugin for data engineers, analytics engineers and anyone moving into data. It has two skills:

- 💼 **LinkedIn profile optimizer**: scores your profile, then rewrites it section by section with your approval.
- 📄 **Resume writer**: builds an ATS-friendly resume tailored to one job post, using only your real experience.

🎯 Both pick 2 to 3 core keywords for your target role, read one context file you keep, and never invent a number you cannot back up.

## 📦 Install it

### 🆓 Any Claude plan, Free included

1. In Claude, open **Settings > Capabilities** and turn on **Code execution and file creation**.
2. Download [`dist/data-engineer-career-kit-v0.4.3.zip`](dist/data-engineer-career-kit-v0.4.3.zip) from this repository.
3. Open **Customize > Plugins**, click **Add**, then **Upload plugin**, and pick the zip.

### 🔄 Get updates automatically

Open **Customize > Plugins > Add > Add marketplace** and enter:

```
sudeepkumar10x/data-engineer-career-kit
```

Then add **data-engineer-career-kit** from the list. Turn on **Sync automatically** to get new versions.

### 💻 Claude Code

```
/plugin marketplace add sudeepkumar10x/data-engineer-career-kit
/plugin install data-engineer-career-kit@sudeepkumar10x
```

## ✨ Use it

Start a chat and say one of these:

- 🔧 "Fix my LinkedIn" and paste your profile, or attach it as a PDF
- ⚡ "Quick profile review"
- ✍️ "Write my resume" and paste the job post you are applying to
- ✅ "Make my resume ATS friendly"
- 🧠 "Build my linkedin context": a short interview that makes everything better

Or type `/` to pick a skill from the menu.

🔒 Claude only writes the copy. You paste it into LinkedIn and send your resume yourself.

## 🗂️ What's inside

```
plugins/data-engineer-career-kit/
  skills/li-profile-optimizer   LinkedIn audit and rewrite
  skills/de-resume-writer       ATS-friendly resume for one job post
  skills/li-profile-context     the interview that builds your context file
  skills/li-grill-me            asks questions before anything is written
```

More details are in the [plugin's own README](plugins/data-engineer-career-kit/README.md).

## 👋 About the creator

Hi, I'm **Sudeep Kumar**: Data Engineering Career Mentor, GCP Data Lead, and founder of [DataSkillsUp.ai](https://dataskillsup.ai/). I built this kit from the same playbooks I use with my mentees.

📞 **Moving into data engineering, or want a mentor to review your profile or resume?**
[Book a discovery call](https://topmate.io/sudeepkumar10x/new/dnbpZv8kDE)

🤝 **Follow and connect:**

- 💼 LinkedIn: [sudeepkumar10x](https://www.linkedin.com/in/sudeepkumar10x/)
- ▶️ YouTube: [@sudeepkumar10x](https://youtube.com/@sudeepkumar10x)
- 🐦 X (Twitter): [@SudeepKumar10x](https://twitter.com/SudeepKumar10x)
- 🐙 GitHub: [sudeepkumar10x](https://github.com/sudeepkumar10x)
- 🌐 Website: [dataskillsup.ai](https://dataskillsup.ai/)

⭐ If the kit helped you, star this repo and tag me on LinkedIn with your before and after.

---

Built by Sudeep Kumar · [DataSkillsUp.ai](https://dataskillsup.ai) · MIT License
