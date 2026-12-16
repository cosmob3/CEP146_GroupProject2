# Part 2: Reflection Document

## Part A — AI Grading Reflection

*What happened when you asked AI to grade your project?*

---

### A1. AI Model 1 — Summary (ChatGPT)

- Which AI model did you use? (name and version if known)
  ChatGPT
  
- What score did it suggest for each category?
  | Category                        | Score       |
  | ------------------------------- | ----------- |
  | A. Content & Presentation       | 1.1 / 2     |
  | B. GitHub Usage & Collaboration | 1.1 / 2     |
  | C. AI Evaluation Setup          | 0.5 / 2     |
  | D. AI Grading Reflection        | Pending     |
  | E. AI Research Reflection       | Pending     |
  | **Evaluated subtotal**          | **2.7 / 6** |
  
- What were its main strengths comments?
  It highlights as the project's main strengths: a good topic selection (current and relevant), good team organization (showing GitHub collaboration),       use of relevant research sources and have a good project structure. 
  
- What did it say you should improve?
  We needed to complete missing sections, improve our research explanations, show better GitHub collaboration (create and close issues), include the        missing AI evaluation evidence and finish the reflection section.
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

Yes, based on the AI feedback, we would change some things if we could redo the project. First, we would organize the GitHub tasks better and make sure everyone has clear responsibilities and contributes to the project. We would also complete the README sections earlier instead of leaving some parts until the end. Finally, we would organize the AI evaluation files from the beginning and double-check that all the project requirements are completed before submitting. This would help us avoid missing information and have better evidence of our teamwork.

- Is there anything the AI suggested that you think is NOT worth changing? Explain why.

Most AI suggestions were related to incomplete work. Therefore, instead of considering them not worth changing, they are necessary and serve as a guide to completing the project. Other suggestions were related to fixing typos and improving the distribution of work. In general, they are valid and logical suggestions that need to be addressed.

The only suggestion that is not worth changing is the deletion of the student IDs from the README because including them is a requirement of the project. Therefore, this was an inaccurate Claude suggestion.

---

## Part B — AI Research Assistance Reflection

*How did AI help you (or not help you) while you were working on this project?*

---
## Part B --- AI Research Assistance Reflection

### B1. How You Used AI During Research

We used ChatGPT and Claude during the research phase of our project. We mainly used these tools to explore potential topics, conduct research, and find relevant sources. We also used AI to combine the research conducted by each team member into one coherent script. Finally, we used Claude to create the slides for our presentation.

### B2. What Worked Well

One of the most useful aspects of AI was its ability to provide a clear, step-by-step overview of everything we needed to accomplish. It helped us keep track of the project requirements by creating checklists and identifying outstanding tasks.

For example, we asked AI to review our progress against the project requirements. It identified what we still needed to complete and helped us work towards having a complete script and accompanying presentation slides.

### B3. What Did Not Work Well

We did not encounter any information provided by AI that we identified as incorrect or outdated. However, certain aspects of the project still required our own involvement and coordination. Organizing the workload, communicating with team members, and coordinating the recording were tasks we had to manage ourselves.

For example, although AI helped us prepare the script and presentation slides, we still had to organize and record the video together in person.

### B4. Overall Reflection

Using AI streamlined the entire process of working on this project. It helped us stay on track, identify what information we needed, and combine the research of different team members into a coherent presentation.

If we were to complete a similar project in the future, we would use AI in much the same way. We found it to be an efficient and consistent tool that helped us manage our workload and meet the project requirements.

The most important thing this experience taught us is how versatile AI has become. It is capable of performing a wide range of tasks, from conducting research and combining information to creating professional-looking presentation slides. However, we also learned that effective teamwork and human involvement remain important to the success of a project.
