# Domain 2: Implement AI solutions by using Microsoft Foundry (58%)

The heavier, hands-on half of AI-901. It covers prompts and deployments in the Foundry portal, small Python clients for models and agents, text analysis and speech apps, vision and image generation, and information extraction with Content Understanding. Expect short scenarios and brief Python fragments where the options come from the same SDK, so you need to know what each similar-looking method, setting, part type and result field actually does.

## 2.1 Implement generative AI apps and agents by using Foundry

- **Message roles:**

| Role      | Carries                                                                                                                |
| --------- | ---------------------------------------------------------------------------------------------------------------------- |
| System    | Standing rules for every turn: role, task, audience, tone, scope, out-of-scope behaviour, safety, tools, output format |
| User      | This turn's request and the content to work on                                                                         |
| Assistant | Earlier replies (history), or example replies in a few-shot prompt                                                     |

- Rules that must hold **whatever the user types** go in the system message.
- **Content filters**, shown as **guardrails** in the current Foundry portal (built on Azure AI Content Safety), block harmful input and output. They do not define role, tone or subject area.
- **Zero-shot** = instructions only. **One-shot / few-shot** = add worked input-output examples. Examples are the most reliable way to fix an exact reply shape (one label, no explanation).
  - In chat APIs, few-shot examples are **user/assistant turn pairs after the system message, before the real user message**.
  - They affect the current request only. **Fine-tuning** is the permanent alternative (trains a customized model before deployment).
- **Grounding** fixes made-up answers: put the facts in the prompt and tell the model to answer only from them. "Do not invent facts" alone does not help, because the model still lacks the facts.
  - Give the model an **"out"** ("not found") so it doesn't fill gaps with a guess.
  - Ask for **citations** so unsupported claims become visible.
  - Parameters change _how_ it writes, not _what it knows_. For big or changing document sets, automate grounding with retrieval (file search or Azure AI Search tool).
- **Parseable output:** describe the exact structure **and** show an example (or prime the start of the output).
  - Max output tokens truncates, a **stop sequence** ends at a string, low temperature makes the format repeatable: none of them _defines_ the structure.
  - The "out" must live **inside** the format (for example `null` for a missing JSON field). A plain "not found", or any line before or after the object, breaks the parser.
- **Clear prompts:** be specific; fence pasted content with delimiters (`---`) **and** say what the block is (otherwise text inside, such as a request in an email, may be obeyed); break big tasks into steps; mind **recency bias** (end of prompt weighs more), so state the task first and test repeating it after long content.
- These techniques are for standard chat models. **Reasoning models** (o-series, gpt-5) do best with short, direct instructions.
- **Deploy before use:** choose a model in the catalog → check region availability → deploy → test. Fine-tuning and agents build on a deployment. ("Instant" models without deployment are a limited preview.)
- **Deployment name vs model name:** code passes the **deployment name** as `model` (gpt-4o deployed as `trip-helper` → `model="trip-helper"`). Resource and project names go in the **project endpoint**: `https://<resource-name>.services.ai.azure.com/api/projects/<project-name>`.
- **Model playground:** system message and parameters; **compare up to three models** with synchronized input; **Code** tab for sample code; **Open in VS Code** (for the Web); **Save as agent**.
- **Foundry SDK chat client (Python):**
  - Package **`azure-ai-projects`** → `AIProjectClient(endpoint=..., credential=DefaultAzureCredential())` → `project.get_openai_client()` → `client.responses.create(model=<deployment>, instructions=..., input=...)` → `response.output_text`.
  - `azure-identity` / `DefaultAzureCredential` supplies the credential; it is not a client.
  - Text generation always goes through the OpenAI client the project returns. Per-service libraries and older standalone inference clients are separate packages.
  - **Auth is Microsoft Entra ID only** for the project client, no API key. A new machine needs a signed-in identity (`az login`) **and** a role on the resource or project. **Foundry User** (formerly Azure AI User) is the least-privilege developer role.
