# RenamerX Review: Pricing, Local AI, the Real Test Numbers, and Whether the $36 Lifetime License Is Worth It

Short version before anything else: RenamerX is a Mac and Windows app that reads what's *inside* your files — documents, photos, RAW images, videos — and suggests searchable filenames based on that content, using AI that can run entirely on your own machine. It's free to try with 50 credits a month, and the full version is a one-time $36 with no subscription. If your folders are full of scan001.pdf and IMG_4821.jpg files, it's one of the more interesting options in this category. Whether it's the *right* one depends mostly on your file types and your privacy requirements, and that's what the rest of this review sorts out.

One honest note up front: the purchase links in this article are affiliate links. If you buy the Pro license through one, I earn a commission at no extra cost to you — the price is identical either way. That doesn't change the advice here, which starts with "try the free plan first."

## First, make sure you're reviewing the right app

This trips up almost everyone searching for a "renamerx review," so let's clear it before anything else. Two differently-spelled apps share this name:

**RenamerX** (renamerx.com, also on the Microsoft Store) is the AI file renamer, made by a developer who publishes as Sancijun. macOS and Windows. Free plan plus a $36 lifetime Pro license. This is the app reviewed below.

**reNamerX** (on GitHub, by Gabriel Cavazos / GigaCode) is a completely different, free, MIT-licensed batch renamer. No AI, no content analysis — it renames files using rules you define: regex, case changes, numbering, date insertion, presets. Windows is its solid platform; its own README describes macOS and Linux support as coming soon even though the site lists them. There's nothing to buy — it's free. Several review sites that rank for this search term (iTechGuides gives it 5.9/10, MobilesTalk indexes it at 63/100) are reviewing this GitHub tool, not the AI product. If a no-cost, rule-based renamer is all you need, scroll to the section near the end of this article; you don't need to spend anything.

The rest of this review is about the AI one.

## Plans and pricing

The official site shows exactly two plans. Both run locally on your device, and the license key appears right after checkout and in your email receipt.

