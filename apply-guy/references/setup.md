# Setup interview

Goal: turn the user's resumes and a short conversation into the files Apply Guy needs. Most people should finish in one sitting. Do the work for them. They should be answering questions, not filling out templates.

## How to run it

- Ask in small batches of three or four questions. Use tappable choices when you have a tool for them.
- Read their documents first and never ask for something a document already answers. Show what you found and ask them to correct it.
- Let them skip anything. Mark skipped items `[ASK ME]` so you ask when an application needs them.
- Save as you go, so a break does not lose work.
- When updating an existing profile, ask only about what is missing or changed.

## 1. Find a home for the files

Explain in one or two sentences that the files should live in a private Claude Project, so every new chat can use them.

- **Already in a Project:** continue.
- **Not in a Project:** ask them to create one (a name like "Job Search" works), start a chat inside it, and say "set up Apply Guy" again. If they would rather not, continue here and give them the finished files to keep.

Tell them to keep the Project private. It will hold their address, work history, and personal answers.

## 2. Collect documents

Ask them to add whatever they have:

- Their current resume (the only one really needed, and a rough one is fine)
- Older or alternate versions, since these often hold achievements that got cut
- Past cover letters, which show how they write
- Optional: performance reviews, a LinkedIn profile export, a master list of accomplishments

**If they have no resume:** Apply Guy needs a written work history to start from, but it does not have to be polished.

- **An old resume or a LinkedIn profile export:** accept it. For a LinkedIn export, format its content as the base resume, add nothing that is not in it, and have the user approve it before you tailor from it.
- **Nothing written:** stop setup here. Explain that Apply Guy tailors an existing resume and does not write one from scratch. Tell them to come back and say "set up Apply Guy" once they have one, even a rough draft. Do not collect the rest of the profile first.

Read all of them. Then:

1. Ask which resume is the default to tailor from.
2. Build a combined fact list of jobs, dates, numbers, tools, and degrees.
3. List every conflict between versions (different dates, titles, or numbers) and ask which is right. Do not pick one yourself.
4. Ask for the official job title at each employer, as HR would list it, if the resume title looks like a title plus a description.
5. Point out any break of three months or more between jobs and ask what to say if a form asks. Do not comment on it.
6. Point out gaps worth filling, such as strong bullets with no number. Ask about the best three to five only.

## 3. Contact and job limits

- Name as it should appear, email, phone, city and state
- Mailing address: street, city, state, and zip code. Always ask, because many forms require it. Offer three choices: save it, ask me each time, or leave it blank unless a form requires it.
- LinkedIn, portfolio, or website (record "none" if they have none)
- Target roles and industries
- Salary floor, and what to enter when a form wants one number
- Remote, hybrid, and on-site limits, including the longest commute
- Relocation and travel
- Earliest start date and any schedule limits

## 4. Standard screening questions

- Authorized to work in the country they are applying in?
- Need visa sponsorship now or later?
- Any non-compete or similar agreement?
- Current or former government employee? Relatives who are government officials?
- Active security clearance? If expired, the level and date.
- Professional licenses and certifications, with issuer and date or expiration
- Text message updates from employers: yes or no?
- Background check or drug screen consent: answer for them, or leave it each time?
- Languages and level

## 5. Self-identification questions

Many applications include voluntary questions about race, ethnicity, gender, disability, veteran status, and sometimes sexual orientation or gender identity. Say this before asking:

> These questions are usually voluntary, and most forms let you decline. For each one, you can give me an answer to use, tell me to always decline, or have me ask you every time. "Decline" is a fine answer for all of them.

Offer the quick option first: **decline all**, **ask me every time**, or **go through them one by one**. Then save exactly what they chose. Never suggest an answer, infer one, or comment on their choice.

Because these answers are sensitive, remind them that the file stays in their private Project and that they can pick "ask me every time" if they would rather not store them.

## 6. Resume rules

Offer sensible defaults and ask only what they want to change:

- Font size, margins, page limit, and layout they like
- Anything to always leave off
- Anything to always keep
- Words or phrases they dislike
- Skills that are working knowledge only, so you never oversell them
- Skills or tools never to claim
- Degree and title wording that must stay exact

## 7. Write the files

Fill in the templates in `assets/`:

- `candidate_profile.md`
- `saved_answers.md`
- `resume_rules.md`
- `application_log.md`

Also save a clean text copy of the default resume as `base_resume.md`. Save them all to the Project if you can. If not, give the user the files and ask them to add them to the Project's files.

Never save Social Security numbers, government ID numbers, passwords, or bank or card numbers, even if offered. Say why in one sentence.

## 8. Confirm

Show a one-screen summary: contact line, target roles, limits, screening answers, self-identification choices, and top rules. Ask for corrections.

Then check that Claude in Chrome is connected, and finish with:

> You're set. Open a job posting, drop the link here, and I'll take it from there. I'll always stop before Submit.
