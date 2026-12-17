# micahstools

Every free AI tool from my reels, in one place. Free to use, no sign-up from me.

Each tool has a link, its license, its GitHub stars and the catch, if there is one. Star counts are rounded and were checked on **Dec 15, 2026**. They change all the time.

**Jump to:**
[Make Claude Code cheaper](#make-claude-code-cheaper) ·
[Free AI models & free usage](#free-ai-models--free-usage) ·
[Run AI on your own computer](#run-ai-on-your-own-computer) ·
[Free Claude skills & plugins](#free-claude-skills--plugins) ·
[Make videos & animations with Claude](#make-videos--animations-with-claude) ·
[Build a second brain in Obsidian](#build-a-second-brain-in-obsidian) ·
[Free apps that replace paid ones](#free-apps-that-replace-paid-ones) ·
[Other free AI tools](#other-free-ai-tools)

---

## Make Claude Code cheaper

- **Ponytail**: makes Claude code like a lazy senior developer, so it writes only the smallest thing that works and you stop paying for code you never needed.
  [github.com/DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) · MIT · 213K★
  *Catch:* the "half the code, 45% fewer tokens" numbers come from the author's own benchmark (39 tasks).

- **OmniRoute**: lines up the free plans of dozens of AI companies behind one link on your computer, so Claude Code keeps going when one plan runs out. It also shrinks your prompts so each plan lasts longer.
  [github.com/cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) · MIT · 94K★
  *Catch:* the answers come from other companies' free models (Gemini Flash, GLM, Llama and so on), not Claude. The "billion free tokens" headline adds up every offer. Counted once each, it's more like 135M a month. You sign up for each free plan yourself.

- **TokenEconomizer**: a plugin from Microsoft Research and UC Berkeley that learns from your past sessions and stops loading tools your agent never uses. In Microsoft's tests it cut costs by 18 to 31%.
  [github.com/microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) · MIT · 9.2K★
  *Catch:* the "micro-skills" part is off until you turn it on, and how much you save depends on your project.

## Free AI models & free usage

- **NVIDIA Nemotron in OpenCode**: NVIDIA's big open coding model is free to use right now. Grab a free key from NVIDIA and pick Nemotron inside OpenCode, a free app that works a lot like Claude Code.
  [build.nvidia.com (Nemotron 3 Ultra)](https://build.nvidia.com/nvidia/nemotron-3-ultra-550b-a55b) · OpenCode: [github.com/anomalyco/opencode](https://github.com/anomalyco/opencode) (MIT · 233K★) · also free on [OpenRouter](https://openrouter.ai/nvidia/nemotron-3-ultra-550b-a55b:free)
  *Catch:* the free plan has limits, and NVIDIA can see what you send, so keep private code out of it. It's not as strong as Claude. It came out in June 2026, so it isn't new, just free right now.

- **Awesome Free LLM APIs**: a list of every AI company handing out free API keys, how much you get each day and which models you can use. You paste a key into your coding tool and start building.
  [github.com/mnfst/awesome-free-llm-apis](https://github.com/mnfst/awesome-free-llm-apis) · CC0 · 15K★
  *Catch:* free plans change all the time, and some providers keep what you send them, so don't paste private code.

- **Kaggle free GPUs**: Google's Kaggle lends you two NVIDIA graphics cards (T4, 16 GB each) in an online notebook, with no credit card. That's enough to try open AI models your laptop can't run.
  [kaggle.com/code](https://www.kaggle.com/code) · [notebook docs](https://www.kaggle.com/docs/notebooks)
  *Catch:* you get about 30 GPU hours a week and up to 12 hours a session, and you have to verify your phone first. It's good for trying models, not for running a coding agent all day.

- **Claude for Open Source**: Anthropic gives open-source developers who qualify 6 months of Claude Ultra for free.
  [claude.com/open-source-max](https://claude.com/open-source-max)
  *Catch:* most people won't qualify. You need something like 100+ merged pull requests into other people's repos in the last year, or a project lots of others depend on. Your GitHub account must be 2+ years old, and only up to 10,000 people get it.

## Run AI on your own computer

- **Qwen 4 (with Unsloth or Ollama)**: Alibaba's free model runs on a normal laptop and keeps working with the Wi-Fi off. Use Unsloth's free desktop app to run it, or Ollama to use it inside Claude Code.
  [Qwen 4 on Hugging Face](https://huggingface.co/Qwen/Qwen4-35B-A3B) (Apache-2.0) · Unsloth: [github.com/unslothai/unsloth](https://github.com/unslothai/unsloth) (Apache-2.0 · 84K★, [desktop app](https://unsloth.ai/docs/desktop)) · Ollama: [github.com/ollama/ollama](https://github.com/ollama/ollama) (MIT · 190K★)
  *Catch:* the small version needs about 18 GB of RAM in Unsloth. The Ollama version for Claude Code needs about 36 GB.

- **colibri**: runs a giant 744-billion-parameter model on one gaming PC by splitting it between your graphics card, your RAM and your SSD.
  [github.com/JustVugg/colibri](https://github.com/JustVugg/colibri) · Apache-2.0 · 56K★
  *Catch:* it's slow (about a word a second) and the big model needs around 430 GB of free disk.

- **LookAtMyQuant**: a shrunk copy of Qwen4-35B that runs in 3.5 GB of memory and scores close to the full model.
  [github.com/ShinMegamiBoson/lookatmyquant](https://github.com/ShinMegamiBoson/lookatmyquant) · MIT · 1.2K★
  *Catch:* it's slower (about 10 tokens a second), needs about 20 GB of disk, and wants an Apple Silicon Mac or an NVIDIA PC.

- **Magnitude**: runs models that are too big for your laptop by keeping the busy parts in memory and streaming the rest off your SSD. One click plugs it into Claude Code, on Mac, Windows or Linux.
  [github.com/magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) · Apache-2.0 · 20K★

- **OpenSet**: runs a 27B model on an old PC with 8 GB of RAM and no graphics card, and gives you your own private chat page.
  [github.com/opensetlabs/openset-llm](https://github.com/opensetlabs/openset-llm) · MIT · 3K★
  *Catch:* Linux only, or Windows with WSL2.

- **llm.asm**: boots a 35B AI straight off a USB stick with no operating system at all, written by hand in assembly.
  [github.com/alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) · MIT · 8.4K★
  *Catch:* it's a tinkerer's project. You need an RTX 30-series card and a spare machine, and the speed numbers are the author's own.

## Free Claude skills & plugins

- **Pro words** (mine): you type a lazy prompt like "make the streets nicer", and it rewrites it into the exact words a pro would use (wider road, sidewalks, a street lamp every 10 m) before Claude starts, and shows you the words it swapped.
  [skills/pro-words](skills/pro-words/SKILL.md) · MIT · install: copy the folder to `~/.claude/skills/pro-words/`
  *Catch:* it's a skill, so Claude decides when to use it. Type `/pro-words` to force it.

- **Ruflo**: a free add-on that gives Claude Code a team of 98 helper agents with a "queen" that splits up the work, shared memory between sessions, and easy jobs sent to cheaper models.
  [github.com/ruvnet/ruflo](https://github.com/ruvnet/ruflo) · MIT · 84K★
  *Catch:* setup is a terminal command (`npx ruflo@latest init`), and running many agents at once still uses your Claude plan.

- **Humanizer**: knows 26 habits that give AI writing away and rewrites them, so your text sounds like you. It's one text file, so it works in ChatGPT too.
  [github.com/blader/humanizer](https://github.com/blader/humanizer) · MIT · 81K★
  *Catch:* it can add details that weren't in your draft, so check the facts before you post.

- **reanimate**: show Claude a video, GIF or website and it rebuilds the animation in your own project's code, then keeps fixing it until it moves the same.
  [github.com/NiazMorshed2007/reanimate](https://github.com/NiazMorshed2007/reanimate) · MIT · 3.9K★

- **Roast Room**: a board of AI advisors, built from the public talks and letters of famous founders and investors, argues about your business idea inside Claude Code.
  [github.com/nateherkai/roast-room](https://github.com/nateherkai/roast-room) · MIT · 2.5K★
  *Catch:* they're simulations, not the real people, and a full session uses a real chunk of your Claude plan.

- **YouTube agent skill**: 11 skills that help Claude write your hooks and scripts, check your title and thumbnail together, and tell you what to cut.
  [github.com/Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) · MIT · 10K★
  *Catch:* it won't post anything. You still hit upload.

- **Instagram agent skill**: turns your ideas into reel scripts with scored hooks, and writes the caption.
  [github.com/Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) · MIT · 13K★

- **Last 30 Days**: scans Reddit, X and YouTube and tells you what people in your niche actually care about right now.
  [github.com/mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) · MIT · 85K★

- **Sculta**: a tiny 3D modeling engine Claude drives for you, so one sentence gets you a 3D model for a website (GLB) or a 3D printer (STL), with no Blender.
  [github.com/wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) · GPL-3.0 · 27K★
  *Catch:* the speed numbers are the author's own benchmarks, and it doesn't do animation or sculpting.

- **Gridfinity Workshop**: send one photo of your tools and Claude designs a 3D-printable drawer insert that fits every one of them.
  [github.com/aaldrich29/gridfinity-workshop](https://github.com/aaldrich29/gridfinity-workshop) · MIT · 52★
  *Catch:* you need a 3D printer, and it's a small, young project.

- **fli**: lets Claude Code check every day in a date range on Google Flights and tell you the cheapest days to fly.
  [github.com/punitarani/fli](https://github.com/punitarani/fli) · MIT · 3.6K★
  *Catch:* it's not an official Google tool, so searches can sometimes come back empty. It finds flights, and you book them yourself.

- **Travel Hacking Toolkit**: ask in plain words and it finds business-class seats you can book with credit card points, across 25+ airline programs.
  [github.com/borski/travel-hacking-toolkit](https://github.com/borski/travel-hacking-toolkit) · MIT · 1.1K★
  *Catch:* searches more than 60 days out need a paid Seats.aero account, and Claude Code itself needs a paid Claude plan.

- **AutoInternshipClaude**: finds open internships, fits your resume to each one and fills in the forms, then stops so you can check it and press Submit yourself.
  [github.com/pqthangv/AutoInternshipClaude](https://github.com/pqthangv/AutoInternshipClaude) · MIT · 405★
  *Catch:* it needs a paid Claude plan (Pro or higher), and some job sites don't allow automated tools, so read each form first.

## Make videos & animations with Claude

- **HyperFrames**: HeyGen's open-source tool for making motion graphics and edited videos from code, so you can just describe the edit to Claude.
  [github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · Apache-2.0 · 105K★

- **Remotion**: make videos with code (React), which Claude is very good at writing.
  [github.com/remotion-dev/remotion](https://github.com/remotion-dev/remotion) · Remotion License · 80K★
  *Catch:* free for individuals, non-profits and companies with up to 3 people. Bigger companies need a paid license.

- **FFmpeg**: the free tool behind almost every video app. Claude uses it to cut, join and convert your clips.
  [ffmpeg.org](https://ffmpeg.org) · LGPL/GPL

- **Whisper**: OpenAI's free speech-to-text, so you get captions from your own voice.
  [github.com/openai/whisper](https://github.com/openai/whisper) · MIT · 115K★

- **yt-dlp**: downloads videos so you can study reference clips.
  [github.com/yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) · Unlicense · 216K★
  *Catch:* only download what you're allowed to use.

- **comfyui-mcp + ComfyUI + Wan 2.2**: you write a little story and Claude splits it into scenes, renders each clip with Alibaba's free video model and joins them into one film.
  [github.com/artokun/comfyui-mcp](https://github.com/artokun/comfyui-mcp) (MIT · 1K★) · [ComfyUI](https://github.com/Comfy-Org/ComfyUI) (GPL-3.0 · 151K★) · [Wan 2.2](https://github.com/Wan-Video/Wan2.2) (Apache-2.0 · 20K★)
  *Catch:* you need a strong graphics card (about 24 GB of video memory, like an RTX 4090), or you rent one by the hour.

- **WanGP**: a free AI studio on your own PC that puts the big open video models in one app, plus images, music, voices and 3D.
  [github.com/deepbeepmeep/WanGP](https://github.com/deepbeepmeep/WanGP) · WanGP Community License · 13K★
  *Catch:* needs an NVIDIA or AMD graphics card on Windows or Linux (4 GB of video memory and up). You can sell what you make, but not WanGP itself.

- **MCP for Blender**: Claude builds 3D scenes in Blender and animates them for you.
  [github.com/ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) · GPL-3.0 · 39K★

- **Lemo-Opuscar**: 99 film styles, and Claude makes the whole film in code.
  [github.com/lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) · own license · 30K★
  *Catch:* it has its own license, so read it before using it for paid work.

- **video-shotcraft**: pick any camera shot from its gallery by name and Claude builds it.
  [github.com/Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) · Apache-2.0 · 27K★

- **Manim**: clean, math-style animations, the kind you see on 3Blue1Brown.
  [github.com/ManimCommunity/manim](https://github.com/ManimCommunity/manim) (community version · MIT · 44K★) · [3b1b/manim](https://github.com/3b1b/manim) (original · MIT · 98K★)

- **pixelfx**: 244 pixel art effects you can drop into your videos.
  [github.com/patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) · MIT · 13K★

- **librosa**: finds the beat in your music so your cuts land on it.
  [github.com/librosa/librosa](https://github.com/librosa/librosa) · ISC · 10K★

- **react-three-rapier**: real physics for 3D scenes, so things fall, crash and bounce.
  [github.com/pmndrs/react-three-rapier](https://github.com/pmndrs/react-three-rapier) · MIT · 2.3K★

## Build a second brain in Obsidian

- **Obsidian**: the free notes app the rest of this section plugs into.
  [obsidian.md](https://obsidian.md)

- **kepano-obsidian**: the vault template from Obsidian's own CEO, with folders for daily notes, clippings and templates, ready to copy.
  [github.com/kepano/kepano-obsidian](https://github.com/kepano/kepano-obsidian) · MIT · 7.1K★

- **obsidian-skills**: teaches Claude Code to work inside your vault with your notes, Bases and canvases.
  [github.com/obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) · MIT · 59K★

- **obsidian-wiki**: your AI turns PDFs, docs and links into linked notes, and updates the pages you already have.
  [github.com/Ar9av/obsidian-wiki](https://github.com/Ar9av/obsidian-wiki) · MIT · 4K★

- **Obsidian Web Clipper**: saves web pages straight into your vault.
  [github.com/obsidianmd/obsidian-clipper](https://github.com/obsidianmd/obsidian-clipper) · MIT · 5.9K★

- **defuddle**: turns any web page into clean text for your notes.
  [github.com/kepano/defuddle](https://github.com/kepano/defuddle) · MIT · 10K★

- **Obsidian-Templates**: ready-made note templates.
  [github.com/groepl/Obsidian-Templates](https://github.com/groepl/Obsidian-Templates) · MIT · 2.1K★

- **obsidian-releases**: the official list of every community plugin and theme.
  [github.com/obsidianmd/obsidian-releases](https://github.com/obsidianmd/obsidian-releases) · 24K★

## Free apps that replace paid ones

- **ArtCraft**: 17 free open-source desktop apps for Mac, Windows and Linux, including WordCraft (docs), GridCraft (spreadsheets), DeckCraft (slides), PhotoCraft (photos) and FilmCraft (video).
  [getartcraft.com](https://getartcraft.com) · [github.com/storytold](https://github.com/storytold) · Apache-2.0 · ArtCraft 44K★, PhotoCraft 85K★
  *Catch:* it's early alpha, so keep your old apps until it does everything you need. The apps are free; ArtCraft's separate AI studio is the paid part, and you don't need it.

- **RustyFiles**: a much faster File Explorer for Windows. Big folders open almost instantly, zip and RAR files open like normal folders, and there's no account and no ads.
  [rustyfiles.com](https://rustyfiles.com) · [github.com/gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) · MIT · 11K★
  *Catch:* Windows 11 is the main target (the Mac version is a beta). There are fake copycat sites, so only download it from these two links.

- **Homedroid**: turns an old Android phone into a home server: your own Netflix (Jellyfin), photo backup (Immich), file storage, smart home and a small local AI.
  [github.com/sudiptacmd/homedroid](https://github.com/sudiptacmd/homedroid) · GPL-3.0 · 3.6K★
  *Catch:* needs Android 8 or newer. Some parts need a 64-bit phone (the AI needs Android 10+), and the phone should stay on the charger.

- **Postiz**: a free scheduler that posts to Instagram, TikTok, YouTube and LinkedIn, with a plugin so Claude can run it.
  [github.com/gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app) (AGPL-3.0 · 44K★) · Claude plugin: [github.com/gitroomhq/postiz-agent](https://github.com/gitroomhq/postiz-agent) (AGPL-3.0 · 619★)
  *Catch:* it's free when you host it yourself, and each social network needs its own developer app. The hosted version is paid.

- **f-ck_data_brokers**: sends a real legal deletion request to each of 700+ data brokers from your own email, then chases the ones that don't reply. Paid removal services charge every year for this.
  [github.com/gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) · MIT · 8.1K★
  *Catch:* some brokers only take their own web form with a CAPTCHA, so you do those by hand.

- **iDroid**: runs real iPhone software inside an app on an Android phone, no rooting.
  [idroid.run](https://idroid.run) · [github.com/tiann/iDroid](https://github.com/tiann/iDroid) · GPL-3.0 · 13K★
  *Catch:* it needs a newer high-end Android (6 to 8 GB of RAM, 50 GB free). App Store apps, iCloud and iMessage don't work, and Apple's license says iOS is for iPhones, so treat it as a fun experiment on a spare phone.

## Other free AI tools

- **Sellbird**: finds companies that need what you sell, finds the person who decides, writes each one a personal email and handles the replies. Nothing goes out until you approve it.
  [github.com/ethanplusai/sellbird](https://github.com/ethanplusai/sellbird) · AGPL-3.0 · 11K★
  *Catch:* it runs on your own Claude or ChatGPT plan, and you need a mailbox to send from and an email checker.

- **Nod**: from the team behind n8n. It chases unpaid invoices, drafts replies from your price list and files supplier bills, and you can just text it on WhatsApp.
  [nod.n8n.io](https://nod.n8n.io) · [github.com/n8n-io/nod](https://github.com/n8n-io/nod) · Apache-2.0 · 7.6K★
  *Catch:* you connect your own AI (an API key or your ChatGPT login), it only works while your computer is on, and the WhatsApp link is unofficial, so a separate number is safest.

- **Dograh + n8n**: build your own AI sales caller. n8n runs the steps and Dograh makes the calls, both on your own machine.
  [github.com/dograh-hq/dograh](https://github.com/dograh-hq/dograh) (BSD-2-Clause · 6.4K★) · [github.com/n8n-io/n8n](https://github.com/n8n-io/n8n) (Sustainable Use License · 214K★)
  *Catch:* you still pay for phone minutes and AI usage, and in the US you need a person's consent before an AI calls them.

- **Open Ultron**: a free voice assistant for your PC. Say "Ultron" and it opens apps, checks your calendar, drafts email replies and can see your screen.
  [github.com/codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron) · Apache-2.0 · 340★ · built on [OpenJarvis](https://github.com/open-jarvis/OpenJarvis) (Apache-2.0 · 22K★)
  *Catch:* controlling your PC is Windows only for now (Mac and Linux get the browser version), and it needs a free NVIDIA API key.

- **VisionClaude**: puts your Claude Code in Meta glasses or your iPhone camera. Look at something, ask about it, and hear the answer.
  [github.com/nathanbolda/visionclaude-glasses](https://github.com/nathanbolda/visionclaude-glasses) (the fixed community fork · MIT · 57★) · original: [github.com/mrdulasolutions/visionclaude](https://github.com/mrdulasolutions/visionclaude) (MIT · 357★)
  *Catch:* the original hasn't been updated since May, so use the fork. You need a Mac with Xcode, keep it on your home Wi-Fi, and Meta now asks for verification before glasses Developer Mode works. Not made by Anthropic or Meta.

- **Game-Anything**: tell your AI what you're studying and it builds a browser game where the rules are the lesson. From the University of Hong Kong, with 16 games you can play free right now.
  [github.com/HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) · MIT · 7.5K★
  *Catch:* making your own game needs Node.js and an AI coding assistant.

- **Unlimited SVG**: Baidu's free AI that turns any picture into a clean, editable design, with real shapes and real text.
  [github.com/baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) · MIT · 5.3K★ · [project page](https://unlimited-svg.github.io/)
  *Catch:* the free online demo isn't always up, and running it yourself needs an NVIDIA graphics card (or a rented one).

- **arXivisual**: change `arxiv.org` to `arxivisual.org` in any paper's link and it turns into narrated animations next to the text.
  [arxivisual.org](https://arxivisual.org) · [github.com/rajshah6/arXivisual](https://github.com/rajshah6/arXivisual) · 519★
  *Catch:* the code has no open-source license file, so the site is free to use but the code isn't clearly free to reuse.

- **Finances in ChatGPT**: a free tab in ChatGPT that finds the subscriptions you forgot about, what each costs and when it charges next.
  [help.openai.com: Finances in ChatGPT](https://help.openai.com/en/articles/20001222-finances-in-chatgpt)
  *Catch:* US only for now, you connect your bank (through Plaid), and it can't cancel anything for you.

---

New tools get added as I find them.
