# AI-901 Sample Questions with Answers

20 worked practice questions for the **Microsoft Certified: Azure AI Fundamentals (AI-901)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [AI-901 practice questions](https://www.savemycert.com/practice/azure-ai-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide) on SaveMyCert.

## Question 1

*Identify AI concepts and capabilities*

**A university trains a model on ten years of past admission decisions to rank new applicants. Reviewers find that it ranks applicants from some neighbourhoods lower than applicants with identical grades from other neighbourhoods. Which responsible AI principle does this issue mainly concern?** Choose one.

- **a.** Fairness
- **b.** Inclusiveness
- **c.** Reliability and safety
- **d.** Transparency

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Fairness asks that people in similar circumstances get similar outcomes. Equally qualified applicants are ranked differently because of where they live, which is bias the model learned from historical decisions.
- **b** ❌ Inclusiveness is about making sure no group is excluded from using or benefiting from the system, for example through accessible design. Every applicant here is processed; the problem is that similar applicants get different results.
- **c** ❌ Reliability and safety concerns consistent, safe behaviour under expected and unexpected conditions. The model behaves consistently here; it consistently disadvantages a group.
- **d** ❌ Transparency is about making the system and its limits understandable. Explaining the ranking would not by itself stop it from treating similar applicants differently.

**The concept.** Fairness: AI systems should treat people fairly and give similar outcomes to people in similar circumstances.

**Why this is correct.** The model reproduces a pattern from historical decisions, so applicants with the same grades are ranked differently by neighbourhood. That is the classic fairness problem: bias in the training data leads to discriminatory outputs. Inclusiveness is the tempting near-twin, but it concerns whether people can use and benefit from the system at all, not whether equally qualified people get equal results.

**How to reason it out**

1. Spot the harm: equally qualified people receive different outcomes.
2. Trace the cause: bias in the historical training data.
3. Separate fairness (equal treatment of similar people) from inclusiveness (nobody excluded from using the system).
4. Choose fairness.

> **Exam tip:** Similar people, different outcomes because of group membership: fairness.

</details>

📖 Learn this topic: [Microsoft's Responsible AI Principles for Azure AI Fundamentals (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/microsoft-responsible-ai-principles/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 2

*Identify AI concepts and capabilities*

**A bank trained a loan-approval model on its historical approvals. Before release, the risk team asks for evidence that applicants with similar financial profiles receive similar decisions regardless of age or gender. Which action provides that evidence?** Choose one.

- **a.** Encrypt the training data and restrict which employees can query applicants' age and gender records
- **b.** Compare approval and error rates across age and gender groups with matching financial profiles
- **c.** Publish a notice telling applicants that an AI model makes each approval and which financial data it uses
- **d.** Route approval predictions with a low confidence score to a loan officer for a similar manual review

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Encryption and access control protect privacy and security; they say nothing about whether decisions differ by age or gender.
- **b** ✅ Measuring outcomes and error rates per group, among otherwise similar applicants, shows whether the model treats comparable people differently.
- **c** ❌ A disclosure supports transparency, but it produces no evidence about whether outcomes differ between groups.
- **d** ❌ A confidence threshold improves reliability for uncertain cases, but it does not test whether confident decisions are skewed against a group.

**The concept.** Assessing fairness by comparing model outcomes and errors across sensitive groups.

**Why this is correct.** The request is for evidence that similar applicants get similar decisions across groups, which is a fairness question. The way to get it is to evaluate the model per group, comparing approval rates and error rates among applicants with similar profiles (the fairness assessment in Microsoft's Responsible AI dashboard does exactly this). The other actions are useful but serve transparency, privacy and security, or reliability.

**How to reason it out**

1. Identify the principle behind the request: similar people should get similar decisions.
2. Ask which action measures outcomes per group.
3. Reject actions that serve other principles (disclosure, encryption, human review of uncertain cases).
4. Choose a per-group comparison of approval and error rates.

> **Exam tip:** Fairness is checked by measuring outcomes and errors per group, not assumed.

</details>

📖 Learn this topic: [Microsoft's Responsible AI Principles for Azure AI Fundamentals (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/microsoft-responsible-ai-principles/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 3

*Identify AI concepts and capabilities*

**A recruitment team is building a CV-screening model from five years of hiring decisions, during which most people hired were men. The team wants to reduce the risk that the model scores equally qualified women lower. Which TWO actions help? (Select TWO.)** Choose 2.

- **a.** Compare the model's selection rates and error rates for men and women on a held-out test set
- **b.** Show each candidate which CV features had the largest influence on their screening score
- **c.** Raise the severity threshold of the content filters applied to the screening model's output
- **d.** Remove the gender column from the training data so that the model does not learn a preference for either gender
- **e.** Rebalance or reweight the training data so that both groups are adequately represented

<details>
<summary>Show answer and explanation</summary>

**Answer: a, e**

- **a** ✅ Testing outcomes per group is how a team finds out whether bias remains, instead of assuming the fix worked.
- **b** ❌ Explanations support transparency and help people question a decision, but they do not reduce the bias in the model's scores.
- **c** ❌ Content filters screen for harmful content such as hate or violence in text; they do not detect a ranking model scoring one group lower.
- **d** ❌ Removing the column is not enough: other features such as hobbies, clubs, schools or career gaps act as proxies for gender, so the model can still learn the historical pattern. Only measuring outcomes per group would show whether it has.
- **e** ✅ Training data that under-represents a group is a main source of bias. Rebalancing or reweighting reduces how strongly the model learns the historical skew.

**The concept.** Reducing bias: representative training data plus measuring outcomes per group (proxy features defeat simply removing a sensitive column).

**Why this is correct.** Bias here comes from historical data in which one group dominates. Two things reduce the risk: making the training data more representative, and measuring the model's outcomes per group so any remaining bias is visible. Removing the gender column is the tempting answer, but correlated features act as proxies and let the model rebuild the same pattern, so on its own it neither removes the bias nor proves it is gone. Explanations (transparency) and content filters (safety) address different principles.

**How to reason it out**

1. Identify the source of risk: skewed historical training data.
2. Recall that sensitive attributes leak through proxy features, so deleting a column is not a fix.
3. Pick the data-side mitigation (rebalance or reweight).
4. Pick the measurement step (compare outcomes and errors per group).
5. Reject actions that serve transparency or content safety.

> **Exam tip:** Reduce bias at the data and prove it with per-group testing; deleting the sensitive column is not enough.

</details>

📖 Learn this topic: [Microsoft's Responsible AI Principles for Azure AI Fundamentals (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/microsoft-responsible-ai-principles/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 4

*Identify AI concepts and capabilities*

**A warehouse robot uses computer vision to identify parcels before lifting them. The design makes the robot stop and request help from an operator whenever its confidence score for an identification is below a set threshold. Which responsible AI principle does this design mainly support?** Choose one.

- **a.** The accountability principle
- **b.** The privacy and security principle
- **c.** The transparency principle
- **d.** The reliability and safety principle

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ An operator is involved, but the purpose of the design is to stop unsafe actions on uncertain predictions. Accountability concerns who is answerable for the system and its governance.
- **b** ❌ Privacy and security protects data and systems from exposure and attack. Pausing on low-confidence identifications is about avoiding harm, not protecting data.
- **c** ❌ Transparency is about making the system understandable to people. A confidence threshold that halts the robot does not explain anything to users.
- **d** ✅ The threshold stops the robot from acting on uncertain identifications, so it avoids unintended damage or harm when the model is likely to be wrong.

**The concept.** Reliability and safety: AI is probabilistic, so systems should behave safely when a prediction is uncertain.

**Why this is correct.** Computer vision models return predictions with a confidence score and are sometimes wrong. Refusing to act when confidence is low, and handing the decision to a person, is a safety mechanism that keeps the robot from causing damage. Accountability is the tempting distractor because a human is involved, but the design's goal is safe behaviour under uncertainty.

**How to reason it out**

1. Note that the model's output comes with a confidence score.
2. See what the design does: it avoids acting when the model is unsure.
3. Ask which principle is about avoiding unintended harm: reliability and safety.
4. Don't be drawn to accountability just because a person is involved.

> **Exam tip:** Acting only above a confidence threshold is a reliability and safety control.

</details>

📖 Learn this topic: [Microsoft's Responsible AI Principles for Azure AI Fundamentals (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/microsoft-responsible-ai-principles/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 5

*Identify AI concepts and capabilities*

**A developer reads that a generative AI model's context limit and its pricing are both measured in tokens. What is a token in this context?** Choose one.

- **a.** A numeric vector that captures the meaning of a sentence for similarity search
- **b.** A word, part of a word or punctuation mark that the model handles as one unit
- **c.** A credential that a client application sends to authenticate to the model endpoint
- **d.** A complete sentence, read and answered as one unit of meaning

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ That describes an embedding. Embeddings are computed from tokens, but limits and prices are counted in tokens, not vectors.
- **b** ✅ Models break text into tokens such as whole words, sub-words and punctuation, each with an integer ID. Context limits and usage billing are counted in these units.
- **c** ❌ An access token is an authentication artefact. It has nothing to do with how a model's input and output are measured.
- **d** ❌ Models don't work sentence by sentence. A sentence is usually many tokens.

**The concept.** Tokens are the units of text a language model reads and generates.

**Why this is correct.** Before a model processes text, a tokenizer splits it into tokens: common words, sub-word pieces (such as 'un' in 'unlikely'), punctuation and other frequent character sequences, each mapped to an integer ID. Every limit and meter on a model, from the context window to tokens-per-minute quota and per-token pricing, counts these units. An embedding is a vector derived from tokens, and an access token is an unrelated security credential.

**How to reason it out**

1. Note that the stem is about what limits and pricing count.
2. Recall that a tokenizer splits text into words, sub-words and punctuation.
3. Reject the embedding vector (a representation, not a unit of count) and the authentication credential.
4. Choose the word, sub-word or punctuation unit.

> **Exam tip:** Models read, write and bill in tokens: words, sub-words and punctuation, not whole words or sentences.

</details>

📖 Learn this topic: [How Generative AI Models Work: Tokens, Model Choice and Deployment (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-generative-ai-models-tokens-deployment/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 6

*Identify AI concepts and capabilities*

**A utility company wants its phone line to read each caller's current account balance and due date aloud from the billing database. Which AI workload provides this capability?** Choose one.

- **a.** Text analysis
- **b.** Information extraction
- **c.** Speech recognition
- **d.** Speech synthesis

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Text analysis finds meaning in text (key phrases, entities, sentiment). It produces no audio, so the caller would hear nothing.
- **b** ❌ Information extraction pulls fields out of documents, images or recordings. The balance is already a structured value in the database, so nothing needs extracting.
- **c** ❌ Speech recognition converts spoken audio into text. Here the system starts with text and must produce audio, which is the opposite direction.
- **d** ✅ Speech synthesis (text to speech) turns the balance and due date, which already exist as text, into spoken audio for the caller.

**The concept.** Speech synthesis converts text into natural-sounding spoken audio.

**Why this is correct.** The input is text that already exists (a balance and a date) and the output is something a caller hears. Converting text into audio is speech synthesis. Speech recognition is the reverse direction, and text analysis or information extraction work on content rather than producing speech.

**How to reason it out**

1. Identify the input: a balance and date stored as text.
2. Identify the output: spoken audio on a phone call.
3. Text in, audio out is speech synthesis (text to speech).
4. Rule out speech recognition, which goes from audio to text.

> **Exam tip:** Text to audio is synthesis; audio to text is recognition.

</details>

📖 Learn this topic: [AI Workloads: Text Analysis, Speech, Vision and Information Extraction (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/azure-ai-workloads-text-speech-vision-extraction/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 7

*Identify AI concepts and capabilities*

**A team's generative AI model gave accurate answers throughout a product demo. Why does the reliability and safety principle still require the team to test it with varied and unusual inputs before release?** Choose one.

- **a.** The model retrains on each user's prompts, so its behaviour drifts between requests
- **b.** The model stores past conversations, so earlier sessions leak into later answers
- **c.** The model is probabilistic, so it sometimes produces wrong output that looks confident
- **d.** The model is deterministic, so one demo run shows just one of its possible behaviours

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A deployed model does not retrain itself on each prompt; its weights stay fixed until someone deploys a new version. Testing is needed because of probabilistic output, not drift per request.
- **b** ❌ This describes a privacy concern rather than the reason for reliability testing, and a model deployment does not merge one user's past sessions into another's answers by default.
- **c** ✅ AI models predict likely outputs rather than look up verified facts, so even a model that performed well in a demo produces incorrect but plausible output on some inputs.
- **d** ❌ This contradicts itself: a deterministic model would give the same output every time. Generative models are probabilistic, which is why varied testing matters.

**The concept.** AI systems are based on probabilistic models and are not infallible.

**Why this is correct.** Microsoft frames reliability and safety around the fact that AI is probabilistic: a model generates the most likely output for an input, which is usually but not always right, and it can be confidently wrong on inputs unlike those seen before. A successful demo covers only a few cases, so the team must test a wide range of normal, edge and adversarial inputs and plan for failures.

**How to reason it out**

1. Recall how generative models produce output: by predicting likely tokens.
2. Conclude that output quality varies and errors look plausible.
3. Reject claims about per-prompt retraining or determinism.
4. Connect varied testing to reliability and safety.

> **Exam tip:** AI is probabilistic, not infallible: test beyond the happy path.

</details>

📖 Learn this topic: [Microsoft's Responsible AI Principles for Azure AI Fundamentals (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/microsoft-responsible-ai-principles/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 8

*Identify AI concepts and capabilities*

**A team estimates the monthly cost of a chat solution by counting the words in sample prompts and responses. The token counts reported by the deployment are consistently higher than the team's word counts. What explains the difference?** Choose one.

- **a.** Less common words are split into sub-word pieces, and punctuation is counted as well
- **b.** Each word becomes an embedding with many dimensions, and each dimension is counted
- **c.** Content safety checks on each request are added to the response as extra output tokens
- **d.** The deployment adds the tokens of the earlier requests made in the same billing month

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Tokenizers split rarer words into several sub-word tokens and count punctuation separately, so a text's token count is normally higher than its word count.
- **b** ❌ Embedding dimensions are internal values. Usage is metered per token, not per vector element, or counts would be thousands of times higher.
- **c** ❌ Content filtering runs alongside the model; its checks aren't billed as extra output tokens in the response.
- **d** ❌ Each request is metered on its own input and output. Earlier requests aren't re-counted unless the app resends them as conversation history.

**The concept.** Token counts differ from word counts because of sub-word tokenization.

**Why this is correct.** Tokens include whole words, sub-word pieces and punctuation. Common short words are often a single token, but less common or long words are broken into several pieces, and punctuation marks are tokens too. So a word-based estimate undercounts what the deployment meters. Embedding dimensions are not billing units, and earlier requests are only counted again if the app resends them in the prompt.

**How to reason it out**

1. Recall that usage is metered in tokens.
2. Remember that tokenizers split rarer words into sub-word pieces.
3. Note that punctuation also becomes tokens.
4. Conclude that token counts exceed word counts for the same text.

> **Exam tip:** Estimate cost in tokens, not words: rarer words and punctuation add tokens.

</details>

📖 Learn this topic: [How Generative AI Models Work: Tokens, Model Choice and Deployment (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-generative-ai-models-tokens-deployment/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 9

*Identify AI concepts and capabilities*

**A travel company wants an AI solution that, when a customer says their flight was cancelled, checks seat availability through the airline's API, chooses a suitable flight and completes the rebooking with little human input. Which type of AI workload is this?** Choose one.

- **a.** Generative AI
- **b.** Natural language processing
- **c.** Agentic AI
- **d.** Information extraction

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A generative AI model produces content such as text or images from a prompt. On its own it does not call the airline's API or complete a booking.
- **b** ❌ Language processing helps interpret what the customer said, but it does not plan steps or carry out the rebooking in another system.
- **c** ✅ An agent pursues a goal over several steps and calls tools (here the airline API) to take actions such as completing a booking.
- **d** ❌ Information extraction pulls structured fields from documents or media. Nothing here is extracted from content; the task is to act on the customer's behalf.

**The concept.** Agentic AI: a model that plans multi-step work toward a goal and uses tools to take actions.

**Why this is correct.** The deciding detail is that the solution acts: it queries an API, makes a choice and completes a transaction with little human input. That goal-driven, tool-using behaviour defines agentic AI. Generative AI alone creates content in response to a prompt; it becomes an agent when it is given tools and allowed to decide when to use them.

**How to reason it out**

1. Look for what the solution does, not just what it says.
2. It calls an external API and completes a transaction.
3. Multi-step, goal-driven work with tools is agentic AI.
4. Plain generative AI would only produce a reply.

> **Exam tip:** Creates content = generative AI; takes actions with tools toward a goal = agentic AI.

</details>

📖 Learn this topic: [AI Workloads: Text Analysis, Speech, Vision and Information Extraction (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/azure-ai-workloads-text-speech-vision-extraction/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 10

*Implement AI solutions by using Microsoft Foundry*

**A developer is building a customer support chat app on a model deployed in Microsoft Foundry. Every reply must use a friendly tone, stay on the company's products and decline legal questions, whatever the customer types. Where should these rules be written?** Choose one.

- **a.** In the content filter settings attached to the deployment
- **b.** In the system message that the app sends with each request
- **c.** In each user prompt that a customer types into the chat
- **d.** In an assistant message added after each model response

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Content filters block harmful categories of input and output; they cannot set a friendly tone or restrict answers to the company's products.
- **b** ✅ The system message carries high-priority instructions that set the assistant's role, tone and boundaries for the whole conversation, independent of what the user asks.
- **c** ❌ Customers write the user prompts, so rules placed there depend on what each customer happens to type and would not apply consistently.
- **d** ❌ Assistant messages record what the model said in earlier turns; they are history, not the place for standing instructions.

**The concept.** System message vs user prompt in a chat application.

**Why this is correct.** Standing rules that apply to every turn, such as the assistant's role, tone and what it must decline, belong in the system message, which the app sends with each request and the model treats as high-priority guidance. User prompts carry the customer's specific request, so they cannot enforce consistent behaviour. Content filters screen harmful content but do not shape tone or topic, and assistant messages are conversation history.

**How to reason it out**

1. Notice that the rules apply to every reply, whatever the customer types.
2. Standing behaviour (role, tone, boundaries) is the job of the system message.
3. User prompts hold the per-turn request; assistant messages hold previous model replies.
4. Content filters handle harmful content, not tone or topic scope.

> **Exam tip:** Rules for every turn go in the system message; the request of the moment goes in the user prompt.

</details>

📖 Learn this topic: [Generative AI Apps and Agents in Microsoft Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-generative-ai-apps-agents-microsoft-foundry/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 11

*Implement AI solutions by using Microsoft Foundry*

**A team is drafting the system message for an internal HR assistant that employees will chat with. Which TWO elements belong in the system message? (Select TWO.)** Choose 2.

- **a.** The deployment name that the client code passes to the API
- **b.** The specific question an employee asks in this turn
- **c.** The answer the model returned in the previous turn
- **d.** The assistant's role and the audience it serves
- **e.** What the assistant does when a request is out of scope

<details>
<summary>Show answer and explanation</summary>

**Answer: d, e**

- **a** ❌ The deployment name is a request parameter that selects the model; it is not an instruction to the model.
- **b** ❌ The employee's question changes every turn and is sent as the user prompt, not written into the system message.
- **c** ❌ A previous model reply is conversation history and is sent as an assistant message, not as part of the system message.
- **d** ✅ Defining the role and audience is a core component of a system message: it tells the model what it is and who it is answering.
- **e** ✅ Scope and boundaries, including how to respond when the assistant cannot help, are a recommended component of a system message.

**The concept.** Components of an effective system message.

**Why this is correct.** Microsoft's guidance lists the key components of a system message as the role and task, the audience and tone, scope and boundaries (including what to do when the assistant cannot comply), safety guidelines and, optionally, the tools and data it can use. The employee's question is the user prompt, earlier model replies are assistant messages, and the deployment name is an API parameter rather than prompt content.

**How to reason it out**

1. Ask which items stay the same across every conversation.
2. Role, audience and boundaries are stable instructions, so they belong in the system message.
3. The current question is the user prompt; previous replies are assistant messages.
4. Request parameters such as the deployment name are not part of any prompt.

> **Exam tip:** System message = who the assistant is, who it serves, and where its limits are.

</details>

📖 Learn this topic: [Generative AI Apps and Agents in Microsoft Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-generative-ai-apps-agents-microsoft-foundry/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 12

*Implement AI solutions by using Microsoft Foundry*

**A developer wants a model to label each support email as Billing, Technical or Account and reply with the label only. Early tests return long explanations instead of a single label. Which prompt change is most likely to produce label-only replies?** Choose one.

- **a.** Ask the model to explain step by step before giving the label
- **b.** Raise the temperature so each email gets a more varied label
- **c.** Describe each label's meaning in a longer paragraph in the system message
- **d.** Add a few sample emails, each one followed by its single label

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Step-by-step reasoning makes replies longer, which is the opposite of the label-only output required.
- **b** ❌ A higher temperature makes output more varied and random; it does not teach the model to reply with a single label.
- **c** ❌ Describing what each label means helps the model choose the right label, but it tells rather than shows the reply format, so long explanations can still appear.
- **d** ✅ Including input/output example pairs (few-shot prompting) demonstrates the exact format and labelling expected, so the model imitates it.

**The concept.** Few-shot prompting: examples of the desired input/output pattern.

**Why this is correct.** Few-shot prompting includes one or more examples of the task, typically input and output pairs, so the model can infer the exact behaviour and format wanted. Here, sample emails each followed by a single label show both the label set and the label-only reply. Temperature changes randomness, step-by-step reasoning lengthens replies, and a longer description of the labels explains their meaning without demonstrating the label-only output.

**How to reason it out**

1. Identify the problem: the model ignores the expected output shape.
2. Look for the technique that demonstrates the pattern rather than describes it.
3. Example input/output pairs (few-shot) do exactly that.
4. Reject options that change randomness, lengthen output or only describe the labels.

> **Exam tip:** To get a consistent pattern, show it: a few input/output examples beat more description.

</details>

📖 Learn this topic: [Generative AI Apps and Agents in Microsoft Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-generative-ai-apps-agents-microsoft-foundry/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 13

*Implement AI solutions by using Microsoft Foundry*

**A support team's Python app must find phone numbers and street addresses in customer emails and save a copy of each email with those details masked. The app already creates a `TextAnalyticsClient`. Which method should it call?** Choose one.

- **a.** `recognize_pii_entities()`
- **b.** `extract_key_phrases()`
- **c.** `recognize_linked_entities()`
- **d.** `recognize_entities()`

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ PII detection finds personal details such as phone numbers and addresses and returns a redacted copy of the text alongside the entities it found.
- **b** ❌ Key phrase extraction lists the main talking points of the text; it neither classifies personal details nor redacts them.
- **c** ❌ Entity linking matches well-known entities to a knowledge base such as Wikipedia; it is not designed to find or mask personal data.
- **d** ❌ Named entity recognition labels people, places, organizations and quantities, but it does not return a masked version of the text for privacy purposes.

**The concept.** Azure Language in Foundry Tools offers purpose-built analyzers, each exposed as a TextAnalyticsClient method in the azure-ai-textanalytics Python SDK.

**Why this is correct.** Phone numbers and street addresses are personally identifiable information, and the requirement to store a masked copy points to PII detection, which returns both the detected entities and a redacted_text version. General entity recognition is the tempting near-twin: it finds named things, but it is not a privacy feature and returns no redacted text.

**How to reason it out**

1. Identify what is being detected: personal contact details.
2. Note the second requirement: a masked copy of the text.
3. Match personal data plus redaction to PII detection.
4. Choose recognize_pii_entities() over general entity recognition.

> **Exam tip:** Personal details to mask = recognize_pii_entities(); its result includes redacted_text.

</details>

📖 Learn this topic: [Text Analysis and Speech Apps in Microsoft Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-text-analysis-speech-apps-foundry/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 14

*Implement AI solutions by using Microsoft Foundry*

**A museum wants an app where visitors photograph a painting and ask questions such as "What style is this?" or "What is happening in this scene?" Which kind of model should the team deploy in Microsoft Foundry?** Choose one.

- **a.** A text embedding model that turns inputs into vectors
- **b.** An image generation model that creates new pictures from text
- **c.** A multimodal chat model that accepts images alongside text
- **d.** A video generation model that renders clips from prompts

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Embedding models return numeric vectors for similarity search, not natural-language answers about an image.
- **b** ❌ Image generation models produce new images from descriptions; they do not answer questions about an uploaded photo.
- **c** ✅ A vision-enabled (multimodal) chat model takes the photo and the question in one prompt and answers in natural language.
- **d** ❌ Video generation models such as Sora create video output; they are not used to interpret a still photo.

**The concept.** Foundry offers models that understand images (multimodal or vision-enabled chat models) and models that create visual content (image and video generation models).

**Why this is correct.** The app must read an image and reply in words, which is visual question answering. A multimodal chat model such as a GPT-4.1 or GPT-5 series deployment accepts text and image input together and responds in text. Image and video generation models go the other direction, producing visual output from a prompt.

**How to reason it out**

1. Identify the input: a photo plus a typed question.
2. Identify the output: a natural-language answer.
3. Image in, text out means a vision-enabled chat model.
4. Rule out models whose output is an image, a video or a vector.

> **Exam tip:** Image in, words out = multimodal (vision-enabled) chat model; words in, image out = image generation model.

</details>

📖 Learn this topic: [Computer Vision and Image Generation in Microsoft Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-computer-vision-image-generation-foundry/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 15

*Implement AI solutions by using Microsoft Foundry*

**An accounts payable team wants a Python app that reads supplier PDFs and returns the vendor name, invoice number, line items and amount due as named fields. The team does not want to design its own list of fields. Which analyzer ID should the app pass to Content Understanding?** Choose one.

- **a.** `prebuilt-invoice`
- **b.** `prebuilt-layout`
- **c.** `prebuilt-document`
- **d.** `prebuilt-receipt`

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The invoice analyzer comes with a tuned schema for invoices, including vendor, invoice number, line items and totals, so no field list has to be designed.
- **b** ❌ Layout returns text, tables and structure, but no named fields such as vendor name or amount due.
- **c** ❌ This is a base analyzer used as the parent of a custom analyzer; on its own it brings no invoice field schema, so the team would have to define the fields.
- **d** ❌ The receipt analyzer is tuned for retail and dining sales receipts, not supplier invoices with payment terms and amounts due.

**The concept.** Domain-specific prebuilt analyzers return a ready-made field schema for a known document type.

**Why this is correct.** The requirement is named invoice fields without designing a schema, which is exactly what the domain-specific prebuilt-invoice analyzer provides. The receipt analyzer is the near-twin but targets sales receipts; prebuilt-layout and the prebuilt-document base analyzer produce no invoice fields by themselves.

**How to reason it out**

1. Note the document type: supplier invoices.
2. Note the constraint: no self-designed field list.
3. Pick the domain-specific analyzer for that document type.
4. Reject analyzers that return only text/layout or need a custom schema.

> **Exam tip:** Known document type + no custom schema = the matching domain-specific prebuilt analyzer, such as prebuilt-invoice.

</details>

📖 Learn this topic: [Information Extraction with Azure Content Understanding in Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-content-understanding-information-extraction/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 16

*Implement AI solutions by using Microsoft Foundry*

**A classification prompt works well in the Foundry playground when three labelled examples are included. The developer now builds the same request in Python with a list of role-tagged chat messages. How should the three examples be supplied so that the model treats them as demonstrations rather than as the new request?** Choose one.

- **a.** As a separate request sent just before the user's real question
- **b.** As extra system messages placed after the final user message
- **c.** As a fine-tuning dataset uploaded before the model is deployed
- **d.** As example user and assistant turns after the system message

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Each request is independent unless state is linked, so examples sent in an earlier, separate request are not seen when the real question is answered.
- **b** ❌ Instructions placed after the real question are read as part of the current request, and system messages are not meant to carry worked example turns.
- **c** ❌ Fine-tuning permanently adapts a model and needs a training job; few-shot examples condition only the current request and need no training.
- **d** ✅ In chat APIs, few-shot examples are given as a series of example user and assistant messages after the system message and before the real user message.

**The concept.** Placing few-shot examples in a chat-style request.

**Why this is correct.** With chat-style APIs, few-shot examples are supplied as example user/assistant message pairs that follow the system message and come before the real user message; the model reads them as earlier turns that show the expected answer pattern. Fine-tuning is a different, permanent customization. Examples sent in an unrelated earlier request are not part of the context, and system messages after the user's question blur the request.

**How to reason it out**

1. Recall that few-shot examples are part of the prompt for this one request.
2. In a role-tagged message list, a demonstration looks like a past user turn and the assistant's ideal reply.
3. Place those pairs after the system message and before the real user message.
4. Fine-tuning and separate requests do not put the examples into this request's context.

> **Exam tip:** Few-shot in chat = example user/assistant pairs between the system message and the real question.

</details>

📖 Learn this topic: [Generative AI Apps and Agents in Microsoft Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-generative-ai-apps-agents-microsoft-foundry/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 17

*Implement AI solutions by using Microsoft Foundry*

**A travel site routes each hotel review to a regional team using a table keyed by two-letter ISO 639-1 codes such as `fr` and `ja`. The app calls `results = client.detect_language(reviews)`. Which attribute of each result supplies the routing key?** Choose one.

- **a.** `result.primary_language.name`
- **b.** `result.primary_language.iso6391_name`
- **c.** `result.warnings[0].code`
- **d.** `result.primary_language.confidence_score`

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ name holds the language's English name, such as French or Japanese, not the two-letter code the table is keyed on.
- **b** ✅ iso6391_name holds the two-letter ISO 639-1 code (such as fr or ja) of the detected primary language, which matches the routing table's keys.
- **c** ❌ warnings lists issues the service reported while processing the document; a warning code says nothing about the review's language.
- **d** ❌ confidence_score is a number between 0 and 1 showing how sure the service is about the detected language; it is not the language code itself.

**The concept.** detect_language() returns one result per document. Each result's primary_language is a DetectedLanguage object with three fields: name, iso6391_name and confidence_score.

**Why this is correct.** The routing table is keyed by ISO 639-1 codes, and iso6391_name is the field that carries that code. name is the tempting near-twin in the same object, but it holds a readable name such as French. confidence_score is useful for flagging uncertain detections, not as a key.

**How to reason it out**

1. Identify the value the routing table needs: a two-letter ISO 639-1 code.
2. Recall that each result has a primary_language object.
3. Recall its fields: name, iso6391_name and confidence_score.
4. Use primary_language.iso6391_name.

> **Exam tip:** detect_language(): primary_language.iso6391_name is the code, name is the readable name, confidence_score is the certainty.

</details>

📖 Learn this topic: [Text Analysis and Speech Apps in Microsoft Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-text-analysis-speech-apps-foundry/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 18

*Implement AI solutions by using Microsoft Foundry*

**Before writing any code, a developer wants to see how a newly deployed vision-capable GPT model describes photos of damaged parcels. What is the quickest way to try this in the Foundry portal?** Choose one.

- **a.** Enter a parcel description in the image playground and review the result
- **b.** Upload a parcel photo in the model playground chat and ask about it
- **c.** Fine-tune the deployment with labelled parcel photos and then test it
- **d.** Add parcel photos to an evaluation dataset and run a batch evaluation

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ The image playground is for text-to-image models; it would generate a new picture rather than analyze an existing photo.
- **b** ✅ The model playground lets you attach an image to a chat prompt and see the deployed model's answer immediately, with no code.
- **c** ❌ Fine-tuning is a training step that takes time and data; it is not needed just to see how the base model interprets a photo.
- **d** ❌ Evaluations score many responses against metrics; they are not the quick interactive way to try a single photo and prompt.

**The concept.** The Foundry model playground is the no-code place to chat with a deployed model, including attaching images to prompts for vision-capable models.

**Why this is correct.** In the new Foundry portal, deploying a chat model opens the model playground, where you can upload an image, type a question and read the response. Once the prompt works, the playground's code view shows the equivalent Python. The image playground is the tempting near-twin, but it serves text-to-image models and generates pictures instead of analyzing them.

**How to reason it out**

1. The goal is to test image understanding, not image creation.
2. No code is wanted yet.
3. The model playground chat accepts uploaded images for vision-capable deployments.
4. Training and evaluation are heavier steps that come later, if at all.

> **Exam tip:** Test image understanding in the model playground (upload image + prompt); test image creation in the image playground.

</details>

📖 Learn this topic: [Computer Vision and Image Generation in Microsoft Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-computer-vision-image-generation-foundry/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 19

*Implement AI solutions by using Microsoft Foundry*

**A team is loading several hundred PDF product manuals into a search index that grounds a chat assistant. For each manual it needs markdown that keeps the headings and tables, a text description of each diagram, and a short summary of the whole manual. Which analyzer meets every requirement?** Choose one.

- **a.** `prebuilt-documentFieldSchema`
- **b.** `prebuilt-read`
- **c.** `prebuilt-documentSearch`
- **d.** `prebuilt-layout`

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ This utility analyzer proposes a field schema for a new document type; it does not produce indexable markdown, figure descriptions or summaries.
- **b** ❌ Read provides basic OCR text without layout analysis, so tables, figure descriptions and summaries are all missing.
- **c** ✅ The document RAG analyzer returns structured markdown with tables, figure descriptions and a one-paragraph summary, and is recommended for document ingestion in RAG workflows.
- **d** ❌ Layout keeps headings and tables, but it does not describe diagrams in text or summarize the manual, because it uses no generative model.

**The concept.** RAG analyzers return markdown plus generated descriptions and summaries for search and retrieval workloads.

**Why this is correct.** Only prebuilt-documentSearch combines layout-preserving markdown with generated figure descriptions and a document summary. prebuilt-layout is the tempting near-twin because it keeps tables and headings, but it stops at extraction: nothing in it describes diagrams or summarizes content.

**How to reason it out**

1. List the outputs needed: markdown with tables, diagram descriptions, a summary.
2. Recognize that descriptions and summaries need a generative model.
3. Rule out the extraction-only analyzers (read, layout).
4. Choose the document RAG analyzer over the schema-discovery utility.

> **Exam tip:** Manuals into a RAG index with figure descriptions and summaries = prebuilt-documentSearch.

</details>

📖 Learn this topic: [Information Extraction with Azure Content Understanding in Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-content-understanding-information-extraction/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

## Question 20

*Implement AI solutions by using Microsoft Foundry*

**A company wants its chat app to answer staff questions about a travel policy that was written last month, after the model was trained. Which prompt change most directly reduces made-up answers?** Choose one.

- **a.** Add the policy text to the prompt and answer only from that text
- **b.** Ask for a formal tone that matches the writing style of the policy
- **c.** Lower the max output tokens so the answers stay short and focused
- **d.** Add a system message line telling it not to invent any facts

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Supplying the source text and instructing the model to answer from it (grounding) gives the model current, reliable data to draw on.
- **b** ❌ Tone changes how the answer sounds, not whether its content is accurate.
- **c** ❌ A token limit truncates replies; a short answer can still be invented.
- **d** ❌ An instruction like this alone is often not an adequate mitigation; without the policy text the model still has nothing reliable to answer from.

**The concept.** Grounding prompts in supplied data.

**Why this is correct.** When answers must reflect information the model was not trained on, the most effective prompt technique is to provide grounding data, here the policy text, and instruct the model to answer from it. Telling a model not to invent facts is not enough on its own because it still lacks the facts. Output length and tone do not affect accuracy.

**How to reason it out**

1. Note that the policy is newer than the model's training data.
2. The model cannot know facts it has never seen, so they must be supplied.
3. Put the source text in the prompt and tell the model to answer from it.
4. Length and tone settings do not make content more accurate.

> **Exam tip:** Fresh or private facts: put the source in the prompt and tell the model to use it.

</details>

📖 Learn this topic: [Generative AI Apps and Agents in Microsoft Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-generative-ai-apps-agents-microsoft-foundry/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

---

[← Back to the AI-901 study guide](README.md)