- **Multi-turn state** (each `responses.create` is independent):
  - `previous_response_id=<last id>`: the service supplies the earlier chain.
  - A **conversation** (`conversations.create()`), its id passed on every call: the service stores each turn's items.
  - `instructions` apply **only to the call they're sent with**; they are not carried by chaining, and a conversation stores message items, not instructions. Send them every call.
  - Chaining needs **stored** responses (stored by default).
  - The old pattern (resend the whole `messages` list) still works but keeps history on the client. Using the same deployment or client object does not link calls.
- **Prompt agent** (Foundry Agent Service) = **model deployment + instructions + optional tools**, defined by configuration, stored and **versioned** in the project (each saved change = new version). **Hosted agent** = your own code in a container that Foundry runs.
  - Clients call the agent by name and send only user input, so editing instructions or tools in the portal changes behaviour for every client with no redeploy. Memory still needs a conversation or previous response id.

| Tool             | Use when the agent must                                        |
| ---------------- | -------------------------------------------------------------- |
| Code interpreter | Run Python in a sandbox: calculations, transform a CSV, charts |
| File search      | Answer from documents uploaded to the agent                    |
| Web search       | Bring in current public information                            |
| Azure AI Search  | Ground in an existing search index                             |
| Function tool    | Have **your app** run its own code (reach internal systems)    |
| OpenAPI tool     | Call an external HTTP API described by an OpenAPI spec         |
| MCP              | Use tools exposed by a Model Context Protocol server           |

- Code interpreter's sandbox cannot reach your internal network; a function tool can, because it runs in your app.
- **Agents playground:** edit instructions, add tools and knowledge, multi-turn chat, **tracing** per response (which tools were called, with what input and output) and evaluation data. Model playground = one deployment; agents playground = one agent.
- **Client app for an agent:** `project.get_openai_client(agent_name="TripPlanner")` → create **one** conversation → pass `conversation=conversation.id` on every `responses.create`. The agent binding applies its stored instructions and tools; creating versions is a separate admin task.
- **Function-call round trip:**
  1. Response contains a `function_call` item (name, arguments, `call_id`) instead of answer text.
  2. App runs its own function with those arguments.
  3. App sends a `function_call_output` item with the **same `call_id`** in the same conversation (or chained).
  4. App reads the final answer from the next response.
- **Traps:**
  - Guardrails are safety, not role or scope.
  - Catalog model name vs deployment name vs endpoint.
  - The service never runs a function tool's code.
  - Few-shot ≠ fine-tuning.

