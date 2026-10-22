# Domain 1: Identify AI concepts and capabilities (42%)

This domain is the conceptual half of AI-901: the six responsible AI principles, how a generative model turns a prompt into a completion, how to choose and deploy a model in Microsoft Foundry, and the common AI workloads. Questions are short scenarios with one deciding detail, and the distractors are almost always a near-twin: the neighbouring principle, the other deployment type, the technique with a similar name.

## 1.1 Describe principles of responsible AI

- **Six principles:** fairness, reliability and safety, privacy and security, inclusiveness, transparency, accountability.
- **Method:** classify a measure by the problem it _mainly_ solves. One measure can touch several principles, but the exam wants the primary one.

| Principle              | Question it asks                                                       | Typical measures                                                                                         |
| ---------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Fairness               | Do similar people get similar outcomes?                                | Representative data, rebalancing or reweighting, comparing outcomes and error rates per group            |
| Reliability and safety | Does it behave as designed, including on odd input, and avoid harm?    | Wide testing, confidence thresholds, human review of weak cases, content filters, red teaming            |
| Privacy and security   | Is data protected, both in the dataset and in what the system reveals? | Minimize, de-identify, restrict access, encrypt, consent, stop the model disclosing private details      |
| Inclusiveness          | Can everyone use and benefit from it?                                  | Captions, typed input, screen readers, plain language, diverse people in design and testing              |
| Transparency           | Do people understand that AI is involved, how it works and its limits? | Disclose AI use, describe training data, state limitations, transparency notes, interpretability         |
| Accountability         | Who answers for it, and do humans stay in control?                     | Governance framework, review board, named owners, humans as final authority, appeal routes, audit trails |

- **Fairness:**
  - Bias mostly comes from **training data** that reflects historical decisions or under-represents a group.
  - Deleting a sensitive column (gender, ethnicity) does **not** fix it. **Proxy features** such as postcode or CV wording carry the same pattern, and removing the column makes the bias harder to measure.
  - Evidence of fairness = comparing selection and error rates across groups on held-out data. The Azure Machine Learning Responsible AI dashboard has a fairness assessment for this.
  - A model that works noticeably worse for one group (quality of service) is a fairness harm even when nobody is refused anything.
  - Monitor after release; populations drift.
- **Reliability and safety:**
  - AI is **probabilistic**: usually right, sometimes confidently wrong. A good demo proves little.
  - **Confidence threshold:** act automatically above it, hand to a person below it.
  - **Targeted human review** of low-confidence or known-weak categories keeps automation where the model is strong. Error analysis finds those categories.
  - **Safe failure:** decline or escalate instead of guessing.
  - Generative AI: Foundry model deployments (for example Azure OpenAI models) apply **content filtering by default**, powered by Azure AI Content Safety, on prompts and responses. Severity thresholds per category are configurable. Add adversarial testing (red teaming) and monitoring.
- **Privacy and security:**
  - Two sides: the data going _in_ (minimize, limit retention, de-identify, restrict, encrypt, get consent and allow withdrawal) and what comes _out_ (the model must not leak private personal or organizational details).
  - An assistant that can be prompted to quote a customer's home address fails privacy even though nothing it says is offensive.
  - Mitigations: keep sensitive data out of training and grounding sources unless needed, apply the user's own permissions to retrieved documents, test whether prompts can extract private data.
