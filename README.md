# AI-901 Study Guide: Microsoft Certified: Azure AI Fundamentals

A free, open study guide for the **Microsoft Certified: Azure AI Fundamentals (AI-901)** exam: revision notes for every domain, side-by-side comparisons of commonly confused services, a glossary, 20 worked sample questions, and the official syllabus as a checklist with a full lesson for every topic.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/azure-ai-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/azure-ai-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide) are a one-time paid upgrade.

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [What is in this repo](#what-is-in-this-repo)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Identify AI concepts and capabilities](#domain-1-identify-ai-concepts-and-capabilities)
  - [Domain 2: Implement AI solutions by using Microsoft Foundry](#domain-2-implement-ai-solutions-by-using-microsoft-foundry)
- [How to study for AI-901](#how-to-study-for-ai-901)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | AI-901 |
| Level | Foundational |
| Questions | 40–60 |
| Time limit | 45 min |
| Passing score | 700 / 1000 |
| Format | Multiple choice & more |
| Exam fee | $99 (US; varies by country) |
| Valid for | Does not expire |

Exam details change. Always confirm them in the official [Microsoft AI-901 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901) from Microsoft Learn.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Identify AI concepts and capabilities](#domain-1-identify-ai-concepts-and-capabilities) | 42% | 3 |
| 2 | [Implement AI solutions by using Microsoft Foundry](#domain-2-implement-ai-solutions-by-using-microsoft-foundry) | 58% | 4 |

That is 2 domains and 7 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

Microsoft publishes each weight as a range (for example 30–35%). The figures here fall within those ranges, adjusted to add up to 100%.

## What is in this repo

| File | What it gives you |
|---|---|
| [Domain 1 notes](notes/domain-1-identify-ai-concepts-and-capabilities.md) | Identify AI concepts and capabilities: condensed revision notes per topic |
| [Domain 2 notes](notes/domain-2-implement-ai-solutions-by-using-microsoft-foundry.md) | Implement AI solutions by using Microsoft Foundry: condensed revision notes per topic |
| [Commonly confused services](comparisons.md) | Side-by-side tables of the services questions set against each other |
| [Glossary](glossary.md) | Every in-scope term and service in one sentence |
| [Sample questions](sample-questions.md) | 20 worked questions with answers and reasoning |
| [Exam-day guide](exam-day-guide.md) | Booking, testing options, scoring, results and retakes |

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Identify AI concepts and capabilities

**Weight: 42%.** The ideas behind AI solutions: responsible AI principles, how generative AI models work and how to choose and deploy one, and the common AI workloads — generative and agentic AI, text analysis, speech, computer vision and information extraction.

📝 Revision notes: [Domain 1: Identify AI concepts and capabilities](notes/domain-1-identify-ai-concepts-and-capabilities.md)

- [ ] **Describe principles of responsible AI**
  <br>Considerations for fairness; reliability and safety; privacy and security; inclusiveness; transparency; and accountability in an AI solution.
  - 📖 Lesson: [Microsoft's Responsible AI Principles for Azure AI Fundamentals (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/microsoft-responsible-ai-principles/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)
  - Must know: The six principles are fairness, reliability and safety, privacy and security, inclusiveness, transparency and accountability; classify a measure by the problem it mainly solves.
  - Must know: Fairness: similar people get similar outcomes. Bias usually comes from historical or unrepresentative training data, and removing a sensitive column does not fix it because proxy features carry the same pattern.
- [ ] **Identify AI model components and configurations**
  <br>How generative AI models work (tokens, embeddings, transformers, prompts and completions); identifying an appropriate AI model based on its capabilities (e.g. chat, reasoning, multimodal, embeddings, image generation); identifying appropriate model deployment options and configuration parameters (deployment types, temperature, max tokens and similar settings).
  - 📖 Lesson: [How Generative AI Models Work: Tokens, Model Choice and Deployment (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-generative-ai-models-tokens-deployment/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)
  - Must know: A language model generates text by predicting a probable next token over and over; it doesn't look facts up, so it can sound confident while being wrong.
  - Must know: Tokens are words, sub-words and punctuation; context windows, max output tokens, TPM quota and pricing are all counted in tokens, so token counts exceed word counts.
- [ ] **Identify AI workloads**
  <br>Scenarios for common AI workloads — generative and agentic AI, text analysis, speech, computer vision, information extraction; text analysis techniques (keyword extraction, entity detection, sentiment analysis, summarization); speech recognition and speech synthesis features; computer vision and image-generation model capabilities; techniques to extract information from text, images, audio and video.
  - 📖 Lesson: [AI Workloads: Text Analysis, Speech, Vision and Information Extraction (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/azure-ai-workloads-text-speech-vision-extraction/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)
  - Must know: Identify a workload by its input and output: new content = generative AI; completed actions through tools = agentic AI; insights from existing text = text analysis; audio ↔ text = speech; labels, boxes, pixels or text from images = computer vision; structured fields from content = information extraction.
  - Must know: An agent is a generative model plus instructions plus tools it decides to call; generating text or grounding answers in a knowledge base does not make an app an agent.

### Domain 2: Implement AI solutions by using Microsoft Foundry

**Weight: 58%.** Hands-on AI in Microsoft Foundry: deploying models, prompting, building lightweight chat and agent clients with the Foundry SDK, and text, speech, vision and Content Understanding applications.

📝 Revision notes: [Domain 2: Implement AI solutions by using Microsoft Foundry](notes/domain-2-implement-ai-solutions-by-using-microsoft-foundry.md)

- [ ] **Implement generative AI apps and agents by using Foundry**
  <br>Create effective system and user prompts for generative AI models; deploy a model and interact with it in the Foundry portal; create a lightweight chat client application by using the Foundry SDK; create and test a single-agent solution in the Foundry portal; create a lightweight client application for an agent.
  - 📖 Lesson: [Generative AI Apps and Agents in Microsoft Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-generative-ai-apps-agents-microsoft-foundry/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)
  - Must know: The system message carries standing rules (role, audience, tone, scope, out-of-scope behaviour, safety, format); the user prompt carries this turn's request; assistant messages are history or examples. Guardrails (content filters) screen harmful content; they do not define role or scope.
  - Must know: Few-shot examples demonstrate the output and only affect the current request; in chat APIs they are example user/assistant turns after the system message. Fine-tuning is the permanent alternative.
- [ ] **Implement AI solutions for text and speech by using Foundry**
  <br>Build a lightweight application that includes text analysis; respond to spoken prompts by using a deployed multimodal model; build a lightweight application by using Azure Speech in Foundry Tools.
  - 📖 Lesson: [Text Analysis and Speech Apps in Microsoft Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-text-analysis-speech-apps-foundry/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)
  - Must know: Azure Language returns consistent, structured fields; a deployed model returns flexible generated text — pick by the shape of result the app needs.
  - Must know: TextAnalyticsClient takes the Foundry resource endpoint and AzureKeyCredential(key); no separate Language resource and no deployment name.
- [ ] **Implement AI solutions with computer vision and image-generation capabilities by using Foundry**
  <br>Interpret visual input in prompts by using a deployed multimodal model; create new visual outputs by using generative models; build a lightweight application that includes vision capabilities.
  - 📖 Lesson: [Computer Vision and Image Generation in Microsoft Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-computer-vision-image-generation-foundry/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)
  - Must know: Image in, words out needs a multimodal (vision-enabled) chat model; words in, image or video out needs a GPT-image, FLUX or Sora model.
  - Must know: An 'image input not supported' error means a text-only deployment: deploy a vision-capable model.
- [ ] **Implement AI solutions for information extraction by using Foundry**
  <br>Extract information from documents and forms, from images, and from audio and video by using Azure Content Understanding in Foundry Tools; build a lightweight application with information extraction capabilities by using Content Understanding.
  - 📖 Lesson: [Information Extraction with Azure Content Understanding in Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-content-understanding-information-extraction/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)
  - Must know: An analyzer is a reusable configuration (content type, settings, models, optional field schema) that returns the same JSON shape every time; fields are matched by meaning, so one well-described field covers every label variant.
  - Must know: prebuilt-read, prebuilt-layout and prebuilt-digitalParse need no model deployments or generative tokens; layout adds tables, sections and figures.

## How to study for AI-901

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [AI-901 revision notes](https://www.savemycert.com/revision/azure-ai-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide), free with an account.
2. **Practice straight after reading.** Answer [AI-901 practice questions](https://www.savemycert.com/practice/azure-ai-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [AI-901 mock exam](https://www.savemycert.com/mocks/azure-ai-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [AI-901 cheat sheet](https://www.savemycert.com/cheat-sheet/azure-ai-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked AI-901 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Microsoft AI-901 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901): the official source (Microsoft Learn)
- [AI-901 certification overview](https://www.savemycert.com/certifications/azure-ai-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)
- [AI-901 revision notes](https://www.savemycert.com/revision/azure-ai-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide): every lesson, free with an account
- [AI-901 practice questions](https://www.savemycert.com/practice/azure-ai-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide): with an explanation on every option
- [AI-901 mock exams](https://www.savemycert.com/mocks/azure-ai-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [AI-901 cheat sheet](https://www.savemycert.com/cheat-sheet/azure-ai-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Microsoft Learn. Microsoft Certified: Azure AI Fundamentals and AI-901 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