📖 Full lesson: [Generative AI Apps and Agents in Microsoft Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-generative-ai-apps-agents-microsoft-foundry/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

## 2.2 Implement AI solutions for text and speech by using Foundry

- **Deployed model vs Azure Language in Foundry Tools:** both come from the same Foundry resource; choose by the **shape of the result**.
  - Azure Language: call a specific analyzer method; structured result with fixed fields (labels, codes, scores, entity lists). Repeatable; fits pipelines, PII redaction before storage, values written to columns.
  - Deployed model: natural-language prompt; generated text that can vary between runs. Fits combining several tasks in one ad-hoc instruction.
- **Language client:** package `azure-ai-textanalytics`.
  - `TextAnalyticsClient(endpoint=<Foundry resource cognitiveservices.azure.com endpoint>, credential=AzureKeyCredential(key))`. For Entra ID pass a token credential such as `DefaultAzureCredential()`.
  - **No separate Language resource**, **no deployment name**, not the `/openai/v1/` path.

| Method                        | Returns                                                       |
| ----------------------------- | ------------------------------------------------------------- |
| `detect_language()`           | `primary_language.name`, `.iso6391_name`, `.confidence_score` |
| `analyze_sentiment()`         | `sentiment`, `confidence_scores`, `sentences`                 |
| `extract_key_phrases()`       | `key_phrases`                                                 |
| `recognize_entities()`        | `entities` (text, category, confidence)                       |
| `recognize_linked_entities()` | `entities` (name, URL, data source)                           |
| `recognize_pii_entities()`    | `entities` **and** `redacted_text`                            |
| `begin_analyze_actions()`     | Several analyses as one long-running operation                |

- **Reading results:** input is a list of documents; output is a list in the **same order**. A rejected document (empty string) appears in its position as a `DocumentError` with `is_error == True`; it is **not raised**, and the others succeed. Check `is_error` first.
  - `iso6391_name` (for example `fr`) is the code to use as a key; `name` is the English name.
  - `redacted_text` is the copy to **store**; `entities` holds the raw detected values, for inspection.
  - `warnings` lists non-fatal notices (for example truncated text).
- **Calling a deployed model for text analysis:** OpenAI library, `base_url="https://<resource>.openai.azure.com/openai/v1/"`, `api_key=key`, deployment name as `model`, `responses.create`.

| Endpoint                                          | Used by                                              |
| ------------------------------------------------- | ---------------------------------------------------- |
| `https://<resource>.openai.azure.com/openai/v1/`  | OpenAI library → models deployed in your resource    |
| `https://<resource>.cognitiveservices.azure.com/` | Foundry Tools SDKs (Language, Speech)                |
| `https://api.openai.com/v1/`                      | OpenAI's public service, never your Foundry resource |

- **Agent + Azure Language:** add the **Azure Language in Foundry Tools MCP server** as a tool in the agents playground, connected with the **Foundry resource name**. Exposes text analyzers (language detection, sentiment, NER, key phrases, summarization, PII detection and redaction). It works on **text only**: audio → Speech, scanned documents → Content Understanding, images → a vision model.
- **Spoken prompt to a multimodal model** (for example `gpt-4o-audio-preview`, Chat Completions):
  - Input: base64 audio in an **`input_audio`** content part (`data` + `format`).
  - Spoken output: `modalities=["text", "audio"]` **plus** `audio={"voice": ..., "format": ...}`.
  - Reply words: `message.audio.transcript` (not `message.content`); sound: `message.audio.data` (base64, decode to play).
  - Transcription models (`gpt-4o-transcribe`) only transcribe; an audio-capable chat model understands and answers in one call.
- **Speech SDK setup:** `azure-cognitiveservices-speech`; `SpeechConfig(subscription=key, endpoint=...)` is the only object with key and endpoint.

| `SpeechConfig` setting        | Direction      | Effect                                                               |
| ----------------------------- | -------------- | -------------------------------------------------------------------- |
| `speech_recognition_language` | Speech to text | Locale to transcribe; default `en-US`, so set it for other languages |
| `speech_synthesis_language`   | Text to speech | Output locale, using that locale's default voice                     |
| `speech_synthesis_voice_name` | Text to speech | One specific neural voice; overrides the synthesis language          |

- **Audio objects:** `AudioConfig` = recognizer **input** (`use_default_microphone=True` or `filename=` to **read** a file). `AudioOutputConfig` = synthesizer **output** (`use_default_speaker=True` or `filename=` to **write** a file). A recognizer with no audio config listens on the default microphone. `set_speech_synthesis_output_format()` sets the encoding; `AudioOutputConfig` sets the destination.
- **Recognition:**
  - `recognize_once_async()`: one utterance, stops at the first pause. Voice commands.
  - `start_continuous_recognition()`: event-driven, until stopped. Captions, long files, dictation.
  - Batch transcription (REST): async jobs over large stored archives.
  - Events: `recognizing` = partial hypotheses (display only); `recognized` = final phrase (append `evt.result.text`); wait for `session_stopped` / `canceled`, then `stop_continuous_recognition()`.

| `result.reason`                         | Meaning                                                          | Read                                 |
| --------------------------------------- | ---------------------------------------------------------------- | ------------------------------------ |
| `RecognizedSpeech`                      | Speech recognized                                                | `result.text`                        |
| `NoMatch`                               | Audio processed, no speech recognized (silence, noise)           | `no_match_details`                   |
| `Canceled` + `CancellationReason.Error` | Request failed, most often wrong/missing/rotated key or endpoint | `cancellation_details.error_details` |
| `RecognizingSpeech`                     | Intermediate hypothesis                                          | Partial text                         |
| `SynthesizingAudioCompleted`            | Text-to-speech success                                           | `result.audio_data`                  |

- **Synthesis:** `SpeechSynthesizer(speech_config, audio_config=AudioOutputConfig(...))`; `speak_text_async()` for plain text; `speak_ssml_async()` for SSML (`voice`, `prosody` for rate/pitch/volume, `break` for pauses). SSML sent to `speak_text_async()` is read out as plain text.
- **Which design?**
  - Speech SDK: one direction with fine control (custom voice, SSML, a locale).
  - Audio-capable chat model: short spoken question answered in one call.
  - **Voice Live** (Azure Speech): managed speech-to-speech API combining recognition, a generative model and synthesis, handling turn-taking and interruptions; `azure-ai-voicelive` or Voice mode for an agent in the portal. Fits real-time voice agents.
- **Traps:**
  - `filename=` reads in `AudioConfig`, writes in `AudioOutputConfig`.
  - `NoMatch` (nothing heard) vs `Canceled` + Error (request failed).
  - Building a transcript from `recognizing` repeats words.
  - Azure Language applies to transcripts, never directly to audio.

📖 Full lesson: [Text Analysis and Speech Apps in Microsoft Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-text-analysis-speech-apps-foundry/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

## 2.3 Implement AI solutions with computer vision and image-generation capabilities by using Foundry

- **Pick by direction:** image in, words out = **multimodal (vision-enabled) chat model** via `responses.create` with an `input_image` part. Words in, image out = **GPT-image** (GPT-Image-1, GPT-Image-1-Mini) or **FLUX** via `images.generate`; changing an existing picture = GPT-image via `images.edit`. Video out = **Sora** via async `/openai/v1/videos` jobs.
- An embedding model never describes or draws a picture.
- "Image input is not supported" error, while the same request without the image works = **text-only deployment**. Fix the model (deploy a vision-capable one), not the message.
- **Portal testing:** model (chat) playground → attach an image and ask about it. **Image playground** → type a prompt, pick size and count (uploading a photo to chat does not test image _creation_). Video playground for Sora. Playgrounds can show sample code.
- **Sending an image (Responses API):** one **user** message whose `content` is a list: `{"type": "input_text", "text": ...}` and `{"type": "input_image", "image_url": ...}`. Read `response.output_text`.
  - A URL inside `input_text` gives the model only characters. `input_file` is for documents such as PDFs. `output_*` types describe what comes back.
  - Chat Completions part types are `text` and `image_url`; in the Responses API `image_url` is only a **field** inside `input_image` (with optional `detail`).
  - Role and tone go in `instructions` or a system/developer message; the image goes in the user message.

| Image source    | Send                                        | When                                              |
| --------------- | ------------------------------------------- | ------------------------------------------------- |
| Public URL      | `"image_url": "https://..."`                | Anyone on the internet can read it                |
| Base64 data URL | `"image_url": "data:image/jpeg;base64,..."` | App holds the bytes (local, upload, private blob) |
| Uploaded file   | `"file_id": ...` (Files API)                | Upload once, reference by ID                      |

- **The service fetches URLs itself.** Private endpoints, VNets, `localhost`, `file:///` cannot be fetched, and granting the resource's managed identity storage access doesn't change that. Keep it private by sending bytes as a data URL or a `file_id`.
- Data URL shape: `data:` + MIME type + `;base64,` + base64 text (`base64.b64encode(data).decode("utf-8")`). Base64 changes transport, not image token cost.
- **`detail`:** `low` = downscaled image, small fixed token cost, coarse tasks (indoor or outdoor?). `high` = finer detail at more tokens and time (small text, gauges, tiny defects). `auto` (default) = model decides, so it is **not** a cost control.
  - Only higher detail adds visual information; prompt, sampling or output length cannot restore unseen pixels or reduce image tokens.
  - Second lever: a smaller vision-capable model for simple sorting.
- **Several images:** all images plus the instruction in **one request**, one `input_image` part per image (a part holds exactly one image). Separate calls can't "remember" each other unless context is passed.
- Formats: PNG, JPEG, WEBP, non-animated GIF. An **animated GIF is read as its first frame only**; extract the frames you need and send each as its own part. Real video analysis belongs to Content Understanding.
- **Structured output:** pass a **JSON schema** as the structured output format so the reply conforms. Only a schema fixes the shape; instructions and image settings change what the model notices.
- **`images.generate`:** `model`, `prompt`, `n`, `size`, `quality`, `output_format` (`png` or `jpeg`), `background` (transparent needs PNG), `partial_images` (streams previews; doesn't change the count).
  - GPT-image returns **base64 in `data[i].b64_json`**, no URLs, and doesn't accept `response_format`. Reading `data[0].url` fails. **Decode** before writing the file.
  - Model choice: GPT-Image-1-Mini for high-volume drafts and thumbnails; flagship GPT-image for brand-critical detail; FLUX as a third-party option. A cheap chat model that accepts images is not an image generator.
- **`images.edit`:** one or more real input images + prompt, optional **mask**. Use it whenever the result must contain the real content of an existing picture (your actual mascot), since `generate` only knows your words.
  - Mask = **PNG with alpha**, **fully transparent pixels = area that may change**, opaque pixels kept, **exactly the same dimensions** as the input. JPEG masks are rejected (no transparency).
- **Conversational image creation:** `responses.create(model=<chat deployment>, tools=[{"type": "image_generation"}])`. Output arrives as an **`image_generation_call`** item in `response.output`; its `result` holds the base64 image. Refine with `previous_response_id` so the service carries the previous image. Needs a GPT-image deployment as well as the chat deployment (configured separately; the how-to passes it in the `x-ms-oai-image-generation-deployment` header).
- Where output lives: `output_text` = text only; `data[i].b64_json` = images API; `image_generation_call.result` = Responses tool.
- **Sora video:** asynchronous job.
  1. `POST /openai/v1/videos` (deployment, prompt, size, duration) → `id` + status queued or in progress.
  2. Poll `GET /openai/v1/videos/{id}` until `completed` (or `failed`).
  3. `GET /openai/v1/videos/{id}/content` → MP4.
  - Python: `client.videos.create()` then the same poll and download.
  - **Image-to-video** (Sora 2): pass the still as `input_reference`; its resolution must **exactly match the requested video size**, which must be a supported landscape or portrait size. **Remix** modifies a completed clip by its video ID, not an image.
- **Content filtering:** a prompt that fails with a content-filter error and **no image**, while other prompts work = blocked by the safety system (quota, bad size or wrong deployment fail regardless of the prompt). Stricter blocking = a **custom content filter** with a lower severity threshold for that category, assigned to the deployment. **Prompt Shields** detect jailbreak and prompt-injection attempts; they don't change category thresholds.

📖 Full lesson: [Computer Vision and Image Generation in Microsoft Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-computer-vision-image-generation-foundry/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

## 2.4 Implement AI solutions for information extraction by using Foundry

- **Azure Content Understanding in Foundry Tools** turns documents, images, audio and video into markdown plus named **fields** as predictable JSON.
- **Analyzer** = reusable configuration: expected content type, processing options, models, optional **field schema**. Same settings and same JSON shape for every file. Prompting a chat model with a file is not a reusable configuration and can change structure between calls.
- **Fields match by meaning:** a field's name and description find the value whatever its label or position, so one well-described `PolicyNumber` covers "Policy ref", "Pol. no." or an unlabelled value.
- Analyzers are **prebuilt** (call by ID) or **custom** (derived from a base, with your fields).

| Group              | Examples                                                                  | Gives                                                            | Model deployments?                                                |
| ------------------ | ------------------------------------------------------------------------- | ---------------------------------------------------------------- | ----------------------------------------------------------------- |
| Content extraction | `prebuilt-read`, `prebuilt-layout`, `prebuilt-digitalParse`               | OCR text; + tables, sections, figures; digital parse without OCR | **No**                                                            |
| RAG (search)       | `prebuilt-documentSearch`, `-imageSearch`, `-audioSearch`, `-videoSearch` | Markdown + summary or description for search/RAG                 | Yes                                                               |
| Domain-specific    | `prebuilt-invoice`, `-receipt`, `-idDocument`, `-contract`, `-callCenter` | Ready-made field schema                                          | Yes                                                               |
| Utility            | `prebuilt-documentFields`, `prebuilt-documentFieldSchema`                 | Generic key-value pairs; a proposed schema                       | Yes                                                               |
| Base               | `prebuilt-document`, `-image`, `-audio`, `-video`                         | Parents for custom analyzers                                     | Yes, for fields, segmentation/classification, figure descriptions |

- **Choosing a prebuilt:**
  - `prebuilt-invoice` also covers utility bills, sales orders and purchase orders (dedicated `prebuilt-utilityBill`, `prebuilt-purchaseOrder` exist). Shop and restaurant receipts → `prebuilt-receipt`.
  - Passports, driver licences, national IDs, residency permits → `prebuilt-idDocument`. Agreements → `prebuilt-contract`.
  - Procurement document of unknown type → **`prebuilt-procurement`**, a **composed** analyzer that classifies and routes to the matching procurement analyzer. Similar composed prebuilts exist for US tax and US mortgage documents.
  - Utilities are not tuned schemas: `documentFields` returns generic keys (domain analyzers fall back to it); `documentFieldSchema` _proposes_ a schema to start a custom analyzer.
  - Search index or chat assistant → the matching `…Search` analyzer (`documentSearch` keeps headings and tables, describes figures, adds a summary).
  - Cheapest text or text + tables → `prebuilt-read` / `prebuilt-layout`.
- **No deployments needed:** `prebuilt-read` (printed and handwritten text, lines and words), `prebuilt-layout` (adds tables, sections, headings, figures; pick it for "tables but no generative cost"), `prebuilt-digitalParse` (born-digital files, no OCR). They work on a brand-new resource. Anything that _produces_ something not literally in the file (fields, summaries, figure descriptions, sentiment, topics) needs a chat completion deployment, usually plus embeddings.
- **Model deployments:**
  - **Resource-level defaults:** map model names to your deployments once (Foundry portal, Content Understanding Studio, or `PATCH /contentunderstanding/defaults`). Prebuilts use aliases such as `prebuilt-analyzer-completion` / `prebuilt-analyzer-embedding` resolved through this `modelDeployments` mapping. Deployments without a mapping → `prebuilt-invoice` fails.
  - **Per request:** a `modelDeployments` object in the analyze call overrides defaults for that call only (try a new deployment without touching production).
  - An analyzer's `models` property holds catalog **model names**, not deployment names.
- **Custom analyzer:** `baseAnalyzerId` must be one of **four**: `prebuilt-document` (documents, forms, scans, phone photos of paper, handwriting), `prebuilt-image` (images without meaningful text), `prebuilt-audio`, `prebuilt-video` (fields from what is shown and said). Plus a `fieldSchema`. You may GET any prebuilt's definition as a template, but the copy still declares one of the four as its base.
  - Choose by **content, not file extension**: a photo of a handwritten checklist derives from `prebuilt-document`.

| Method     | Produces                        | Supported for      | Example                                     |
| ---------- | ------------------------------- | ------------------ | ------------------------------------------- |
| `extract`  | Value exactly as in the content | **Documents only** | Policy number, tax ID                       |
| `classify` | One value from the `enum` list  | All content types  | Priority P1/P2/P3                           |
| `generate` | Free-form text from the content | All content types  | Summary; an order number a caller reads out |

- `extract` needs source-and-confidence estimation: `estimateFieldSourceAndConfidence: true` in the analyzer config, or `estimateSourceAndConfidence: true` on the field (field-level overrides).
- **Confidence and grounding:** with estimation on, each field value has `confidence` 0 to 1 and a **source** (page + bounding region). High → straight into the business system; low → human reviewer, who uses the source to check.

| Setting                            | Effect                                                                           |
| ---------------------------------- | -------------------------------------------------------------------------------- |
| `estimateFieldSourceAndConfidence` | Per field value: confidence + source location                                    |
| `enableLayout`                     | Positions of paragraphs, lines, words, tables, sections; no per-field confidence |
| `omitContent`                      | Drops markdown and layout, leaving only fields                                   |

- **Mixed files** (a mortgage pack with contract, statements and ID in one PDF): `enableSegment: true` splits into logical documents; `contentCategories` describes each category and can name an `analyzerId` to route its segments to. `segmentPerPage` splits strictly by page, cutting multi-page documents apart.
- **Images:** ready-made description → `prebuilt-imageSearch`. Your own fields from photos → custom analyzer on `prebuilt-image` with `classify`/`generate` fields (`prebuilt-image` is a base, not a finished analyzer). Photos or scans of documents → `prebuilt-documentSearch`, a domain analyzer, or a custom analyzer on `prebuilt-document`.
- **Audio and video:**

| Need                  | Analyzer                   | Result                                                      |
| --------------------- | -------------------------- | ----------------------------------------------------------- |
| Transcript + summary  | `prebuilt-audioSearch`     | WebVTT transcript, generic speakers (Speaker 1, 2), summary |
| Contact-centre calls  | `prebuilt-callCenter`      | Agent/Customer roles, summary, sentiment, topics            |
| Own fields from audio | Custom on `prebuilt-audio` | Transcript + classify/generate fields                       |
| Searchable video      | `prebuilt-videoSearch`     | Segments with descriptions, transcripts, key frames         |
| Own fields from video | Custom on `prebuilt-video` | Fields generated per segment                                |

- `transcriptPhrases` each carry `startTimeMs` / `endTimeMs` (line up subtitles). Prebuilt audio analyzers turn on `returnDetails`; a custom audio analyzer needs `returnDetails: true`. The content-level times only bound the whole recording. `cameraShotTimesMs` is video-only.
- Video: `prebuilt-videoSearch` segments by scene by default. In a custom video analyzer, `enableSegment: false` = one segment for the whole video; `enableSegment: true` + a `contentCategories` description = custom segments with fields per segment. A video analyzer supports **one** content category.
- Frame sampling ≈ one frame per second, resized to about 512 x 512, so sub-second or fine visual detail can be lost; audio is transcribed separately.
- **Python app:** package `azure-ai-contentunderstanding`.
  - `ContentUnderstandingClient(endpoint=<Foundry resource>, credential=AzureKeyCredential(key))`, or an Entra ID credential (identity needs **Cognitive Services User**).
  - `poller = client.begin_analyze(analyzer_id="prebuilt-receipt", inputs=[AnalysisInput(url=...)])`; `result = poller.result()`.
  - `result.contents` = one item per content or segment; `content.markdown` for chunking into a vector index; `content.fields` for schema values.
  - **REST is asynchronous:** `POST /contentunderstanding/analyzers/{analyzerId}:analyze` returns immediately with no fields and an **`Operation-Location`** header; GET that URL until `Succeeded`.
  - Try analyzers in the Foundry portal first (run on a sample, inspect fields and JSON).
- **Traps:**
  - Extract in an audio or video analyzer is invalid; use generate even for a literal spoken value.
  - RAG, layout and domain analyzers cannot be a `baseAnalyzerId`.
  - `enableLayout` gives positions, not field confidence.
  - Empty fields straight after POST = you didn't poll.

📖 Full lesson: [Information Extraction with Azure Content Understanding in Foundry (AI-901)](https://www.savemycert.com/revision/azure-ai-fundamentals/ai-901-content-understanding-information-extraction/?utm_source=github&utm_medium=readme&utm_campaign=ai-901-study-guide)

[← Back to the study guide](../README.md)