- **Inclusiveness:** about _access_, not outcomes. More than one way to interact; design for slow connections, older devices, other languages; involve people with diverse abilities from the start.
- **Transparency:**
  - Disclose AI use, describe the data and intended uses, state limitations. Microsoft publishes **transparency notes** for its AI services.
  - **Interpretability** is part of transparency. **Global** explanation = which features drive predictions overall. **Local** explanation = which features drove one prediction (for example one patient's risk score).
- **Accountability:** governance boards that approve releases, a named owner per system, humans as the final authority on consequential decisions, a route to appeal to a person.
- **Confusions:**
  - Fairness vs inclusiveness: unequal _results_ for people who use it, or people _shut out_ of using it?
  - Transparency vs accountability: people _understand_ the system, or someone _answers for_ it?
  - Human review: brought in because the model may be wrong (reliability and safety), or because a person must own the decision regardless of confidence (accountability)?
  - Content filters block _harmful_ content (reliability and safety). Leaking a contract clause is _privacy and security_.
  - Explaining one decision is transparency; comparing groups is fairness, even though both use model-analysis tools.
- **Traps:** one scenario can raise two principles (a face check that fails more for darker skin tones = fairness; the same kiosk with no screen at wheelchair height = inclusiveness). Some items ask you to pick two.

📖 Full lesson: [Microsoft's Responsible AI Principles for Azure AI Fundamentals (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/microsoft-responsible-ai-principles/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

## 1.2 Identify AI model components and configurations

- **How generation works:** the prompt is tokenized, each token is embedded as a vector with a positional encoding, transformer attention layers make each vector contextual, then the model outputs a probability for every token in its vocabulary and samples one. Repeat until the end of the response.
- **Prompt** = input text. **Completion** = generated text (the assistant's reply in a chat app).
- The model **does not look facts up**. It continues text from learned patterns, so it can write fluent, confident, false text (an invented citation). Grounding with trusted data reduces this.
- **Tokens:**
  - Words, sub-words and punctuation, each mapped to an integer ID by the tokenizer. Rare or long words split into several tokens.
  - Everything is counted in tokens: context window, max output tokens, TPM quota, pricing (input and output billed, output usually at a higher rate).
  - So token count > word count. A cost estimate built from words comes out low.
- **Embeddings:**
  - A vector of floating-point numbers representing meaning. Similar meaning = vectors close together, measured with **cosine similarity** (closer to 1 = more similar).
  - Used inside every language model, and returned by **embeddings models** (`text-embedding-3-small` / `-large`) for semantic search, recommendations, clustering and the retrieval step of RAG.
  - Length is **fixed** for a model and `dimensions` setting, whatever the input length (1,536 by default for `text-embedding-3-small`; text-embedding-3 models let you request fewer).
  - Keywords need shared words; embeddings match meaning ("waterproof jacket" finds "rain shell").
- **Transformer parts:**

| Component           | Contributes                                                      |
| ------------------- | ---------------------------------------------------------------- |
| Tokenizer           | Splits text into tokens with integer IDs                         |
| Embedding           | Turns each token into a vector                                   |
| Positional encoding | Records each token's position, so word order counts              |
| Attention           | Weighs how strongly other tokens influence each token            |
| Sampling            | Picks the next token from the probabilities (temperature, top_p) |

- **Attention** resolves "bank" in "the river burst its bank" by drawing on "river" and "storm". **Multi-head attention** runs several in parallel. Output = contextual embeddings (same word, different vector in a different sentence).
- **Positional encoding:** "the teacher thanked the student" and its reverse contain identical tokens; only position tells them apart.
- **Encoder vs decoder:** encoder builds representations of the input (BERT); decoder generates one token at a time (GPT chat models).
- **Context window:** max tokens for **one request**, shared by system message, history, grounding data, question, reply and (for reasoning models) hidden reasoning tokens. Models are stateless; chat apps resend history, so long chats overflow. Fix: trim, summarize or slide the history, or pick a larger window.
- **Model catalog:** discover, filter and compare models; each has a **model card**. Compare before deploying with **leaderboards** (quality, safety, cost, throughput) and side-by-side view; test after deploying in the **playground**.
  - **Foundry Models sold directly by Azure** (all Azure OpenAI models plus selected others): hosted by Microsoft, Azure SLAs, billed through your subscription.
  - **Partner and community models** (for example Hugging Face): provider's terms, support and SLA.

| Need                                       | Model type                    | Examples                     |
| ------------------------------------------ | ----------------------------- | ---------------------------- |
| Fast chat, drafting, summarizing at volume | General-purpose chat          | GPT-4.1, GPT-4o              |
| Multi-step maths, planning, analysis, code | Reasoning                     | o-series, GPT-5 reasoning    |
| Question about an image, answer in text    | Multimodal chat (image input) | GPT-4o, GPT-4.1              |
| Semantic search, similarity, retrieval     | Embeddings                    | text-embedding-3-small/large |
| New still image from text                  | Image generation              | gpt-image-1 family           |
| New video from text                        | Video generation              | Sora                         |
| On-device, offline, low memory or cost     | Small language model (SLM)    | Phi family                   |

- **Reasoning models** add latency and **reasoning tokens** (never shown, billed as output, counted in the context window). For simple, high-volume, real-time chat, a standard chat model is faster and cheaper.
- **SLMs** trade breadth and reasoning depth for low cost, low latency and modest hardware. A bigger context window is **not** an SLM advantage (Phi-4-mini about 128,000 tokens; large models accept more).
- Spoken input or output needs an audio-capable variant (GPT-4o audio or realtime), not a standard text-and-image deployment.
- **Deployment type = location scope + capacity model.**

| Location scope      | Processing may happen                         |
| ------------------- | --------------------------------------------- |
| Global              | Any Azure region where the model is available |
| Data Zone           | Only within the US, EU or Asia-Pacific zone   |
| Standard / Regional | Only within the resource's Azure geography    |

| Capacity model | How it works                                                                                          | Fits                                    |
| -------------- | ----------------------------------------------------------------------------------------------------- | --------------------------------------- |
| Standard       | Pay per token, shared best-effort capacity                                                            | Most workloads, variable traffic        |
| Provisioned    | Reserved throughput in PTUs                                                                           | Steady high volume, predictable latency |
| Batch          | File of requests, async, separate enqueued-token quota, 24-hour target, 50% less than Global Standard | Large non-urgent jobs                   |
| Developer      | Per token for fine-tuned models, no SLA, no residency guarantee, auto-deleted after 24 hours          | Short evaluation of a fine-tuned model  |

- **Global Standard** is Microsoft's recommended starting point: lowest price, broadest availability, highest default quota, newest models first. Data at rest stays in the resource's geography in every scope; the scope governs _processing_.
- Read each requirement against its own axis: "US-only processing, results can wait" = **Data Zone Batch**. Reserved capacity only comes from Provisioned; residency only from Data Zone or Standard/Regional.
- **Serverless API** (Foundry Models; standard/provisioned/batch/Developer; Microsoft runs infrastructure) vs **managed compute** (open, partner and custom-weight models on dedicated Foundry-managed VMs, **billed hourly per GPU SKU** whether or not requests arrive; preview in the current Foundry).
- **TPM** = throughput allocated to a deployment from your subscription quota; it implies a requests-per-minute limit. TPM usage is estimated from prompt size **and** the max output tokens setting.

| Symptom                                       | Cause                     | Fix                                                          |
| --------------------------------------------- | ------------------------- | ------------------------------------------------------------ |
| 429 rate-limit errors at peak, requests valid | TPM / RPM exceeded        | Raise TPM, lower max output tokens, smooth traffic, back off |
| Input-too-long error on one request           | Context window exceeded   | Trim or summarize input, or larger-window model              |
| Reply cut short, marked incomplete, no error  | Max output tokens reached | Raise max output tokens                                      |

- **Request parameters:**
  - **Temperature** (0 to 2): low (0.2) = focused, consistent (legal, factual, extraction); high = varied, creative; 0 ≈ deterministic.
  - **top_p** (nucleus sampling): also controls variety. Change temperature **or** top_p, not both.
  - **Max output tokens** caps one response and bounds cost and TPM. Named `max_output_tokens` (Responses API), `max_tokens` or `max_completion_tokens` (Chat Completions).
  - **Stop sequences** end generation at a string. **Presence/frequency penalties** discourage repetition.
  - o-series and GPT-5 reasoning models **reject** temperature, top_p, penalties, `logit_bias` and `max_tokens`. Use `max_completion_tokens` or `max_output_tokens` (includes reasoning tokens) and `reasoning_effort`. Some newer reasoning models (GPT-6 family) do accept temperature and top_p, so check the model card.
- **Traps:**
  - Context window (size of one request) vs TPM (traffic per minute).
  - Multimodal (image in) vs image generation (image out) vs Azure AI Vision (tags/captions existing images).
  - A truncated reply is not an error; a 429 is not a "request too long".

📖 Full lesson: [How Generative AI Models Work: Tokens, Model Choice and Deployment (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-generative-ai-models-tokens-deployment/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

## 1.3 Identify AI workloads

- **Name the input and the output** and the workload follows.

| Workload               | Input                           | Output                                              | Example                                               |
| ---------------------- | ------------------------------- | --------------------------------------------------- | ----------------------------------------------------- |
| Generative AI          | Prompt (text, image, audio)     | New content                                         | Draft a product description                           |
| Agentic AI             | A goal                          | Actions completed in other systems                  | Reschedule a delivery via an API and update the order |
| Text analysis          | Existing text                   | Key phrases, entities, sentiment, summary, language | Track how customers feel                              |
| Speech                 | Audio or text                   | Text from audio, or audio from text                 | Dictation; narrated audiobook                         |
| Computer vision        | Images or frames                | Labels, boxes, pixel masks, text, captions          | Locate defects on a circuit board                     |
| Information extraction | Documents, images, audio, video | Structured fields ready for another system          | Policy number and start date from certificates        |

- Combined requirements need combined workloads: an in-car assistant = recognition + synthesis; a shelf camera = object detection + OCR.
- **Agentic vs generative:** an agent = generative model + instructions + **tools it decides to call** + multi-step planning toward a goal. Generating text is not agentic. **Grounding** in a knowledge base is not agentic either. Agents use a pretrained model, not one trained from scratch. In Foundry they are built with **Foundry Agent Service**.
- **Text analysis (Azure Language in Foundry Tools, prebuilt, no training):**
  - **Key phrase extraction** (the exam guide says keyword extraction): a list of main concepts from the text, no category, no sentiment.
  - **NER:** finds entities and types them (Person, Organization, Location, DateTime, Quantity, Product). Custom NER learns your own types.
  - **PII detection:** finds personal data and can return a **redacted** copy.
  - **Entity linking:** links well-known entities to a knowledge base (Wikipedia) to disambiguate ("Mars" planet vs company). Returns links, not types.
  - **Text analytics for health:** diagnoses, medications, dosages and their relations.
  - **Language detection:** which language a text is in.
  - One category for a whole document = **text classification**, not entity detection.
  - Feature status: Azure Language **Entity Linking retires 1 September 2028** and **Key Phrase Extraction 31 March 2029**; the techniques remain valid exam concepts.
- **Sentiment analysis:** positive / neutral / negative (document can be mixed) per document and per sentence, with confidence scores. **Opinion mining** (aspect-based) pairs each target with its opinion and gives each pair its own sentiment ("pasta → delicious, positive; service → slow, negative").
- **Summarization:** **extractive** returns selected source sentences word for word (traceable, wording unchanged); **abstractive** writes new sentences (readable recap). A chat model asked to summarize is abstractive. Key phrases are not a summary.
- **Speech recognition (speech to text), Azure Speech in Foundry Tools:**
  - Real-time transcription; fast transcription (one file, quickly); batch transcription (large stored volumes, async).
  - **Custom speech:** adapt recognition to jargon and noisy audio or accents.
  - **Speaker diarization:** who said what.
  - **Language identification:** picks the spoken language from **candidate languages you supply**, at the start or continuously. It names the language; it does not translate.
  - **Speech translation:** only when speaker and listener use different languages.
  - **Keyword recognition** (wake word); **pronunciation assessment** (scores pronunciation for learners).
- **Speech synthesis (text to speech):**
  - **Neural voices:** prebuilt natural voices.
  - **SSML:** XML that controls _how_ words are spoken (pronunciation, rate, pitch, volume, pauses, style).
  - **Custom voice** (now called professional voice): a private brand voice trained from a voice talent's recordings; limited access, needs an application and the talent's consent.
  - Prebuilt voice = _which_ standard voice; SSML = _how_; custom voice = _whose_.
- **Computer vision:**

| Task                  | Returns                         | Cannot                                 |
| --------------------- | ------------------------------- | -------------------------------------- |
| Image classification  | One label for the image         | Count or locate                        |
| Object detection      | Class + bounding box per object | Measure exact irregular areas          |
| Semantic segmentation | A class per pixel               | Separate touching objects of one class |
| OCR                   | Printed or handwritten text     | Detect the objects themselves          |
| Captioning            | A sentence describing the scene | Exact counts or positions              |
| Tagging               | List of things present          | Say where each tag is                  |

- Rule of thumb: **what** = classification; **what and where** = detection; **which pixels** = segmentation; **what does it say** = OCR.
- **Multimodal vs image generation:** a multimodal model (GPT-4o and later) reads an image and answers in text (visual question answering, comparing images, reading a chart). Image generation (GPT-image series; DALL-E 3 retired) **generates** a new image from text, or **edits** an existing one, where the fully transparent pixels of a **mask** mark the region to regenerate (inpainting).
- **Information extraction:**
  - **OCR** returns all the text; **field extraction** returns named values (OrderNumber, DeliveryDate).
  - Tools: **Azure Content Understanding in Foundry Tools** (documents, images, audio, video via analyzers with a field schema) and Azure Document Intelligence in Foundry Tools (prebuilt and custom form models).
  - Outputs: content and layout (with a Markdown rendering), fields, **confidence** 0 to 1 per field (threshold drives straight-through processing vs human review), **grounding** (where in the source), classification of document type.
  - Field methods: **Extract** (verbatim, documents only, needs source-and-confidence grounding), **Classify** (one value from a fixed list), **Generate** (free-form, any content type, including a value spoken word for word in audio).
  - Audio: transcript with speakers, then fields. Video: segments into scenes or chapters and describes each from **both** visuals and speech, plus transcript and keyframes.
- **Traps:**
  - Custom _speech_ (recognition) vs custom _voice_ (synthesis).
  - Language identification vs translation.
  - Reading text in a photo is OCR (vision), not speech or text analysis.
  - "Word for word" points to extractive summary or the Extract method; "fixed set of labels" points to Classify.

📖 Full lesson: [AI Workloads: Text Analysis, Speech, Vision and Information Extraction (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/azure-ai-workloads-text-speech-vision-extraction/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

[← Back to the study guide](../README.md)
