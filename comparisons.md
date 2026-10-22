# AI-901 Commonly Confused Services and Concepts

Side-by-side comparisons of the AI-901 services and ideas that exam questions most often set against each other. Each table ends with the one thing to remember.

- [Domain 1: Identify AI concepts and capabilities](#domain-1-identify-ai-concepts-and-capabilities)
- [Domain 2: Implement AI solutions by using Microsoft Foundry](#domain-2-implement-ai-solutions-by-using-microsoft-foundry)

## Domain 1: Identify AI concepts and capabilities

### Fairness vs Inclusiveness

|              | Fairness                                                         | Inclusiveness                                          |
| ------------ | ---------------------------------------------------------------- | ------------------------------------------------------ |
| Concern      | Equal outcomes and quality of service for people who use it      | Nobody shut out of using or benefiting from it         |
| Typical harm | A model that approves fewer loans or misreads more for one group | A voice-only app someone cannot hear or speak to       |
| Measures     | Representative data, rebalancing, comparing rates per group      | Captions, typed input, screen readers, diverse testers |
| Exam cue     | "similar applicants, different decisions", "more errors for"     | "cannot use", "accessibility", "slow connection"       |

**Remember:** fairness is about results for users; inclusiveness is about access in the first place.

### Transparency vs Accountability

|          | Transparency                                                            | Accountability                                                               |
| -------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Goal     | People understand the system                                            | Someone answers for the system                                               |
| Aimed at | Users and people affected                                               | The organization                                                             |
| Measures | Disclose AI use, describe data, state limits, global/local explanations | Governance board, named owners, human final authority, appeals, audit trails |
| Exam cue | "tell users it is AI", "why this score"                                 | "who signs off", "approve before release", "appeal to a person"              |

**Remember:** transparency = understand it; accountability = own it.

### Reliability and safety vs Privacy and security

|          | Reliability and safety                                                     | Privacy and security                                                |
| -------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Risk     | Wrong, unsafe or harmful behaviour                                         | Personal or organizational data exposed                             |
| Measures | Testing, confidence thresholds, safe failure, content filters, red teaming | Minimize, de-identify, encrypt, restrict, consent, block disclosure |
| Exam cue | "hateful content", "low confidence", "unexpected input"                    | "quotes a customer's address", "training data contains names"       |

**Remember:** content filters block harmful content; they do not stop a model leaking private data.

### Tokens vs Embeddings vs Keywords

|          | Token                             | Embedding                               | Keyword / key phrase                 |
| -------- | --------------------------------- | --------------------------------------- | ------------------------------------ |
| What     | A unit of text with an integer ID | A vector of floats representing meaning | A word or phrase taken from the text |
| Used for | Counting limits, quota and price  | Semantic search, similarity, retrieval  | Tags, topic lists, keyword search    |
| Matches  | n/a                               | Meaning, even with no shared words      | Only shared words                    |

**Remember:** limits and billing are in tokens; "find similar meaning" means embeddings.

### Context window vs TPM vs Max output tokens

|               | Context window                          | Tokens per minute (TPM)               | Max output tokens                            |
| ------------- | --------------------------------------- | ------------------------------------- | -------------------------------------------- |
| Limits        | Size of one request (input + output)    | Traffic per minute on a deployment    | Length of one response                       |
| When exceeded | Input-too-long error                    | 429 rate-limit errors                 | Reply cut short, marked incomplete, no error |
| Fix           | Trim or summarize history, larger model | Raise TPM, smaller requests, back off | Raise the limit                              |

**Remember:** an error on one big request is the context window; errors only at peak traffic are TPM.

### Chat model vs Reasoning model vs Small language model

|           | General chat                      | Reasoning                                                                                                  | SLM (Phi)                                                     |
| --------- | --------------------------------- | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Best for  | Fast, high-volume conversation    | Multi-step maths, planning, code                                                                           | On-device, offline, low cost                                  |
| Cost      | Lower, low latency                | Higher latency, hidden reasoning tokens billed                                                             | Low cost and latency, modest hardware                         |
| Trade-off | Faster and cheaper on simple chat | Slower and costlier; o-series/GPT-5 reject temperature/top_p (use max_completion_tokens, reasoning_effort) | Less breadth and reasoning depth; no context-window advantage |

**Remember:** reasoning is not "always better"; SLMs do not win on context window size.

### Global vs Data Zone vs Standard (regional)

|             | Global                                                   | Data Zone                      | Standard / Regional             |
| ----------- | -------------------------------------------------------- | ------------------------------ | ------------------------------- |
| Processing  | Any region with the model                                | Within US, EU or Asia-Pacific  | Within the resource's geography |
| Choose when | No residency requirement                                 | Data must stay in one zone     | Data must stay in one geography |
| Note        | Lowest price, highest default quota, newest models first | Processing limited to the zone | Narrowest processing boundary   |

**Remember:** scope decides where processing happens; data at rest stays in the resource's geography either way.

### Standard vs Provisioned vs Batch vs Developer

|           | Standard            | Provisioned                      | Batch                                    | Developer                           |
| --------- | ------------------- | -------------------------------- | ---------------------------------------- | ----------------------------------- |
| Billing   | Per token           | Reserved PTUs                    | Per token, 50% less than Global Standard | Per token                           |
| Behaviour | Shared, best effort | Predictable low-variance latency | Async, 24-hour target                    | No SLA, auto-deleted after 24 hours |
| Exam cue  | "variable traffic"  | "reserved capacity"              | "results can wait a day"                 | "short trial of a fine-tuned model" |

**Remember:** combine axes: "EU only, results tomorrow" is Data Zone Batch.

### Multimodal model vs Image-generation model

|           | Multimodal (vision) chat model       | Image-generation model                        |
| --------- | ------------------------------------ | --------------------------------------------- |
| Direction | Image in, text out                   | Text in (optionally an image), image out      |
| Examples  | GPT-4o, GPT-4.1                      | GPT-image series                              |
| Exam cue  | "what does this warning light mean?" | "create an illustration", "change one region" |

**Remember:** reading a picture and drawing one are opposite directions.

### Key phrase extraction vs NER vs Entity linking vs PII detection

|          | Key phrases         | NER                                    | Entity linking                  | PII detection                       |
| -------- | ------------------- | -------------------------------------- | ------------------------------- | ----------------------------------- |
| Returns  | List of main topics | Entities with types (Person, Location) | Links to a knowledge base entry | Personal data + redacted text       |
| Exam cue | "what is it about"  | "label people, places, dates"          | "which Mars is meant"           | "mask phone numbers before sharing" |

**Remember:** topics are key phrases; typed things are entities; disambiguation is linking.

### Sentiment analysis vs Opinion mining

|          | Sentiment analysis                                     | Opinion mining                              |
| -------- | ------------------------------------------------------ | ------------------------------------------- |
| Level    | Document and sentence                                  | Each aspect (target + opinion)              |
| Output   | Positive, neutral, negative (or mixed) with confidence | Sentiment per aspect                        |
| Exam cue | "how do customers feel overall"                        | "which features were praised or criticised" |

**Remember:** if the question needs the _thing_ being praised, it is opinion mining.

### Extractive vs Abstractive summarization

|           | Extractive                        | Abstractive                         |
| --------- | --------------------------------- | ----------------------------------- |
| Sentences | Copied word for word              | Newly written                       |
| Strength  | Traceable, wording unchanged      | Readable, concise recap             |
| Exam cue  | "exact wording must be preserved" | "plain-language recap of a meeting" |

**Remember:** "word for word" = extractive.

### Custom speech vs SSML vs Custom voice

|           | Custom speech                       | SSML                                      | Custom voice                  |
| --------- | ----------------------------------- | ----------------------------------------- | ----------------------------- |
| Direction | Audio → text (recognition)          | Text → audio (synthesis)                  | Text → audio (synthesis)      |
| Controls  | Accuracy on jargon, noise, accents  | How words are spoken: rate, pitch, pauses | Whose voice it is             |
| Exam cue  | "transcripts misspell part numbers" | "slow down", "pronounce this name"        | "a voice unique to our brand" |

**Remember:** custom _speech_ listens better; custom _voice_ speaks differently.

### Classification vs Object detection vs Segmentation vs OCR

|         | Classification         | Object detection         | Semantic segmentation    | OCR               |
| ------- | ---------------------- | ------------------------ | ------------------------ | ----------------- |
| Returns | Label(s) for the image | Class + box per object   | Class per pixel          | Text in the image |
| Answers | What                   | What and where, how many | Which pixels, exact area | What does it say  |

**Remember:** counting needs detection; exact irregular areas need segmentation.

### Generative AI vs Agentic AI

|        | Generative AI app                | AI agent                          |
| ------ | -------------------------------- | --------------------------------- |
| Output | Content                          | A completed task in other systems |
| Steps  | Usually one prompt, one response | Several, choosing what to do next |
| Tools  | Not needed (may be grounded)     | Calls tools and takes actions     |

**Remember:** neither generating text nor grounding makes something an agent; tool use and action do.

### Extract vs Classify vs Generate (field methods)

|          | Extract              | Classify                    | Generate                             |
| -------- | -------------------- | --------------------------- | ------------------------------------ |
| Produces | Verbatim value       | One value from a fixed list | Free-form value                      |
| Content  | Documents only       | Any                         | Any                                  |
| Exam cue | "exactly as printed" | "High, Medium or Low"       | "short recap", value spoken in audio |

**Remember:** audio and video never use extract.

## Domain 2: Implement AI solutions by using Microsoft Foundry

### System message vs User prompt vs Guardrails

|          | System message                                    | User prompt                     | Guardrails (content filters)              |
| -------- | ------------------------------------------------- | ------------------------------- | ----------------------------------------- |
| Carries  | Role, tone, scope, out-of-scope behaviour, format | This turn's request and content | Detection and blocking of harmful content |
| Applies  | Every turn                                        | Current turn                    | Every prompt and response                 |
| Exam cue | "must hold whatever the user types"               | "the user asks..."              | "block hateful or violent content"        |

**Remember:** guardrails screen for harm; they never define the assistant's role or subject area.

### Few-shot examples vs Fine-tuning

|          | Few-shot examples                                | Fine-tuning                                  |
| -------- | ------------------------------------------------ | -------------------------------------------- |
| Where    | Example user/assistant turns in the request      | A customized model trained before deployment |
| Lasts    | Current request only                             | Permanent for that model                     |
| Exam cue | "reply with the label only, like these examples" | "train on our dataset"                       |

**Remember:** few-shot shows the model; fine-tuning changes the model.

### previous_response_id vs Conversation vs Resending messages

|                 | previous_response_id        | Conversation                                     | Resend the messages list       |
| --------------- | --------------------------- | ------------------------------------------------ | ------------------------------ |
| History kept by | Service (stored responses)  | Service (conversation items)                     | Client                         |
| How             | Pass the last response's id | `conversations.create()`, pass its id every call | Append every turn and send all |
| Instructions    | Not carried; resend         | Not stored; resend                               | System message in the list     |

**Remember:** instructions apply only to the call they are sent with.

### Model playground vs Agents playground

|          | Model playground                                                                | Agents playground                                                    |
| -------- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Tests    | One deployment                                                                  | One agent                                                            |
| Features | System message, parameters, compare up to three models, Code tab, Save as agent | Instructions, tools, knowledge, multi-turn chat, tracing, evaluation |
| Exam cue | "compare two models with the same prompt"                                       | "see which tool the agent called"                                    |

**Remember:** tracing of tool calls lives in the agents playground.

### Code interpreter vs File search vs Function tool

|          | Code interpreter                       | File search                        | Function tool                                     |
| -------- | -------------------------------------- | ---------------------------------- | ------------------------------------------------- |
| Does     | Runs Python in a sandbox               | Retrieves text from uploaded files | Asks your app to run its own code                 |
| Works on | Isolated sandbox (no internal network) | Documents uploaded to the agent    | Your application                                  |
| Exam cue | "calculate", "chart from a CSV"        | "answer from our uploaded manuals" | "check an internal system only the app can reach" |

**Remember:** the service never runs a function tool; the app returns `function_call_output` with the same `call_id`.

### Prompt agent vs Hosted agent

|            | Prompt agent                                            | Hosted agent                 |
| ---------- | ------------------------------------------------------- | ---------------------------- |
| Defined by | Model deployment + instructions + tools (configuration) | Your own code in a container |
| Code       | None to host; Foundry runs it                           | You write and package it     |
| Exam cue   | "no code, created in the portal"                        | "custom agent code"          |

**Remember:** a prompt agent is configuration only (each saved change is a new version); a hosted agent runs your own code.

### Azure Language vs Deployed model (text analysis)

|          | Azure Language in Foundry Tools                                    | Deployed general-purpose model              |
| -------- | ------------------------------------------------------------------ | ------------------------------------------- |
| Ask by   | Calling an analyzer method                                         | Writing a prompt                            |
| Returns  | Fixed fields: labels, scores, codes, redacted text                 | Generated text that can vary per run        |
| Exam cue | "store the language code in a column", "redact PII before storage" | "extract the points, then rewrite politely" |

**Remember:** choose by the shape of result the app needs.

### Language SDK endpoint vs OpenAI v1 endpoint vs api.openai.com

|          | `<resource>.cognitiveservices.azure.com` | `<resource>.openai.azure.com/openai/v1/`      | `api.openai.com/v1/`                |
| -------- | ---------------------------------------- | --------------------------------------------- | ----------------------------------- |
| Client   | Language and Speech SDKs                 | OpenAI library for your deployments           | OpenAI's public service             |
| Exam cue | `TextAnalyticsClient`, `SpeechConfig`    | `OpenAI(base_url=...)` with a deployment name | Never reaches your Foundry resource |

**Remember:** the Language client takes no deployment name.

### AudioConfig vs AudioOutputConfig

|             | AudioConfig                   | AudioOutputConfig           |
| ----------- | ----------------------------- | --------------------------- |
| Used with   | SpeechRecognizer (input)      | SpeechSynthesizer (output)  |
| `filename=` | Reads a recording             | Writes the speech to a file |
| Device      | `use_default_microphone=True` | `use_default_speaker=True`  |

**Remember:** the class name says the direction.

### recognize_once vs Continuous recognition vs Batch transcription

|          | `recognize_once_async()` | `start_continuous_recognition()` | Batch transcription (REST)      |
| -------- | ------------------------ | -------------------------------- | ------------------------------- |
| Stops    | After one utterance      | When you stop it                 | Async job, results later        |
| Results  | Returned directly        | `recognized` events              | Fetched when the job finishes   |
| Exam cue | "voice command"          | "live captions", "long file"     | "call-centre archive overnight" |

**Remember:** build transcripts from `recognized`, not `recognizing`.

### NoMatch vs Canceled (Error)

|             | NoMatch                               | Canceled with CancellationReason.Error    |
| ----------- | ------------------------------------- | ----------------------------------------- |
| Means       | Audio processed, no speech recognized | The request failed                        |
| Usual cause | Silence or noise                      | Wrong, missing or rotated key or endpoint |
| Read        | `no_match_details`                    | `cancellation_details.error_details`      |

**Remember:** NoMatch is a quiet input; Canceled is a broken request.

### Speech SDK vs Audio-capable chat model vs Voice Live

|       | Speech SDK pipeline                      | Audio-capable chat model          | Voice Live                               |
| ----- | ---------------------------------------- | --------------------------------- | ---------------------------------------- |
| Shape | STT → model → TTS, wired by you          | One deployment, one call per turn | One managed real-time session            |
| Fits  | Full control: SSML, custom voice, locale | A short spoken question           | Real-time voice agent with interruptions |

**Remember:** more control means more wiring; Voice Live manages the loop.

### Public URL vs Base64 data URL vs file_id

|                | Public URL                | Base64 data URL                 | file_id                         |
| -------------- | ------------------------- | ------------------------------- | ------------------------------- |
| Who fetches    | The service               | Nobody; bytes are inline        | Uploaded once via the Files API |
| Private images | Fails                     | Works                           | Works                           |
| Exam cue       | "hosted on a public site" | "image in private blob storage" | "upload once, reuse by ID"      |

**Remember:** managed identity on storage does not help the service fetch a private URL.

### detail low vs high vs auto

|        | low              | high                     | auto (default)                  |
| ------ | ---------------- | ------------------------ | ------------------------------- |
| Tokens | Small fixed cost | More tokens and time     | Model decides                   |
| Fits   | Coarse sorting   | Small text, tiny defects | General use, not a cost control |

**Remember:** only a higher detail level adds visual information; prompts cannot recover what the model never saw.

### images.generate vs images.edit vs image_generation tool

|          | `images.generate`               | `images.edit`                                  | Responses `image_generation` tool      |
| -------- | ------------------------------- | ---------------------------------------------- | -------------------------------------- |
| Input    | Prompt only                     | Real image(s) + prompt, optional mask          | Chat turn; model decides when to draw  |
| Output   | `data[i].b64_json`              | `data[i].b64_json`                             | `image_generation_call` item, `result` |
| Exam cue | "new banner from a description" | "use our actual mascot", "change only the sky" | "refine the poster turn by turn"       |

**Remember:** GPT-image returns base64, never URLs; decode before saving.

### Content filter threshold vs Prompt Shields

|          | Custom content filter                                      | Prompt Shields                                        |
| -------- | ---------------------------------------------------------- | ----------------------------------------------------- |
| Detects  | Harmful categories by severity                             | Jailbreak and prompt-injection attempts               |
| Changes  | Lower threshold for a category, assigned to the deployment | Not the severity level at which a category is blocked |
| Exam cue | "block milder violent imagery too"                         | "users try to override the instructions"              |

**Remember:** Prompt Shields don't change category severity levels.

### Content extraction vs RAG vs Domain analyzers

|             | read / layout / digitalParse          | documentSearch, audioSearch...    | invoice, receipt, idDocument...       |
| ----------- | ------------------------------------- | --------------------------------- | ------------------------------------- |
| Returns     | Text (and layout)                     | Markdown + summary or description | Ready-made named fields               |
| Deployments | None                                  | Required                          | Required                              |
| Exam cue    | "lowest cost", "no generative tokens" | "feed a search index"             | "supplier invoices, no schema design" |

**Remember:** tables without generative cost = `prebuilt-layout`.

### prebuilt-audioSearch vs prebuilt-callCenter

|          | prebuilt-audioSearch           | prebuilt-callCenter        |
| -------- | ------------------------------ | -------------------------- |
| Speakers | Generic (Speaker 1, Speaker 2) | Roles (Agent, Customer)    |
| Extras   | Summary                        | Summary, sentiment, topics |

**Remember:** contact-centre analytics out of the box = callCenter.

### Resource defaults vs Per-request modelDeployments vs models property

|          | Resource-level defaults          | Per-request `modelDeployments`      | Analyzer `models`    |
| -------- | -------------------------------- | ----------------------------------- | -------------------- |
| Holds    | Model name → deployment mapping  | Override for one call               | Catalog model names  |
| Exam cue | "every analyzer on the resource" | "try a new deployment for one test" | not deployment names |

**Remember:** deployments exist but no mapping = prebuilt analyzers fail.

### enableSegment + contentCategories vs segmentPerPage

|           | enableSegment + contentCategories       | segmentPerPage                 |
| --------- | --------------------------------------- | ------------------------------ |
| Splits by | Logical document, classified and routed | Page                           |
| Fits      | Mixed packs with multi-page documents   | Every page is its own document |

**Remember:** per-page splitting cuts multi-page documents apart.

[← Back to the study guide](README.md)
