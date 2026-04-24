**Target Audience Rationale**

The desperate user is someone barely getting by without this product: filling out government forms today causes them significant friction and stress. Our target audience spans three groups: the elderly, the less tech-savvy, and immigrants with limited English proficiency. These users were selected because this product would meaningfully improve their independence and directly alleviate a major pain point. In particular, immigrants face a compounded challenge: limited English fluency combined with an unfamiliarity with US bureaucratic systems. As one interviewee put it, "I come here new, I not understand many government paper."

**How We Became Experts on the Target Audience**

We conducted structured needfinding interviews with members of our target audience, engaging them in open-ended conversations to surface their exact pain points around government forms, and to understand what they hoped a product like ours could do. We showed them a Figma prototype of the product workflow and listened carefully to their reactions, noting where they hesitated, what confused them, and what instilled confidence or trust. Here is the link to the Figma prototype we used to test: https://www.figma.com/make/MoZnDXDEyIj2VzKuhW1oKw/Government-Document-Assistance-UI?t=AmHMwc6ccva0Vr9I-1 
We also made it clear to all the interviewees that we were not testing them, but testing the task flows of our prototype.

**Real-Time Interactions with Target Audience**

We interacted with 5 users in real time, conducting 1:1 interviews with each, with one interview completed per team member. The five interviews are documented here and represent key segments of our target audience, including a recently arrived refugee, a Congolese immigrant, Chinese immigrant parents with limited English proficiency, and a Chinese grandparent with limited tech literacy and virtually no English proficiency (responses are translated). Overall, these interviews helped us better understand the challenges faced by users with varying levels of language fluency and familiarity with government processes.

**Prototypes & Response Measurement**

We showed users a Figma prototype illustrating the product's upload-and-form-assist workflow. We measured response through two methods: 
(1) subjective observations: body language, hesitation points, emotional reactions, and verbal feedback captured during the session
(2) direct quotes: verbatim statements from users about specific UI elements, trust concerns, and feature wishes. 
We did not collect quantitative usability metrics (e.g., task completion time or error rates) in this round; that is a gap to address in future testing.

**Data Collected**

| Theme | Interview 1 — Refugee | Interview 2 — Congolese immigrant | Interview 3 — Chinese immigrant parents | Interview 4 - Chinese grandparent | Interview 5 - Non-tech savvy person | Key insight | Design implication |
|---|---|---|---|---|---|---|---| 
| Document clarity | "I don't know what document first" — unsure which docs to upload | Upload box felt clear, but missing instructions on what the outcome will be | "Sometimes I don’t know which document to choose — the names are confusing" | Unsure of where to begin to look for documents | "I wish I could just tell it what form I'm filling and it would just pull it up as opposed to uploading something" | Users understand the upload mechanic but not what to upload or why | Add contextual examples (e.g., "green card form," "asylum paper") and an explanation of what happens after upload and/or give users options for documents to choose from
| Language & literacy | "English little bit hard, simple but still some words big for me" | "I speak English okay, but still prefer French option" — noticed and appreciated language switcher | "English is not my first language, and official words are hard — I prefer Chinese to understand clearly" | Only speaks English at a very basic level, not proficient in reading. | "I understand the language it's using fine" | Even English-literate users prefer native language; plain language is essential across all copy | Prioritize multilingual support; audit all UI text for complexity; avoid legal/bureaucratic jargon |
| Trust & privacy | "I worry my paper safe or not, but I see privacy message, that help little" | "I still hesitate upload official document, trust is big issue" — suggested showing a demo result first | "I worry about uploading personal documents — I want to know where they go and who can see them" | Is concerned about trusting yet another website, friends in China had their identities stolen | "I would not upload my own information and data, I would instead internalize what it's telling me to do and then do it on my own" | All users have significant trust barriers around uploading sensitive documents | Strengthen trust signals — show a sample result, make the privacy notice more prominent and plain-language |
| Step-by-step guidance | "I confuse what happen after upload, no clear next step" — wants a teacher-like flow | "Feels like first step good, but I not yet see full help" — expected the system to explain each form question | "I need step-by-step help, like someone explaining each part to me" | Doesn't know which boxes to fill or skip, or logical parts of forms | "I can follow this, but I expected it to show me the whole thing explained" | Users see the upload as only step one; they expect a guided walkthrough of the entire form | Build a visible progress model; add per-question explanations, not just document upload |
| Input modality | "I like take photo option" + "I want voice maybe, like it talk to me" | "I like that it say PDF, JPG, photo, makes me feel flexible" | "Taking a photo is easiest for me — I don’t like scanning documents" | "I wish I could just tell it what document I'm working on without having to upload it" | Photo is the best option, can't read English or type well | Multi-modal input (photo, voice) is not just a nice-to-have — it's a key accessibility need | Maintain file-format flexibility; add voice readout as a planned feature |
| Visual design | (No explicit comment on visual design) | "The design clean, I like it, not too much noise" | "The design is simple and not confusing" | "The design is good, but when I clicked on one of the options, I expected it to go directly to it without having to click the send button in the chat at the bottom" | Design is good, but needs to be translated. Icons are understandable | Clean, uncluttered UI reduces cognitive load for low-literacy users | Preserve minimal layout; avoid information overload on any single screen |

**PRD Updates**

Here are the PRD updates we need to do based on what we learned from the interviews: 
1. Add contextual document examples. 
Add example document names (green card, asylum paper) to the upload prompt so users know what to gather before starting.
2. Show Post-upload progress flow.
The upload screen must communicate what happens next. Add a visible step indicator or outcome preview immediately after upload.
3. Elevate priority for multilingual support.
Language switching was specifically noticed and appreciated. Expand from language switcher to full localization including plain-language copy review.
4. Elevate priority for Trust-building features.
Some users hesitated to upload official documents. Add a sample demo result, strengthen the privacy notice, and consider a "what we do with your document" explainer.
5. Nice to have feature: Voice readout.
One user explicitly requested audio guidance ("like it talk to me"). Log as a planned accessibility feature for V2.
6. Scope expansion of per question form guidance.
Users expect the product to explain each individual form question, not just accept the document. The PRD should explicitly scope this as a core feature, not an enhancement.
