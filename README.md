### Hi, I'm RAmuSelo 👋

I build **small, single-purpose Python command-line tools** — the kind of utility
you reach for to get one job done, then reuse without thinking about it. Most of
them started as scripts I actually needed; I clean them up, add tests and CI, and
release them so they're reliable enough to depend on.

#### Current focus

Turning useful one-off scripts into **small, tested, documented CLI tools**.
The bar for each repo: a real use case, a test suite, green CI, a tagged release,
and no secrets in the history.

#### Small Python CLI tools

**Files, media & subtitles**
- [`media-format-convert`](https://github.com/RAmuSelo/media-format-convert) — batch-convert a folder of media via `ffmpeg` (mov→mp4, oga→mp3, ogg→wav, …); no pip dependencies.
- [`docs-convert`](https://github.com/RAmuSelo/docs-convert) — batch-convert office documents in a folder: docx→pdf, xlsx→csv, rtf→csv; one sub-command per conversion.
- [`srt-tools`](https://github.com/RAmuSelo/srt-tools) — convert, merge and clean `.srt` subtitle files into plain text; pure standard library, zero dependencies.

**Audio → text**
- [`whisper-batch`](https://github.com/RAmuSelo/whisper-batch) — batch-transcribe a folder of audio to text with OpenAI Whisper running locally, with `--resume` for interrupted runs and a `--dry-run` plan mode.

**Data & networking**
- [`shopify-export-gap-filler`](https://github.com/RAmuSelo/shopify-export-gap-filler) — a GraphQL Admin CLI that fills the gaps a native Shopify CSV export leaves out (orders, transactions, abandoned-checkout metadata), while deliberately excluding payment-sensitive fields.
- [`free-proxy-updater`](https://github.com/RAmuSelo/free-proxy-updater) — collect public free-proxy lists (HTTP/SOCKS4/SOCKS5), validate them in parallel, and write the working ones to a file.

#### Engineering habits

- **Tests first** — every repo ships a `unittest` suite that runs offline (no network, no secrets, synthetic fixtures).
- **CI on every push** — GitHub Actions across Python 3.9 / 3.11 / 3.12.
- **Tagged releases** — semantic versions, starting at `v0.1.0`.
- **Clean history** — commits use a GitHub `noreply` address; secret scanning (gitleaks) before publishing.
- **Permissive licensing** — MIT on everything.

#### What I'm improving next

- Richer READMEs with concrete input/output examples for each tool.
- Small, honest roadmaps (issues) so each project shows where it's going.
- Wider format coverage and clearer error messages across the converters.

<sub>These projects are recent and intentionally small. I'd rather ship a few
tools that are genuinely tested and documented than a long list of unmaintained
scripts.</sub>
