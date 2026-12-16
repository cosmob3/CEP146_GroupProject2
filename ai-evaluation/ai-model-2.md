# AI Model 2 - Claude

## Prompt
```
You are an instructor who is teaching an introductory college level course about software development tools. The current topic being taught in class is Artificial Intelligence (AI). You have recently assigned a group project to the class where students are tasked to write research on a recent/ongoing AI topic. 
I have attached the contents of my group’s submission below. The GitHub repo contains the research that was written and the YouTube link contains a video summary of the research. Given our submission and the grading criteria, please provide an honest score (using the percent weightage and one out of 100), an overall grade, any strengths, and areas to improve on. The AI evaluation and reflection documents will be updated once this is complete.

GitHub Repo: https://github.com/cosmob3/CEP146_GroupProject2
YouTube link: https://youtu.be/cSCYDeZ6xes

Grading Criteria:
Category A: Content & Presentation - Weight: 2% 
Summary: Quality of your AI topic, video, and discussion question. 
Category B: GitHub Usage & Collaboration - Weight: 2% 
Summary: How well your team used GitHub throughout the project. 
Category C: AI Evaluation Setup - Weight: 2% 
Summary: How you set up prompts and submitted your project to 2 AI models. Category D: AI Grading Reflection - Weight: 2% 
Summary: Your reflection on what the AI said about your project. 
Category E: AI Research Reflection - Weight: 2% 
Summary: Your reflection on how AI helped or did not help your research. 
Total weight: 10% 

A. CONTENT & PRESENTATION:
The following would get a score of 1.8–2.0%: 
- Topic is recent and clearly relevant to AI.
- Information is accurate and well-explained.
- Video is engaging, well-organized, and within the 2:30–3:00 minute limit.
- All team members appear and speak.
- Discussion question is thoughtful and meaningful. 

B. GITHUB USAGE & COLLABORATION:
The following would get a score of 1.8–2.0%:
- Repository is organized and easy to navigate. 
- All team members have meaningful commits. 
- Branches and pull requests are used properly.
- Issues are created, assigned, and closed. 
- GitHub Discussions are used for team communication and peer responses. 
- README is complete with all required information. 
- All team discussions, task assignments, and peer responses must happen using GitHub features. 
- Work done in group chats, email, or other tools outside of GitHub will not count as collaboration evidence. 

C. AI EVALUATION SETUP:
The following would get a score of 1.8–2.0%: 
- Project was submitted to 2 different AI models. 
- Full prompts are saved and clearly visible in the repository. 
- Grading rubric was included in the prompts. 
- AI responses are saved in full. 
- Prompts are thoughtful, specific, and clearly written. 
- The student's own words were used, not just a copy of the sample. 

D. AI GRADING REFLECTION 
The following would get a score of 1.8–2.0%: 
- Reflection follows the required structure (A1–A5). 
- Both AI results are clearly summarized. 
- The group compares the two results and points out real differences or similarities.
- The group shares a clear, honest opinion about whether they agree with the AI's grade, with specific reasons. 
- Shows genuine critical thinking. 

E. AI RESEARCH REFLECTION 
The following would get a score of 1.8–2.0%: 
- Reflection follows the required structure (B1–B4).
- Specific examples are given for what worked and what did not.
- The group honestly discusses times AI gave wrong or unhelpful information.
- The final reflection shows real learning about AI's limitations and usefulness as a tool. 
```

## AI Response(s)

### Response 1 (before final version)
https://claude.ai/share/5c77767e-8d06-4ab4-bdbd-11209caf80ad

```
I'll go through the repository (files, commit history, branches, issues and discussions) and see what I can access from the video, then score each category against your rubric.

I've read the whole repo, including its branches, and fact-checked the main claims. Now retrying the Issues, Pull Requests and Discussions pages, which were rate-limited, then I'll score.

# CEP146 Group Project 2: Evaluation (Claude Sonnet 5.5)

**Provisional grade: D, 53/100** for Categories A to C (3.2% of 6%). The letter assumes Seneca's grading scale. With D and E still blank, the submission as it stands is **3.2% of 10%, or 32/100**.

| Category | Score | Out of 100 | Status |
|---|---|---|---|
| A. Content & Presentation | 1.2 / 2% | 60 | Provisional, video not viewed |
| B. GitHub Usage & Collaboration | 1.1 / 2% | 55 | Provisional, Issues not viewed |
| C. AI Evaluation Setup | 0.9 / 2% | 45 | In progress |
| D. AI Grading Reflection | 0 / 2% | 0 | Blank template, pending |
| E. AI Research Reflection | 0 / 2% | 0 | Blank template, pending |

**What I couldn't check:** YouTube blocked my request, so I haven't judged the video's length, quality or who speaks. The Issues page didn't load, and I didn't read the discussion comments.

## A. Content & Presentation: 1.2%

**Strengths**
- The topic is very recent, clearly about AI and relevant to software developers.
- The writing is mostly plain and easy to follow, especially the ethics and future outlook notes.
- The main points I checked hold up. NIST's post-quantum standards aren't affected, and Cloudflare did bring its target forward from 2029 to the end of 2027.
- The developer "Next Steps" section gives practical advice.

**Improve**
- **No discussion question:** the README heading is empty, and I found no question elsewhere in the repo.
- **Unfinished README:** Key Findings is still placeholder text and the video link is empty.
- **Reported claim stated as fact:** your notes say the NSA asked companies to pause research. This comes from news reports citing anonymous sources, so write "reportedly".
- **Misleading sentence:** the developer notes say the announcement is not confirmation of active internet flaws. OpenAI and Anthropic did confirm weaknesses. What they said is that these aren't an immediate threat.
- **Proofreading:** fix "reamin", "Impostantly" and "Open AI".

## B. GitHub Usage & Collaboration: 1.1%

**Strengths**
- The folder structure is clear.
- You used separate branches and merged four pull requests.
- There are two Discussions, including a pinned one on choosing the topic.

**Improve**
- **Missing contributor:** I found no commits from Rei Jashari on any branch.
- **Unmerged work:** Curtis's two commits are only on `ai-evaluation-curtis`, not on `main`.
- **Uneven contributions:** most commits are Bryan's, and several went straight to `main`.
- **Leftover template text:** remove "GitHub habits to follow" from the README.
- **Broken link:** `ai-mgitodel-1.md` should be `ai-model-1.md`.
- **Issues:** make sure they are assigned and closed. This score could move once they're checked.

## C. AI Evaluation Setup: 0.9%

**Strengths**
- The ChatGPT prompt includes the full rubric, and its response is saved with a share link.

**Improve**
- Merge that branch, since both evaluation files are empty on `main`.
- Save this prompt and my full response in `ai-model-2.md`.
- Make sure the prompt is in your own words, as the rubric requires.

## D and E: pending
For D, compare actual scores and reasons, and say where either AI was wrong or couldn't see something. For E, give real examples of what you asked AI during research and what you had to correct.

## Fix these first
1. **Remove the student IDs from the public README.** Two are visible, and they will remain in the commit history, so ask your instructor whether that needs cleaning up.
2. Add the discussion question, key findings and video link.
3. Have Rei commit meaningful work, and merge Curtis's branch through a pull request.
4. Complete the two evaluation files and `reflection.md`.
5. Add the NSA guidance PDF from your developer notes to `SOURCE.md`.

**Note for your comparison (A3):** I saw the saved ChatGPT evaluation while reviewing your branches, so my scores aren't a fully blind second opinion. Mention that in your reflection.
```