| Plan | Price | What's included | Get it |
| --- | --- | --- | --- |
| Free | $0 | Batch rename, file organization, naming templates, local AI processing, review & undo. 50 credits per month (credits count successfully processed files) | [Download the free plan](https://www.creem.io/affiliate?code=AFFPITIGS8RX) |
| Pro | $36 one-time, lifetime | Everything in Free, plus unlimited credits, Watch Folders, and Auto Apply | [Buy the Pro lifetime license — $36, single payment](https://www.creem.io/affiliate?code=AFFPITIGS8RX) |

Three pricing details worth knowing before you click:

- There is **no subscription**. $36 once, and the site describes it as lifetime core access. Regional pricing and availability can vary slightly.
- **AI provider fees are separate.** If you connect a cloud AI service like OpenAI or Gemini, that provider's own billing and quotas apply on top of RenamerX. The built-in local AI avoids this entirely — more on that below.
- The 50 free credits reset each calendar month and only count files that were actually processed successfully, so a folder of unsupported formats won't burn through your allowance.

If you're going to rename more than 50 files a month, or you want Watch Folders (automatic processing of files dropped into a monitored folder) and Auto Apply, the Pro license is the only sensible option — $36 is less than four months of the $8/month subscriptions its main competitors charge.

## What RenamerX actually does

The pitch is simple: instead of rules based on the existing filename, RenamerX extracts text and metadata from the file itself and generates a name from your template. A scanned invoice becomes something you can actually find by searching; a photo dump gets dates and subjects instead of camera-generated strings.

The workflow has the safety rails you'd want in a tool that's about to touch hundreds of filenames. You pick a reusable naming template, RenamerX proposes names, you review and edit or skip suggestions before applying, and undo is available afterward. You can process individual files or import folders in batches.

A few specifics that set it apart from the generic AI-renamer pitch:

- **Camera RAW and video support.** In the published head-to-head test below, RenamerX was one of only two tools that processed both RAW photos and MP4 video. It handled all eight RAW formats in the test set, including ERF.
- **Related-file renaming.** Turn on "Rename related files" in a template and it will rename or move matching .LRF proxies, .WAV/.M4A audio, and .SRT subtitles alongside their MP4 or MOV — genuinely useful for anyone working with camera footage.
- **Watch Folders and Auto Apply** (Pro only) handle recurring files as they arrive, with either a review step or fully automatic application.

## Local AI vs. cloud: the privacy decision

This is the part most reviews of this app gloss over, and it's the decision you should make *before* comparing features.

RenamerX offers several AI modes. The **built-in local AI** runs on your device — no content leaves your machine — but it requires compatible Apple Silicon on a Mac or a supported GPU on Windows, plus an optional download of roughly 3.7–3.9 GB. You can also point it at **Ollama or LM Studio** running on your own network, which works the same way privacy-wise.

Alternatively, you can connect a remote provider: OpenAI, Google Gemini, DeepSeek, Alibaba Cloud's Qwen, or any compatible endpoint. When you do this, the content and metadata needed for analysis go **directly to that provider** — RenamerX doesn't route the requests — and that provider's privacy, retention, and usage terms apply. The remote-provider path downloads about 230 MB of resources.

On Windows, you'll need Windows 10 version 1809 or later on an x64 PC, internet access for initial setup, and the WebView2 runtime. If your files include anything sensitive — contracts, medical documents, client material — the local mode is the reason to shortlist this app specifically, because not every competitor offers a full local option.

## The only published head-to-head, with its conflict of interest disclosed

The most detailed comparison data available comes from the maker's own blog, which tested five AI file renamers on the same 50-file set (10 DOCX, 1 PPTX, 12 PDFs, 8 PNG, 4 JPG, 3 HEIC, 8 RAW, 4 MP4) with all original names normalized. Take it seriously but read it knowing the author is RenamerX's developer. Here's what it recorded:

| Tool | Result on 50 files | Naming quality in that test |
| --- | --- | --- |
| RenamerX | 50/50, including all RAW and video | High — clear, consistent, search-friendly |
| Zush | 49/50 (skipped ERF RAW) | High, but some inferred details need review |
| RenameClick | 36 ok, 1 failed, 13 unsupported | Medium — concise but sometimes missing identifiers |
| Renamer.ai | 34 ok, 2 failed, 14 unsupported | High for business documents, but longer and less uniform |
| Riffo | 35 ok, 15 unsupported | Low — repetition, inconsistent structure |

The raw success counts favor RenamerX, but the more honest takeaway from that test is narrower: for folders containing video or camera RAW, the realistic choice is RenamerX or Zush, and RenamerX processed the one RAW format (ERF) that Zush skipped. On documents alone, all five tools produced usable results at different quality levels.

Two caveats the same test surfaced: a small number of RenamerX's generated titles needed wording or punctuation edits, and a few of its semantic dates needed correction. Semantic dates — pulling the invoice issue date or meeting date rather than today's date — are one of the app's genuine strengths, but a wrong date can cascade through automated folder sorting, so the review step matters. The maker's own documentation recommends running review mode until a naming rule proves itself on a representative batch. Actual results also depend on file content and the selected model; nobody should promise perfect names from any tool in this category.

## When a competitor fits better

For fairness, the cases where something else is the better answer:

- **Zush** supports a broader format range including audio and design files, and its 145+ naming blocks give finer control over filename construction. Its lifetime license is $38 versus RenamerX's $36 — close — but it has no automatic file sorting, and its offline AI mode needs extra Ollama setup.
- **Renamer.ai** is the strongest at detailed extraction from business documents, with Smart Templates controlling fields and formatting. But it's cloud-only with no local mode, and it bills monthly ($9.95/month for 200 files and up).
- **RenameClick** bundles local AI with content search and file moving, and offers a $48-plus-VAT lifetime license. It skipped all videos and most RAW files in the test, so it's only a fit if your files are documents and common images.
- **Riffo** is free to try and includes Auto Foldering, but its outputs in the test needed the most manual review, and it doesn't publish enough detail about desktop limits to judge long-term.
- If the new name depends only on the existing filename — a counter, a prefix, a regex — a traditional batch renamer does the job without AI at all, and the free GitHub reNamerX covered at the end of this article is a fine choice.

## Who should actually pay the $36

Start with the free plan. Seriously — 50 processed files a month is enough for a one-time cleanup of a modest folder, and it lets you verify two things before spending anything: that the app supports your actual file extensions, and that the names it suggests match how you search.

Upgrade to Pro when either of these happens: you hit the credit ceiling on a recurring workload, or you want Watch Folders and Auto Apply handling files as they land in a folder. At that point the math is lopsided — $36 once versus competitors charging $8–$10 every month, with no credit counting afterward.

👉 [Get RenamerX Pro here — $36 one-time, unlimited credits, Watch Folders, and Auto Apply included](https://www.creem.io/affiliate?code=AFFPITIGS8RX)

Skip the purchase entirely if your folders are mostly audio or design files (Zush covers those), if you need deep business-document extraction and don't mind cloud-only processing (Renamer.ai), or if rule-based renaming without AI covers your case (save your money).

## In case the free GitHub reNamerX is what you were after

If you landed here wanting the MIT-licensed tool: it's free, runs on Windows (Windows 10 or newer, 64-bit, 50 MB disk, 4 GB RAM recommended) with MSI and EXE installers, and offers regex, case conversion, sequential numbering, date/time insertion, metadata like creation date and size, reusable presets, a live preview, and undo/redo via Ctrl+Z. It's built with Tauri, React, and TailwindCSS. Its limits: no folder renaming, no AI, no content-based naming, no Mac or iOS app yet, and building from source requires Node.js, Rust, Cargo, and Git. Third-party editors rate it middling (5.9/10 at iTechGuides) — solid for free rule-based work, not a replacement for content-aware renaming. There's nothing to buy and no trial; just install it.

## Quick answers

**Is RenamerX safe for sensitive files?** Yes, if you use the built-in local AI or your own Ollama/LM Studio instance — processing happens on your device. Cloud providers only come into play if you connect one, and then their terms apply to whatever is sent.

**Can it really handle RAW photos and video?** That's what the published test showed — all 8 RAW formats and all 4 MP4 files processed, which only one competitor matched. Check the official supported-formats list against your actual extensions before committing.

**Will every filename be perfect?** No. Most will be good; a few will need an edit to wording, punctuation, or the extracted date. The review-before-apply workflow exists precisely for this, and undo covers you after the fact.

**Does the $36 license expire?** No — it's a one-time payment for lifetime core access, with the license key delivered at checkout and by email.

**Is this the same app as reNamerX on GitHub?** No. Different developer, different product, confusingly similar name. The GitHub tool is free and rule-based; RenamerX is the AI one reviewed above.

The deciding factors, in order: check your file extensions against its supported formats, decide whether content can leave your device, and let the free plan's 50 monthly credits tell you whether the names it generates match how you actually search. If they do and you're processing files regularly, the $36 lifetime license is the cheapest long-term entry among the AI renamers with published pricing.
