# Part 2: Reflection Document

## Part A — AI Grading Reflection

*What happened when you asked AI to grade your project?*

---

### A1. AI Model 1 — Summary (ChatGPT)

- Which AI model did you use? (name and version if known)
- What score did it suggest for each category?
- What were its main strengths comments?
- What did it say you should improve?

---

### A2. AI Model 2 — Summary (Claude)

- Which AI model did you use? 
Claude Opus 5.5

- What score did it suggest for each category?

```text
A. Content & Presentation: 1.2/2.0
B. GitHub Usage & Collaboration: 1.1/2.0
C. AI Evaluation Setup: 0.9/2.0
D and E: pending
```

- What were its main strengths comments?

```text
- The topic is very recent, clearly about AI and relevant to software developers.
- The writing is mostly plain and easy to follow, especially the ethics and future outlook notes.
- The main points I checked hold up. NIST's post-quantum standards aren't affected, and Cloudflare did bring its target forward from 2029 to the end of 2027.
- The developer "Next Steps" section gives practical advice.

- The folder structure is clear.
- You used separate branches and merged four pull requests.
- There are two Discussions, including a pinned one on choosing the topic.

- The ChatGPT prompt includes the full rubric, and its response is saved with a share link.

```

- What did it say you should improve?

```text
- **No discussion question:** the README heading is empty, and I found no question elsewhere in the repo.
- **Unfinished README:** Key Findings is still placeholder text and the video link is empty.
- **Reported claim stated as fact:** your notes say the NSA asked companies to pause research. This comes from news reports citing anonymous sources, so write "reportedly".
- **Misleading sentence:** the developer notes say the announcement is not confirmation of active internet flaws. OpenAI and Anthropic did confirm weaknesses. What they said is that these aren't an immediate threat.
- **Proofreading:** fix "reamin", "Impostantly" and "Open AI".

- **Missing contributor:** I found no commits from Rei Jashari on any branch.
- **Unmerged work:** Curtis's two commits are only on `ai-evaluation-curtis`, not on `main`.
- **Uneven contributions:** most commits are Bryan's, and several went straight to `main`.
- **Leftover template text:** remove "GitHub habits to follow" from the README.
- **Broken link:** `ai-mgitodel-1.md` should be `ai-model-1.md`.
- **Issues:** make sure they are assigned and closed. This score could move once they're checked.

- Merge that branch, since both evaluation files are empty on `main`.
- Save this prompt and my full response in `ai-model-2.md`.
- Make sure the prompt is in your own words, as the rubric requires.
```

---

### A3. Comparison — What Was Similar? What Was Different?

- Where did the two AI models agree?

```text
- Topic is strong: recent and relevant to AI
- README unfinished: no discussion question, placeholder Key Findings, no video link
- Neither could watch the video, so Category A was provisional
- Same Category B score (1.1/2): credited folders, 4 merged PRs, the topic discussion
- Category C was the weakest category for both
- Warned against overstating the threat (a weakness ≠ broken encryption)
```

- Where did they disagree?

```text
- Overall: Claude 53/100, ChatGPT 45/100
- Category A: Claude 1.2, ChatGPT 1.1
- Category C: Claude 0.9, ChatGPT 0.5. Claude found ChatGPT's response on Curtis's branch, ChatGPT found nothing saved
- Issues: ChatGPT said none existed, Claude said the page didn't load
- Branches: only Claude checked them (Rei had no commits, Curtis's work wasn't merged, some commits went straight to main)
- D and E: ChatGPT left them pending, Claude put 0 in its table
- Only Claude gave a letter grade (D)
- Only Claude flagged the student IDs, typos, the broken link and specific factual errors
```

- Did one AI give more useful or detailed feedback than the other? Why do you think that is?

```text
- Claude: shorter but more specific (names, branches, files, claims), so each point is easy to act on
- ChatGPT: longer but generic, repeats its own table, has leftover citation clutter
- Why:
    - Claude dug deeper (branches, fact-checking)
    - Claude went second, so there was more to grade
    - Claude saw ChatGPT's response first, which may explain the identical B score
    - The prompt didn't say how deeply to check, so each model chose its own depth
- ChatGPT's plus: clearer on not penalizing D/E, and a good checklist for the reflections
```

---

### A4. Do You Agree With the AI's Grade?

- Do you think the AI's suggested grade is fair? Why or why not?

```text
We think that the AI suggestions are fair given what we had in our repo at that time. It was also not able to checkout the youtube video which is a big part of section A. At the time, no one had gone through the repo to look for typos or any small issues that we might've had so it is fair that it pointed out all of those things.
```

- Was there anything the AI said that surprised you?

```text
- Claude found that Rei had no commits on any branch
- Claude admitted it had read ChatGPT's evaluation first, so its grade wasn't fully independent
- Claude checked the research against outside sources and caught the NSA claim being stated as fact
- The scores were low (45 and 53) and only 8 points apart, even though the models looked at different amounts of the repo
```

- Was there anything the AI got wrong, missed, or misunderstood about your project?

```text
- The video: neither model could watch it, but it's a big part of Category A. Both A scores leave it out.
- Issues (ChatGPT): it said none existed, and it also said it had inspected the Issues page. Which is odd because there was definitely there. 
- Branches (ChatGPT): it said it couldn't verify branch use, but the branches were there. Claude found them.
```

---

### A5. What Would You Do Differently?

- Based on what the AI told you, is there anything you would change if you could redo the project?
- Is there anything the AI suggested that you think is NOT worth changing? Explain why.

---

## Part B — AI Research Assistance Reflection

*How did AI help you (or not help you) while you were working on this project?*

---

### B1. How You Used AI During Research

- Which AI tools did you use during the research phase? (e.g., ChatGPT, Claude, Gemini, Copilot, Perplexity, etc.)
- What specific tasks did you use AI for? (e.g., finding facts, summarizing news articles, brainstorming topic ideas, writing or editing a draft, making slides, preparing questions)

---

### B2. What Worked Well

- What was the most useful thing an AI did for your group?
- Can you give a specific example? (What did you ask? What did it give you that was actually helpful?)

---

### B3. What Did Not Work Well

- Were there any times the AI gave you incorrect, outdated, or unhelpful information?
- What did you have to double-check, correct, or do yourself instead?
- Give at least one specific example.

---

### B4. Overall Reflection

- How did using AI change the way your group worked on this project?
- If you did a similar project next time, would you use AI the same way? Would you do anything differently?
- What is the most important thing this experience taught you about AI as a tool?