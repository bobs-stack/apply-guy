# Apply Guy

**Drop in a job link. Get back a tailored resume and a filled-in application, ready for you to review and submit.**

Apply Guy is a skill for [Claude](https://claude.ai). It reads the posting, tells you honestly whether you fit, tailors your resume using only things you have really done, and fills in the application in your own Chrome browser. Then it stops. You always click Submit.

## Why I made this

Applying for jobs online takes forever. You upload your resume, and then Workday makes you type the whole thing in again, one job and one date at a time. Greenhouse wants it a different way. The next site wants something else. By the time you finish one application, your night is gone.

There are autofill tools out there, but I didn't want to pay for another subscription. I already pay for Claude, and for me it works better than any of them. It reads the posting, tailors my resume, fills in every box, and answers the same questions I've answered a hundred times.

So I built Apply Guy for my own job search, then took out my personal details so you can add yours. It's free. If you already pay for Claude, you have what you need to run it.

## What it does

- Grades each job **Strong, Stretch, or Skip** before you spend time on it
- Tailors your resume to the posting without inventing anything
- Fills in every job, degree, and screening question, including on long Workday forms
- Uses your saved answers, so you stop typing the same things over and over
- Handles race, gender, disability, and veteran questions exactly how you choose: answer, decline, or ask every time
- Keeps a log of where you applied and what came back

## What you need

- A paid Claude plan (Claude in Chrome requires one)
- Google Chrome on a computer, with the [Claude in Chrome](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome) extension
- Your resume (a rough one is fine, but Apply Guy won't write one from scratch)

## Set it up

**1. Add the skill.** Download [`apply-guy.zip`](apply-guy.zip) (open it, then click the download button). Do not unzip it. Upload it to Claude by following [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

**2. Create a private Project.** In Claude, make a new Project and call it something like "Job Search." This is where your information lives.

**3. Add your documents.** Put your current resume in the Project, plus any older versions and cover letters. Old versions help, because they often hold good achievements you cut.

**4. Start a chat in that Project and paste this:**

```
Set up Apply Guy. Read the resumes and cover letters in this project, then interview me a few questions at a time to build my profile. Show me anything that conflicts between versions.
```

Claude asks about your contact info, target roles, salary floor, work authorization, travel, resume preferences, and how to handle the voluntary demographic questions. You can skip anything. It then writes your profile files for you.

## Use it

Start a new chat in your Project and paste:

```
Use Apply Guy on this job: [paste link]
```

Claude reports the fit, builds the resume, fills in the form, and gives you a short report. Check it over, then submit it yourself.

### Other things to say

| Say this | To do this |
|---|---|
| `Just grade the fit on this job: [link]` | Decide whether it is worth applying |
| `Tailor my resume to this job, but don't fill in the form: [link]` | Get only the resume |
| `Update my Apply Guy profile. My salary floor is now...` | Change a saved answer |
| `I submitted it` | Add it to your log |
| `I heard back from [company]...` | Update the outcome |

## Prefer to fill in your own profile?

Copy the templates from [`apply-guy/assets`](apply-guy/assets), replace every `[FILL IN]`, and add them to your Project along with a text copy of your resume named `base_resume.md`.

## Your privacy

- Your information goes in **your** Claude Project. It does not belong in this repository.
- If you fork this repo, do not commit your filled-in profile, answers, or resume.
- Do not store Social Security numbers, ID numbers, passwords, or bank details. The skill is told to refuse them.
- You create accounts, enter passwords, and complete human checks yourself.

## Good to know

- **Check everything.** Claude makes mistakes, and you are the one certifying that the application is true.
- **Some sites do not allow automated tools.** Read the terms of the sites you use and decide for yourself.
- It works best on a company's own careers page.
- Application sites change often, so some steps may need a hand from you.
- It will not guarantee interviews. It is meant to save time and keep your applications accurate.

## Make it better

Found a quirk on an application site? Open an issue or a pull request for [`browser-notes.md`](apply-guy/references/browser-notes.md). Please leave out personal information.

This is an independent project and is not affiliated with or endorsed by Anthropic.

## License

[MIT](LICENSE)
