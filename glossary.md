# AI-901 Glossary

119 AI-901 terms and services, each in one plain-English sentence.

[A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [Z](#z)

## A

- **Abstractive summarization**: A summary written in new sentences that paraphrase the source.
- **Accountability**: The principle that people and organizations answer for an AI system and humans remain the final authority.
- **Agentic AI**: AI that pursues a goal over several steps, calling tools and taking actions in other systems.
- **Agents playground**: The Foundry portal page for editing and testing an agent, with tracing and evaluation.
- **Analyzer**: A reusable Content Understanding configuration of content type, settings, models and optional field schema.
- **Attention**: The mechanism that weighs how strongly each token is influenced by every other token.
- **AudioConfig**: The Speech SDK object that sets a recognizer's audio input source.
- **AudioOutputConfig**: The Speech SDK object that sets a synthesizer's audio destination.
- **Azure Content Understanding in Foundry Tools**: The service that turns documents, images, audio and video into markdown and named fields.
- **Azure Language in Foundry Tools**: The service of prebuilt text analyzers such as sentiment, NER, key phrases and PII detection.
- **Azure Speech in Foundry Tools**: The service for speech recognition, speech synthesis and translation.

## B

- **b64_json**: The images API field holding a generated image as base64.
- **Base analyzer**: One of `prebuilt-document`, `prebuilt-image`, `prebuilt-audio` or `prebuilt-video`, the only valid parents of a custom analyzer.
- **Base64 data URL**: An inline image string of the form `data:<mime>;base64,<data>`.
- **Batch deployment**: Asynchronous processing of a file of requests with a 24-hour target at a discount.

## C

- **Classify method**: A field method that returns one value from a fixed `enum` list.
- **Code interpreter**: An agent tool that writes and runs Python in an isolated sandbox.
- **Completion**: The text a generative model produces in response to a prompt.
- **Composed analyzer**: A prebuilt, such as `prebuilt-procurement`, that classifies each document and routes it to a matching analyzer.
- **Confidence threshold**: A score below which a system stops acting automatically and hands the case to a person.
- **contentCategories**: Analyzer settings that classify segments of a file and can route each category to its own analyzer.
- **Context window**: The maximum number of tokens one request can hold, shared by input, output and reasoning tokens.
- **Continuous recognition**: Speech recognition that keeps listening and raises events until stopped.
- **Conversation**: A service-side object that stores the items of each turn so calls can share history.
- **Cosine similarity**: A measure of how closely two embedding vectors point in the same direction.
- **Custom content filter**: A content filter with adjusted severity thresholds, assigned to a deployment.
- **Custom speech**: Adapting speech recognition to specialist vocabulary or difficult audio.
- **Custom voice**: A limited-access feature that trains a private synthetic voice from a voice talent's recordings.

## D

- **Data Zone deployment**: A deployment that keeps processing within the US, EU or Asia-Pacific data zone.
- **De-identification**: Masking, removing or replacing identifiers such as names and card numbers before data is used.
- **DefaultAzureCredential**: An `azure-identity` credential that supplies a Microsoft Entra ID token from the signed-in identity.
- **Deployment**: A named instance of a catalog model in a Foundry resource; code passes its name as the model.
- **detail**: An `input_image` setting (low, high, auto) that trades visual precision for tokens and cost.
- **Developer deployment**: A low-cost, no-SLA deployment for evaluating a fine-tuned model, deleted after 24 hours.
- **DocumentError**: A Language SDK result marking one rejected document, with `is_error` set to true.

## E

- **Embedding**: A fixed-length vector of floating-point numbers representing meaning, so similar texts sit close together.
- **Entity linking**: Linking a well-known entity to its knowledge-base entry to disambiguate it.
- **estimateFieldSourceAndConfidence**: An analyzer setting that adds a confidence score and source location to each field value.
- **Extract method**: A field method that returns a value verbatim; supported for documents only.
- **Extractive summarization**: A summary made of source sentences copied word for word.

## F

- **Fairness**: The principle that people in similar circumstances get similar outcomes and similar quality of service from an AI system.
- **Few-shot prompt**: A prompt that includes several worked examples to demonstrate the expected output.
- **Field extraction**: Returning named values from content, as opposed to all of its text.
- **Field schema**: The list of named fields, with types, descriptions and methods, that an analyzer returns.
- **File search**: An agent tool that retrieves answers from documents uploaded to the agent.
- **Fine-tuning**: Training a customized model on a dataset before it is deployed.
- **Foundry Agent Service**: The Foundry service in which agents are built, tested and run.
- **Foundry SDK**: The `azure-ai-projects` Python package, whose `AIProjectClient` connects to a Foundry project.
- **Foundry User**: The least-privilege role for developers using a Foundry resource or project, formerly Azure AI User.
- **Function tool**: An agent tool whose code runs in the client application, not in Foundry.
- **function_call_output**: The item an app sends back with a function's result and the matching `call_id`.

## G

- **Generate method**: A field method that writes a free-form value from any content type.
- **Global explanation**: Which features drive a model's predictions overall.
- **Global Standard**: The pay-per-token deployment type that may process requests in any region with the model; Microsoft's recommended default.
- **GPT-image**: Microsoft Foundry's image generation and editing model series.
- **Grounding**: Supplying trusted data in a prompt and constraining the model to answer from it.
- **Guardrails**: The Foundry portal's name for content filters that detect and block harmful input and output.

## H

- **Hosted agent**: An agent whose own code runs in a container that Foundry hosts.

## I

- **image_generation tool**: A Responses API tool that lets a chat model create images across turns.
- **Inclusiveness**: The principle that nobody is excluded from using or benefiting from an AI system.
- **input_audio**: A content part that carries base64-encoded audio to an audio-capable chat model.
- **input_image**: A Responses API content part that carries one image by URL, data URL or file ID.
- **input_reference**: The still image passed to Sora 2 as the starting frame of a clip.
- **Interpretability**: Human-understandable explanation of a model's behaviour, treated by Microsoft as part of transparency.

## K

- **Key phrase extraction**: Returning the main concepts of a text as a list of short phrases.

## L

- **Local explanation**: Which features drove one particular prediction.

## M

- **Managed compute**: Hosting a model on dedicated Foundry-managed VMs billed hourly per accelerator.
- **Mask (image edit)**: A PNG whose fully transparent pixels mark the area an image-generation model may change.
- **Max output tokens**: The cap on how many tokens one response may generate.
- **MCP server**: A Model Context Protocol endpoint that exposes tools an agent can call.
- **Model card**: A catalog page describing a model's capabilities, inputs, outputs, limits and benchmarks.
- **Model catalog**: The Microsoft Foundry hub for discovering, comparing and deploying models.
- **Model playground**: The Foundry portal page for testing a deployment, comparing up to three models and getting sample code.
- **modelDeployments**: The mapping from model names to your Foundry deployments, set as defaults or per request.

## N

- **Named entity recognition (NER)**: Finding entities in text and assigning each a category such as Person or Location.

## O

- **Object detection**: Finding each object in an image with its class and bounding box.
- **OCR**: Optical character recognition, reading printed or handwritten text from an image.
- **Operation-Location**: The REST response header an app polls until a Content Understanding analysis succeeds.
- **Opinion mining**: Aspect-based sentiment that gives each target in a text its own sentiment.

## P

- **PII detection**: Finding personally identifiable information in text and optionally returning a redacted copy.
- **Positional encoding**: Information added to each token's vector that records its position, so word order counts.
- **previous_response_id**: A Responses API argument that chains a call to an earlier stored response.
- **Privacy and security**: The principle that an AI system protects the data it uses and cannot be made to reveal private details.
- **Project endpoint**: The URL that identifies a Foundry resource and project for the Foundry SDK.
- **Prompt**: The input text sent to a generative model.
- **Prompt agent**: A Foundry agent defined by a model deployment, instructions and optional tools, versioned in the project.
- **Prompt Shields**: Detection of jailbreak and prompt-injection attempts.
- **Provisioned throughput unit (PTU)**: The unit in which reserved model throughput is bought.
- **Proxy feature**: An input, such as postcode, that correlates with a sensitive attribute and lets a model rebuild a biased pattern.

## R

- **Reasoning model**: A model that works through a problem before answering, trading latency and cost for multi-step accuracy.
- **Reasoning tokens**: Hidden tokens a reasoning model generates while thinking, billed as output and counted in the context window.
- **Recency bias**: The tendency for information at the end of a prompt to influence output more than information at the start.
- **Red teaming**: Testing an AI app with deliberately hostile prompts before launch to find where it misbehaves.
- **redacted_text**: The PII result field holding the document with personal details masked.
- **Reliability and safety**: The principle that an AI system performs as designed, handles unexpected input safely and avoids causing harm.
- **Responses API**: The API whose `responses.create` call sends input to a model or agent and returns its output.
- **Responsible AI**: Designing, building and running AI so it is fair, reliable and safe, private and secure, inclusive, transparent and accountable.
- **ResultReason**: The enum on a Speech result that reports whether it succeeded, heard nothing or was canceled.

## S

- **Semantic segmentation**: Assigning a class to every pixel of an image.
- **Small language model (SLM)**: A compact model, such as Phi, suited to on-device, offline or low-cost scenarios.
- **Sora**: A video generation model used through asynchronous create, poll and download jobs.
- **Speaker diarization**: Labelling each part of a transcript with the speaker who said it.
- **SpeechConfig**: The Speech SDK object holding the key, endpoint and language or voice settings.
- **SSML**: Speech Synthesis Markup Language, XML that controls pronunciation, rate, pitch, volume and pauses.
- **Structured output**: A request option that makes a model's reply conform to a JSON schema.
- **System message**: The standing instructions sent with every request that set an assistant's role, tone, scope and format.

## T

- **Temperature**: A 0 to 2 parameter controlling how varied a model's output is.
- **TextAnalyticsClient**: The `azure-ai-textanalytics` client that calls Azure Language analyzers.
- **Token**: A word, sub-word or punctuation unit that a model reads and writes, mapped to an integer ID.
- **Tokenizer**: The component that splits text into tokens and assigns their IDs.
- **Tokens per minute (TPM)**: The throughput allocation of a deployment; exceeding it returns 429 rate-limit errors.
- **Top P**: Nucleus sampling, which limits choices to the smallest set of tokens whose probabilities reach the chosen value.
- **Tracing**: A record of each agent response showing which tools were called with what input and output.
- **Transformer**: The neural network architecture behind modern language models, built on attention.
- **Transparency**: The principle that people understand that AI is involved, how it works and where it falls short.
- **Transparency note**: A Microsoft document describing an AI service's intended uses, data and known limitations.

## U

- **User prompt**: The request a person makes in the current turn.

## V

- **Voice Live**: A managed speech-to-speech API for real-time voice agents.

## Z

- **Zero-shot prompt**: A prompt with instructions only and no examples.

[← Back to the study guide](README.md)
