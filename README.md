# awesome-ai

A curated, opinionated list of AI tools, skills, and resources. Tools change fast, so the methodology matters more than any single entry.

> **Thesis:** AI is a technology, a tool. If you use it to get better instead of to be replaced, that leverage compounds.

## Legend

| Tag | Meaning |
| --- | --- |
| **local** | Runs on your own hardware or self-hosted |
| **cloud** | Hosted service or runs on someone else's machine |
| **either** | Works locally or against a hosted model |
| **paid** | Commercial or has a paid tier |

## Contents

- [Customization](#customization)
- [Works with either](#works-with-either)
  - [Skills](#skills)
  - [Agents and workspaces](#agents-and-workspaces)
  - [Agent memory and web access](#agent-memory-and-web-access)
  - [Learning](#learning)
- [Local / self-hosted](#local--self-hosted)
  - [Model runners and platforms](#model-runners-and-platforms)
  - [ComfyUI and nodes](#comfyui-and-nodes)
  - [Speech to text](#speech-to-text)
  - [Text to speech and voice cloning](#text-to-speech-and-voice-cloning)
  - [Image and video](#image-and-video)
  - [Uncensored models](#uncensored-models)
- [Model access: subscriptions vs API](#model-access-subscriptions-vs-api)
- [Cloud / hosted](#cloud--hosted)
- [Research](#research)

---

## Customization

Make Claude, ChatGPT, Gemini and coding agents follow your preferences instead of correcting them every chat. Where to paste instructions in each tool, plus a copyable preference set and a starter `AGENTS.md`.

- [Customization guide](customization/README.md) - layers (global, memory, project, repo) and where each tool keeps them
- [Preferences](customization/preferences.md) - copy-paste instructions, short and full versions
- [AGENTS.md starter](customization/AGENTS.md) - instruction file for coding agents

---

## Works with either

Tools that run against a local model or a hosted one, depending on how you wire them.

### Skills

Personalized skills for coding agents.

- [hallmark](https://github.com/Nutlope/hallmark) - anti-AI-slop design skill
- [impeccable](https://github.com/pbakaus/impeccable) - design vocabulary for coding agents
- [ponytail](https://github.com/DietrichGebert/ponytail) - makes your agent think like the laziest senior dev in the room
- [i-have-adhd](https://github.com/ayghri/i-have-adhd) - stops the agent from burying the answer
- [asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill) - Simplified Technical English rules as a skill
- [claude-seo](https://github.com/AgriciDaniel/claude-seo) - SEO skill suite

### Agents and workspaces

- [Paperclip](https://github.com/paperclipai/paperclip) ([plugins list](https://github.com/gsxdsm/awesome-paperclip))
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)
- [OpenBot](https://github.com/nightly-labs/openbot) - local-first desktop workspace for AI teammates
- [Odysseus](https://github.com/odysseus-dev/odysseus) - self-hosted AI workspace
- [n8n](https://github.com/n8n-io/n8n) - workflow automation with AI built in
- [Scrapegraph-ai](https://github.com/VinciGit00/Scrapegraph-ai) - LLM-driven web scraping
- [OpenUI](https://github.com/wandb/openui) - describe a UI, get code

### Agent memory and web access

Giving agents better eyes and memory.

- [Hindsight](https://github.com/vectorize-io/hindsight) - agent memory
- [Agent-Reach](https://github.com/Panniantong/Agent-Reach) - lets agents read Reddit, YouTube, GitHub and more
- [oc](https://github.com/only-cli/oc) - turns websites into compact CLIs for agents
- [Defuddle](https://github.com/kepano/defuddle) - pulls the main content of any page as Markdown
- [Scrapling](https://github.com/D4Vinci/Scrapling) - web scraping framework

### Learning

- [DeepTutor](https://github.com/HKUDS/DeepTutor) - personalized AI tutoring

---

## Local / self-hosted

### Model runners and platforms

- [Ollama](https://ollama.com) - run LLMs locally
- [AnythingLLM](https://anythingllm.com) - local chat and RAG front end
- [Pinokio](https://pinokio.computer) - one-click installer and launcher for AI apps
- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) - node-based image, video and audio pipelines
- [stable-diffusion-nvidia-docker](https://github.com/NickLucche/stable-diffusion-nvidia-docker) - Stable Diffusion in Docker with NVIDIA GPUs
- [Stable Diffusion GUI guide (rentry)](https://rentry.co/elinas-sd)

### ComfyUI and nodes

Node pack list from [smthemex](https://github.com/smthemex), grouped by what they do.

**Speech and audio**

- [ComfyUI_ParlerTTS](https://github.com/smthemex/ComfyUI_ParlerTTS)
- [ComfyUI_StableAudio_Open](https://github.com/smthemex/ComfyUI_StableAudio_Open)
- [ComfyUI_FoleyCrafter](https://github.com/smthemex/ComfyUI_FoleyCrafter)
- [ComfyUI_MooER](https://github.com/smthemex/ComfyUI_MooER)
- [ComfyUI-XTTS](https://github.com/AIFSH/ComfyUI-XTTS)
- [Comfy-RVC](https://github.com/SayanoAI/Comfy-RVC) - voice cloning

**Talking video and animation**

- [ComfyUI_EchoMimic](https://github.com/smthemex/ComfyUI_EchoMimic)
- [ComfyUI_FollowYourEmoji](https://github.com/smthemex/ComfyUI_FollowYourEmoji)
- [ComfyUI_ID_Animator](https://github.com/smthemex/ComfyUI_ID_Animator)
- [ComfyUI_Streamv2v_Plus](https://github.com/smthemex/ComfyUI_Streamv2v_Plus)

**Image generation and editing**

- [ComfyUI_HiDiffusion_Pro](https://github.com/smthemex/ComfyUI_HiDiffusion_Pro)
- [ComfyUI_StoryDiffusion](https://github.com/smthemex/ComfyUI_StoryDiffusion)
- [ComfyUI_Pops](https://github.com/smthemex/ComfyUI_Pops)
- [ComfyUI_CustomNet](https://github.com/smthemex/ComfyUI_CustomNet)
- [ComfyUI_MS_Diffusion](https://github.com/smthemex/ComfyUI_MS_Diffusion)
- [ComfyUI_AnyDoor](https://github.com/smthemex/ComfyUI_AnyDoor)
- [ComfyUI_Stable_Makeup](https://github.com/smthemex/ComfyUI_Stable_Makeup)
- [ComfyUI_Diffree](https://github.com/smthemex/ComfyUI_Diffree)
- [ComfyUI_PBR_Maker](https://github.com/smthemex/ComfyUI_PBR_Maker)
- [ComfyUI_Pic2Story](https://github.com/smthemex/ComfyUI_Pic2Story)

**LLMs and tooling**

- [ComfyUI_Llama3_8B](https://github.com/smthemex/ComfyUI_Llama3_8B)
- [ComfyUI_ChatGLM_API](https://github.com/smthemex/ComfyUI_ChatGLM_API) - GLM4
- [ComfyUI_Pipeline_Tool](https://github.com/smthemex/ComfyUI_Pipeline_Tool)

### Speech to text

- [Vibe](https://github.com/thewh1teagle/vibe) - local transcription ([listing](https://alternativeto.net/software/vibe-transcribe/about/))
- [Whisper](https://openai.com/index/whisper/) - local transcription and subtitles
- [Whishper](https://whishper.net) - local-first transcription and subtitling suite with a web UI
  - [Whisper WebUI write-up](https://noted.lol/whisper-webui/)
  - [generate-subtitles](https://github.com/mayeaux/generate-subtitles)

### Text to speech and voice cloning

- [F5-TTS](https://github.com/SWivid/F5-TTS) - text to speech
- [OpenVoice](https://github.com/myshell-ai/OpenVoice) - voice cloning
- [ParlerTTS](https://github.com/smthemex/ComfyUI_ParlerTTS) - via ComfyUI
- [XTTS](https://github.com/AIFSH/ComfyUI-XTTS) - via ComfyUI
- [RVC](https://github.com/SayanoAI/Comfy-RVC) - voice conversion via ComfyUI
- [Podly](https://github.com/podly-pure-podcasts/podly_pure_podcasts) - ad-block for podcasts

### Image and video

- [PhotoPrism](https://github.com/photoprism/photoprism) - AI-powered self-hosted photos
- [PiGallery](https://github.com/vladmandic/pigallery) - photo gallery with AI tagging
- [Wav2Lip](https://github.com/Rudrabha/Wav2Lip) - lip sync, animates a mouth to match audio
- [EchoMimic (ComfyUI)](https://github.com/smthemex/ComfyUI_EchoMimic) - speech to talking video
- [Upscayl](https://github.com/upscayl/upscayl) - free upscaling
- [SDT](https://github.com/dailenson/SDT) - handwriting generation
- [Topaz Labs](https://www.topazlabs.com/) **(paid)** - Video AI, Photo AI, Gigapixel ([free Gigapixel alternative](https://alternativeto.net/software/upscayl/about/))

### Uncensored models

For local use. Check licenses and use responsibly.

- [grimjim on Hugging Face](https://huggingface.co/grimjim) - modified model releases
- [UGI Leaderboard](https://huggingface.co/spaces/beepbeepbruh/UGI-Leaderboard) - uncensored general intelligence rankings
- [Jailbroken Llama 3.1 8B Instruct](https://www.reddit.com/r/LocalLLaMA/comments/1ec6apr/jailbroken_llama318binstruct/) - r/LocalLLaMA thread
- [Uncensored AI models](https://www.reddit.com/r/ollama/comments/1ij7nuo/uncensored_ai_models/) - r/ollama thread

---

## Model access: subscriptions vs API

The most common confusion. There are two separate ways to pay for the same model, and they do not overlap.

| | **Subscription (chat plan)** | **API access (pay per use)** |
| --- | --- | --- |
| Who it's for | People using the vendor's own app | Scripts, agents, IDEs, anything you wire up yourself |
| How you pay | Flat monthly fee with usage caps | Prepaid credits or a bill based on tokens used |
| How you authenticate | Log in to the vendor's app | API key from the vendor's developer console |
| Works in third-party tools | Usually not | Yes, that's the point |
| Cost shape | Predictable, capped | Unpredictable, scales with usage |

**Rules of thumb**

1. A chat subscription does not include API access. Anthropic states this outright for Claude Pro and Max, and the other big vendors follow the same pattern (ChatGPT vs the OpenAI API, the Gemini app vs a Google AI Studio key). Two products, two bills.
2. Some vendor-made tools can use your subscription instead of an API key. Claude Code can log in with a Pro or Max plan. Watch for a stray API key environment variable: if `ANTHROPIC_API_KEY` is set, Claude Code uses it and bills the API instead of your plan.
3. Anything that asks you for an "API key" (most third-party IDEs, agent harnesses, n8n, AnythingLLM) wants pay-per-use access, not a subscription login.
4. Local models via Ollama cost nothing per token. You pay in hardware and electricity.
5. Prices and limits move constantly. This list links to the pricing pages and leaves numbers out on purpose.

### Direct from the model maker

Create an account in the developer console, add credits or a card, generate a key.

| Provider | API console | Notes |
| --- | --- | --- |
| Anthropic (Claude) | [console.anthropic.com](https://console.anthropic.com) | Billed separately from Claude Pro and Max |
| OpenAI | [platform.openai.com](https://platform.openai.com) | Billed separately from ChatGPT plans |
| Google (Gemini) | [aistudio.google.com](https://aistudio.google.com) | Free tier with rate limits, paid tier through Google Cloud billing |
| DeepSeek | [platform.deepseek.com](https://platform.deepseek.com) | Cheap per-token pricing, OpenAI-compatible API |
| Z.ai (GLM) | [z.ai](https://z.ai) | GLM models, popular for coding agents |
| Mistral | [console.mistral.ai](https://console.mistral.ai) | Open-weight and hosted models |
| Groq | [groq.com](https://groq.com) | Fast inference of open models |

### Gateways and aggregators

One key, many models. Useful when you want to swap models without opening ten accounts.

- [OpenRouter](https://openrouter.ai) - one OpenAI-compatible API in front of hundreds of models, billed from a single credit balance. Supports bring-your-own-key (BYOK) if you would rather pay the providers directly and use OpenRouter for routing and analytics. Has a free tier of models with tight rate limits.
- [Ollama Cloud](https://ollama.com/pricing) - same Ollama CLI and API, but the model runs on Ollama's hardware instead of yours. Local use stays free and unlimited. Cloud plans bill per token with a monthly pool of usage credits.

### Which one do I want?

| Situation | Use |
| --- | --- |
| Chatting, writing, research in the vendor's app | Subscription |
| Vendor's own coding tool (Claude Code, Codex, Gemini CLI) | Subscription or API key, depending on the tool |
| Third-party IDE or agent that asks for a key | API key |
| Trying many models, swapping often | OpenRouter |
| Private data, no per-token bill, enough GPU | Local with Ollama |
| Big open model, no GPU | Ollama Cloud or a hosted open-model provider |

---

## Cloud / hosted

- [HeyGen](https://www.heygen.com/pricing) **(paid)** - avatar and talking-video generation
- [Eightify](https://eightify.app) - YouTube video summaries
- [FacePoke](https://facepoke.org/playground) - face manipulation and animation playground
- [SadTalker beta (Colab)](https://colab.research.google.com/drive/1dktxnkwIKrH3rdWxHIEqFdcjWM3ayjwJ#scrollTo=Dcfd75QixqJJ) - speech to talking video
- [SadTalker alternatives](https://www.reddit.com/r/OpenAI/comments/15twbgo/sadtalker_alternatives/) - r/OpenAI thread

---

## Research

- [Awesome-Jailbreak-on-LLMs](https://github.com/yueliu1999/Awesome-Jailbreak-on-LLMs) - jailbreak research paper and method index
- [JailbreakingLLMs (PAIR)](https://github.com/patrickrchao/JailbreakingLLMs) - automated jailbreak research code

---

*Likely already outdated. PRs welcome.*
