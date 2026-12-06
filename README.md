# Awesome Go

![Awesome](https://raw.githubusercontent.com/abordage/schemas/main/badges/awesome.svg)
[![Last update](https://img.shields.io/github/last-commit/abordage/awesome-go?label=last%20update)](README.md)
![Repositories](https://img.shields.io/badge/repositories-1,128-06b6d4)
[![Contributors](https://img.shields.io/github/contributors/abordage/awesome-go?color=blue)](https://github.com/abordage/awesome-go/graphs/contributors)
![Total Stars](https://img.shields.io/badge/total%20stars-6,515,555-gold)
[![License](https://img.shields.io/github/license/abordage/awesome-go)](LICENSE)

**Automated. Curated. Ranked.**

Go libraries, tools, and applications from the community. This awesome list is automatically maintained with daily GitHub API updates. Projects are re-ranked daily based on current activity metrics.

**Daily process:** Merge community PRs → Scan repos → Filter stale projects → Recalculate scores → Rebuild list

- [AI & Machine Learning](#ai--machine-learning)
  - [AI APIs](#ai--machine-learning--ai-apis)
  - [Artificial Intelligence](#ai--machine-learning--artificial-intelligence)
  - [Machine Learning](#ai--machine-learning--machine-learning)
- [Audio & Video](#audio--video)
  - [Audio](#audio--video--audio)
  - [Images](#audio--video--images)
  - [Video](#audio--video--video)
- [Auth](#auth)
  - [Authentication](#auth--authentication)
  - [Authorization](#auth--authorization)
- [Bots & Chat](#bots--chat)
  - [Bot Frameworks](#bots--chat--bot-frameworks)
  - [Chat APIs](#bots--chat--chat-apis)
- [CLI & Terminal](#cli--terminal)
  - [Advanced Console UIs](#cli--terminal--advanced-console-uis)
  - [Standard CLI](#cli--terminal--standard-cli)
- [Concurrency](#concurrency)
  - [Actor Model](#concurrency--actor-model)
  - [Goroutines](#concurrency--goroutines)
  - [Stream Processing](#concurrency--stream-processing)
- [Configuration](#configuration)
- [Data Formats](#data-formats)
  - [JSON](#data-formats--json)
  - [Serialization](#data-formats--serialization)
  - [XML](#data-formats--xml)
- [Data Structures](#data-structures)
  - [Bit-packing and Compression](#data-structures--bit-packing-and-compression)
  - [Bloom and Cuckoo Filters](#data-structures--bloom-and-cuckoo-filters)
  - [Maps](#data-structures--maps)
  - [Miscellaneous](#data-structures--miscellaneous)
  - [Queues](#data-structures--queues)
- [Databases](#databases)
  - [Caches](#databases--caches)
  - [Database Schema Migration](#databases--database-schema-migration)
  - [Database Tools](#databases--database-tools)
  - [Databases Implemented in Go](#databases--databases-implemented-in-go)
  - [Distributed Storage](#databases--distributed-storage)
  - [Interfaces to Multiple Backends](#databases--interfaces-to-multiple-backends)
  - [NoSQL Database Drivers](#databases--nosql-database-drivers)
  - [ORM](#databases--orm)
  - [Query Language](#databases--query-language)
  - [Relational Database Drivers](#databases--relational-database-drivers)
  - [SQL Query Builders](#databases--sql-query-builders)
  - [Search and Analytic Databases](#databases--search-and-analytic-databases)
- [DevOps & Build](#devops--build)
  - [Backup](#devops--build--backup)
  - [Build Automation](#devops--build--build-automation)
  - [CI/CD](#devops--build--cicd)
  - [Containers](#devops--build--containers)
  - [DevOps Utilities](#devops--build--devops-utilities)
  - [Infrastructure](#devops--build--infrastructure)
  - [Kubernetes](#devops--build--kubernetes)
  - [Load Testing](#devops--build--load-testing)
- [Email](#email)
- [Finance & Blockchain](#finance--blockchain)
  - [Blockchain](#finance--blockchain--blockchain)
  - [Financial](#finance--blockchain--financial)
  - [Payment APIs](#finance--blockchain--payment-apis)
- [GUI & Desktop](#gui--desktop)
  - [GUI](#gui--desktop--gui)
  - [Windows](#gui--desktop--windows)
- [Game Development](#game-development)
  - [Game Engines](#game-development--game-engines)
  - [OpenGL](#game-development--opengl)
- [Geospatial](#geospatial)
- [Go Tooling](#go-tooling)
  - [Compilers](#go-tooling--compilers)
  - [Editor Plugins](#go-tooling--editor-plugins)
  - [Generate Tools](#go-tooling--generate-tools)
  - [Go Tools](#go-tooling--go-tools)
- [Hardware & IoT](#hardware--iot)
  - [Hardware](#hardware--iot--hardware)
  - [IoT](#hardware--iot--iot)
- [Networking](#networking)
  - [Consensus](#networking--consensus)
  - [DNS](#networking--dns)
  - [Distributed Utilities](#networking--distributed-utilities)
  - [HTTP & Proxy](#networking--http--proxy)
  - [HTTP Clients](#networking--http-clients)
  - [Servers](#networking--servers)
  - [Network Utilities](#networking--network-utilities)
  - [P2P & Torrent](#networking--p2p--torrent)
  - [Protocols](#networking--protocols)
  - [RPC](#networking--rpc)
  - [SSH & SFTP](#networking--ssh--sftp)
  - [TCP/UDP Frameworks](#networking--tcpudp-frameworks)
  - [VPN & Tunneling](#networking--vpn--tunneling)
- [Queues & Pub/Sub](#queues--pubsub)
  - [Brokers](#queues--pubsub--brokers)
  - [Clients & Libraries](#queues--pubsub--clients--libraries)
- [Science](#science)
- [Scripting](#scripting)
  - [Embeddable Languages](#scripting--embeddable-languages)
  - [Code Generators](#scripting--code-generators)
- [Security](#security)
  - [Certificates](#security--certificates)
  - [Cryptography](#security--cryptography)
  - [WAF & Protection](#security--waf--protection)
  - [Zero Trust](#security--zero-trust)
- [Testing & Quality](#testing--quality)
  - [Benchmarks](#testing--quality--benchmarks)
  - [Code Analysis](#testing--quality--code-analysis)
  - [Mock](#testing--quality--mock)
  - [Performance](#testing--quality--performance)
  - [Browser Automation](#testing--quality--browser-automation)
  - [Testing Frameworks](#testing--quality--testing-frameworks)
  - [Testing Utilities](#testing--quality--testing-utilities)
  - [Validation](#testing--quality--validation)
- [Text & NLP](#text--nlp)
  - [Formatters](#text--nlp--formatters)
  - [Markup Languages](#text--nlp--markup-languages)
  - [Miscellaneous](#text--nlp--miscellaneous)
  - [Morphological Analyzers](#text--nlp--morphological-analyzers)
  - [Parsers/Encoders/Decoders](#text--nlp--parsersencodersdecoders)
  - [Scrapers](#text--nlp--scrapers)
  - [Text Analysis](#text--nlp--text-analysis)
  - [Tokenizers](#text--nlp--tokenizers)
  - [Translation](#text--nlp--translation)
- [Third-party APIs](#third-party-apis)
  - [Cloud Provider APIs](#third-party-apis--cloud-provider-apis)
  - [Other APIs](#third-party-apis--other-apis)
  - [Productivity APIs](#third-party-apis--productivity-apis)
- [Utilities](#utilities)
  - [Build & Release](#utilities--build--release)
  - [CLI Tools](#utilities--cli-tools)
  - [Data Conversion](#utilities--data-conversion)
  - [Database Extensions](#utilities--database-extensions)
  - [Date and Time](#utilities--date-and-time)
  - [Dependency Injection](#utilities--dependency-injection)
  - [Error Handling](#utilities--error-handling)
  - [File Handling](#utilities--file-handling)
  - [Forms](#utilities--forms)
  - [Functional](#utilities--functional)
  - [General](#utilities--general)
  - [Logging](#utilities--logging)
  - [Networking Utils](#utilities--networking-utils)
  - [Project Layout](#utilities--project-layout)
  - [Resilience & Retry](#utilities--resilience--retry)
  - [Strings](#utilities--strings)
  - [System & Process](#utilities--system--process)
  - [UUID](#utilities--uuid)
- [Version Control & Packages](#version-control--packages)
  - [Git APIs](#version-control--packages--git-apis)
  - [Package Management](#version-control--packages--package-management)
  - [Version Control](#version-control--packages--version-control)
- [Web Development](#web-development)
  - [Microservices](#web-development--microservices)
  - [Middlewares](#web-development--middlewares)
  - [Routers](#web-development--routers)
  - [Template Engines](#web-development--template-engines)
  - [Web Frameworks](#web-development--web-frameworks)
  - [WebAssembly](#web-development--webassembly)
- [Workflow & Scheduling](#workflow--scheduling)
  - [Job Scheduler](#workflow--scheduling--job-scheduler)
  - [Workflow Frameworks](#workflow--scheduling--workflow-frameworks)


## AI & Machine Learning


<a id="ai--machine-learning--ai-apis"></a>
**AI APIs**

- [sashabaranov/go-openai](https://github.com/sashabaranov/go-openai) — OpenAI API client for Go ☆`10,814`
- [wit-ai/wit-go](https://github.com/wit-ai/wit-go) — Go client for wit.ai HTTP API ☆`170`

<a id="ai--machine-learning--artificial-intelligence"></a>
**Artificial Intelligence**

- [ollama/ollama](https://github.com/ollama/ollama) — Run LLMs locally ☆`189,307`
- [mudler/LocalAI](https://github.com/mudler/LocalAI) — Local OpenAI alternative ☆`50,719`
- [maximhq/bifrost](https://github.com/maximhq/bifrost) — Fastest LLM gateway for Go ☆`10,226`
- [tmc/langchaingo](https://github.com/tmc/langchaingo) — LangChain for Go, the easiest way to write LLM-based programs in Go ☆`9,810`
- [philippgille/chromem-go](https://github.com/philippgille/chromem-go) — Embeddable vector database for Go ☆`1,077`
- [universal-tool-calling-protocol/go-utcp](https://github.com/universal-tool-calling-protocol/go-utcp) — Official Go implementation of the UTCP ☆`139`
- [presbrey/ollamafarm](https://github.com/presbrey/ollamafarm) — Manage multiple Ollama instances ☆`103`

<a id="ai--machine-learning--machine-learning"></a>
**Machine Learning**

- [gomlx/gomlx](https://github.com/gomlx/gomlx) — GoMLX: An Accelerated Machine Learning Framework For Go ☆`1,705`
- [jbrukh/bayesian](https://github.com/jbrukh/bayesian) — Naive Bayesian Classification for Golang. ☆`816`
- [knights-analytics/hugot](https://github.com/knights-analytics/hugot) — Onnx transformer pipelines in Golang ☆`668`
- [patrikeh/go-deep](https://github.com/patrikeh/go-deep) — Artificial Neural Network ☆`555`
## Audio & Video


<a id="audio--video--audio"></a>
**Audio**

- [ebitengine/oto](https://github.com/ebitengine/oto) — A low-level library to play sound on multiple platforms ☆`1,991`
- [gordonklaus/portaudio](https://github.com/gordonklaus/portaudio) — Go bindings for the PortAudio audio I/O library ☆`846`
- [gen2brain/malgo](https://github.com/gen2brain/malgo) — Mini audio library ☆`441`
- [mewkiz/flac](https://github.com/mewkiz/flac) — Package flac provides access to FLAC (Free Lossless Audio Codec) streams. ☆`368`
- [tosone/minimp3](https://github.com/tosone/minimp3) — Decode mp3 ☆`135`

<a id="audio--video--images"></a>
**Images**

- [hybridgroup/gocv](https://github.com/hybridgroup/gocv) — Computer vision with OpenCV 4 ☆`7,522`
- [anthonynsimon/bild](https://github.com/anthonynsimon/bild) — Image processing algorithms in pure Go ☆`4,223`
- [cshum/imagor](https://github.com/cshum/imagor) — Fast, secure image processing server and Go library, using libvips ☆`4,071`
- [thoas/picfit](https://github.com/thoas/picfit) — An image resizing server written in Go ☆`2,340`
- [gographics/imagick](https://github.com/gographics/imagick) — Go binding to ImageMagick's MagickWand C API ☆`1,878`
- [tdewolff/canvas](https://github.com/tdewolff/canvas) — Vector graphics in Go ☆`1,851`
- [davidbyttow/govips](https://github.com/davidbyttow/govips) — A lightning fast image processing and resizing library for Go ☆`1,684`
- [yeqown/go-qrcode](https://github.com/yeqown/go-qrcode) — Customizable QR code generator ☆`869`
- [HugoSmits86/nativewebp](https://github.com/HugoSmits86/nativewebp) — Native webp encoder for Go ☆`461`
- [auyer/steganography](https://github.com/auyer/steganography) — LSB steganography in pure Go ☆`353`
- [kolesa-team/go-webp](https://github.com/kolesa-team/go-webp) — Pure Go WebP encoder and decoder: lossy, lossless and alpha ☆`320`
- [qmuntal/gltf](https://github.com/qmuntal/gltf) — Go library for encoding glTF 2.0 files ☆`290`
- [Pixboost/transformimgs](https://github.com/Pixboost/transformimgs) — Open source image CDN. ☆`293`
- [ungerik/go-cairo](https://github.com/ungerik/go-cairo) — Go binding for the cairo graphics library ☆`152`
- [aofei/cameron](https://github.com/aofei/cameron) — An avatar generator for Go. ☆`131`
- [piglig/go-qr](https://github.com/piglig/go-qr) — Zero-dependency QR Code generator and decoder for Go ☆`71`

<a id="audio--video--video"></a>
**Video**

- [asticode/go-astiav](https://github.com/asticode/go-astiav) — Golang ffmpeg and libav C bindings ☆`752`
- [asticode/go-astisub](https://github.com/asticode/go-astisub) — Manipulate subtitles in Go ☆`728`
- [Eyevinn/mp4ff](https://github.com/Eyevinn/mp4ff) — MP4/ISOBMFF tools and library ☆`670`
- [asticode/go-astits](https://github.com/asticode/go-astits) — Demux and mux MPEG Transport Streams (.ts) natively in GO ☆`619`
- [adrg/libvlc-go](https://github.com/adrg/libvlc-go) — Go bindings for libVLC ☆`509`
- [Eyevinn/hls-m3u8](https://github.com/Eyevinn/hls-m3u8) — HLS m3u8 library in Go ☆`74`
- [jonoton/scout](https://github.com/jonoton/scout) — Video surveillance with motion detection ☆`30`
- [unki2aut/go-mpd](https://github.com/unki2aut/go-mpd) — MPEG-DASH manifest library ☆`32`
## Auth


<a id="auth--authentication"></a>
**Authentication**

- [ory/hydra](https://github.com/ory/hydra) — OAuth2 and OpenID Connect server ☆`17,703`
- [casdoor/casdoor](https://github.com/casdoor/casdoor) — Identity and access management server ☆`15,035`
- [golang-jwt/jwt](https://github.com/golang-jwt/jwt) — Go implementation of JSON Web Tokens (JWT). ☆`9,286`
- [markbates/goth](https://github.com/markbates/goth) — Multi-provider authentication ☆`6,629`
- [golang/oauth2](https://github.com/golang/oauth2) — Go OAuth2 ☆`5,910`
- [aarondl/authboss](https://github.com/aarondl/authboss) — The boss of http auth. ☆`4,203`
- [alexedwards/scs](https://github.com/alexedwards/scs) — HTTP Session Management for Go ☆`2,648`
- [lestrrat-go/jwx](https://github.com/lestrrat-go/jwx) — Complete JWx implementation ☆`2,450`
- [openshift/osin](https://github.com/openshift/osin) — Golang OAuth2 server library ☆`1,935`
- [dghubble/gologin](https://github.com/dghubble/gologin) — Go login handlers for authentication providers (OAuth1, OAuth2) ☆`1,957`
- [zitadel/oidc](https://github.com/zitadel/oidc) — OpenID Connect client and server ☆`1,930`
- [go-jose/go-jose](https://github.com/go-jose/go-jose) — An implementation of JOSE standards (JWE, JWS, JWT) in Go ☆`554`
- [abraithwaite/jeff](https://github.com/abraithwaite/jeff) — Jeff provides the simplest way to manage web sessions in Go. ☆`270`
- [leodip/goiabada](https://github.com/leodip/goiabada) — Goiabada is an OAuth2 / OpenID Connect server written in Go. ☆`205`
- [jellydator/sessionup](https://github.com/jellydator/sessionup) — Straightforward HTTP session management ☆`131`
- [essentialkaos/branca](https://github.com/essentialkaos/branca) — Encrypted API tokens ☆`100`
- [brianvoe/sjwt](https://github.com/brianvoe/sjwt) — Simple JWT Golang ☆`123`
- [mengzhuo/cookiestxt](https://github.com/mengzhuo/cookiestxt) — cookiestxt implement parser of cookies txt format ☆`23`

<a id="auth--authorization"></a>
**Authorization**

- [apache/casbin](https://github.com/apache/casbin) — Authorization library for Go ☆`20,530`
- [openfga/openfga](https://github.com/openfga/openfga) — Fine-grained authorization server ☆`6,248`
- [ory/keto](https://github.com/ory/keto) — Customizable permission server ☆`5,427`
- [cerbos/cerbos](https://github.com/cerbos/cerbos) — Open core authorization layer ☆`4,679`
## Bots & Chat


<a id="bots--chat--bot-frameworks"></a>
**Bot Frameworks**

- [tucnak/telebot](https://github.com/tucnak/telebot) — Telebot is a Telegram bot framework in Go. ☆`4,657`
- [go-telegram/bot](https://github.com/go-telegram/bot) — Telegram Bot API Go framework ☆`1,898`
- [mymmrac/telego](https://github.com/mymmrac/telego) — Telegram Bot API library for Go ☆`1,083`
- [diamondburned/arikawa](https://github.com/diamondburned/arikawa) — A Golang library and framework for the Discord API. ☆`610`
- [NicoNex/echotron](https://github.com/NicoNex/echotron) — An elegant and concurrent library for the Telegram bot API in Go. ☆`447`
- [gempir/go-twitch-irc](https://github.com/gempir/go-twitch-irc) — go irc client for twitch.tv ☆`405`
- [innogames/slack-bot](https://github.com/innogames/slack-bot) — Slack bot for Jenkins, Jira, PRs ☆`211`
- [mr-linch/go-tg](https://github.com/mr-linch/go-tg) — Telegram Bot API client ☆`137`
- [onrik/micha](https://github.com/onrik/micha) — Client lib for Telegram bot api ☆`35`

<a id="bots--chat--chat-apis"></a>
**Chat APIs**

- [bwmarrin/discordgo](https://github.com/bwmarrin/discordgo) — (Golang) Go bindings for Discord ☆`5,998`
- [slack-go/slack](https://github.com/slack-go/slack) — Slack API in Go ☆`4,978`
- [huandu/facebook](https://github.com/huandu/facebook) — A Facebook Graph API SDK For Go. ☆`1,494`
- [chyroc/lark](https://github.com/chyroc/lark) — Lark/Feishu Open API SDK ☆`476`
- [go-lark/lark](https://github.com/go-lark/lark) — Feishu/Lark SDK for Go ☆`248`
- [switchupcb/disgo](https://github.com/switchupcb/disgo) — Next-gen Discord API library ☆`116`
## CLI & Terminal


<a id="cli--terminal--advanced-console-uis"></a>
**Advanced Console UIs**

- [charmbracelet/bubbletea](https://github.com/charmbracelet/bubbletea) — A powerful little TUI framework ☆`46,054`
- [antonmedv/fx](https://github.com/antonmedv/fx) — Terminal JSON viewer & processor ☆`20,730`
- [gizak/termui](https://github.com/gizak/termui) — Golang terminal dashboard ☆`13,592`
- [charmbracelet/lipgloss](https://github.com/charmbracelet/lipgloss) — Style definitions for nice terminal layouts ☆`12,173`
- [jroimartin/gocui](https://github.com/jroimartin/gocui) — Minimalist Go package aimed at creating Console User Interfaces. ☆`10,624`
- [charmbracelet/bubbles](https://github.com/charmbracelet/bubbles) — TUI components for Bubble Tea ☆`9,094`
- [pterm/pterm](https://github.com/pterm/pterm) — Modern terminal output library ☆`5,571`
- [c-bata/go-prompt](https://github.com/c-bata/go-prompt) — Interactive prompts for Go ☆`5,498`
- [schollz/progressbar](https://github.com/schollz/progressbar) — Thread-safe progress bar ☆`4,704`
- [guptarohit/asciigraph](https://github.com/guptarohit/asciigraph) — ASCII line graphs in terminal ☆`3,108`
- [mum4k/termdash](https://github.com/mum4k/termdash) — Terminal-based dashboard ☆`3,049`
- [briandowns/spinner](https://github.com/briandowns/spinner) — Terminal spinner indicators ☆`2,534`
- [vbauerster/mpb](https://github.com/vbauerster/mpb) — Multi progress bar ☆`2,513`
- [muesli/termenv](https://github.com/muesli/termenv) — Terminal color support ☆`2,033`
- [gookit/color](https://github.com/gookit/color) — Terminal color rendering ☆`1,607`
- [logrusorgru/aurora](https://github.com/logrusorgru/aurora) — ANSI colors for Printf ☆`1,494`
- [mattn/go-isatty](https://github.com/mattn/go-isatty) — Check if terminal is TTY ☆`927`
- [mattn/go-colorable](https://github.com/mattn/go-colorable) — Colorable writer for Windows ☆`820`
- [box-cli-maker/box-cli-maker](https://github.com/box-cli-maker/box-cli-maker) — Render highly customizable boxes in the terminal ☆`667`
- [Evertras/bubble-table](https://github.com/Evertras/bubble-table) — Table component for Bubble Tea ☆`577`
- [DMcP89/tinycare-tui](https://github.com/DMcP89/tinycare-tui) — TUI application written in GO inspired by tiny-care-terminal ☆`22`

<a id="cli--terminal--standard-cli"></a>
**Standard CLI**

- [spf13/cobra](https://github.com/spf13/cobra) — A Commander for modern Go CLI interactions ☆`44,968`
- [urfave/cli](https://github.com/urfave/cli) — Fast CLI framework for Go ☆`24,332`
- [elves/elvish](https://github.com/elves/elvish) — Scripting shell for Go ☆`6,403`
- [dnote/dnote](https://github.com/dnote/dnote) — Command-line notebook ☆`3,106`
- [spf13/pflag](https://github.com/spf13/pflag) — POSIX/GNU-style flags ☆`2,789`
- [jessevdk/go-flags](https://github.com/jessevdk/go-flags) — Command-line option parser ☆`2,694`
- [alexflint/go-arg](https://github.com/alexflint/go-arg) — Struct-based argument parsing ☆`2,298`
- [carapace-sh/carapace-bin](https://github.com/carapace-sh/carapace-bin) — Multi-shell completion binary ☆`2,036`
- [nanovms/ops](https://github.com/nanovms/ops) — Build and run unikernels ☆`1,534`
- [carapace-sh/carapace](https://github.com/carapace-sh/carapace) — Multi-shell completion library ☆`1,502`
- [peterh/liner](https://github.com/peterh/liner) — Pure Go line editor with history, inspired by linenoise ☆`1,101`
- [ddddddO/gtree](https://github.com/ddddddO/gtree) — Generate ASCII tree from Markdown ☆`366`
- [reeflective/readline](https://github.com/reeflective/readline) — Shell library with inputrc ☆`154`
- [urfave/sflags](https://github.com/urfave/sflags) — Generate flags from structs ☆`168`
- [hedzr/cmdr](https://github.com/hedzr/cmdr) — POSIX-compliant CLI parser ☆`143`
- [reeflective/console](https://github.com/reeflective/console) — Console library for Cobra ☆`117`
- [jxskiss/mcli](https://github.com/jxskiss/mcli) — Minimal but powerful CLI ☆`47`
- [hashicorp/cli](https://github.com/hashicorp/cli) — CLI library for Go ☆`42`
- [nyaosorg/go-readline-ny](https://github.com/nyaosorg/go-readline-ny) — Readline for Go ☆`38`
- [carapace-sh/carapace-spec](https://github.com/carapace-sh/carapace-spec) — Multi-shell completion library ☆`37`
- [DavidGamba/go-getoptions](https://github.com/DavidGamba/go-getoptions) — Command line option parser with completion ☆`59`
## Concurrency


<a id="concurrency--actor-model"></a>
**Actor Model**

- [asynkron/protoactor-go](https://github.com/asynkron/protoactor-go) — Ultra fast distributed actors for Go ☆`5,524`
- [ergo-services/ergo](https://github.com/ergo-services/ergo) — Actor framework with network transparency ☆`4,709`
- [anthdm/hollywood](https://github.com/anthdm/hollywood) — Blazingly fast and light-weight Actor engine written in Golang ☆`2,350`
- [Tochemey/goakt](https://github.com/Tochemey/goakt) — Distributed actor framework ☆`397`

<a id="concurrency--goroutines"></a>
**Goroutines**

- [panjf2000/ants](https://github.com/panjf2000/ants) — ants is the most powerful and reliable pooling solution for Go. ☆`14,523`
- [benmanns/goworker](https://github.com/benmanns/goworker) — Resque-compatible background worker ☆`2,846`
- [alitto/pond](https://github.com/alitto/pond) — High-performance worker pool ☆`2,203`
- [destel/rill](https://github.com/destel/rill) — Channel-based concurrency toolkit ☆`1,896`
- [vladopajic/go-actor](https://github.com/vladopajic/go-actor) — Actor model library ☆`313`
- [reugn/async](https://github.com/reugn/async) — Async computation package ☆`315`
- [timandy/routine](https://github.com/timandy/routine) — ThreadLocal for Go ☆`292`
- [mborders/artifex](https://github.com/mborders/artifex) — In-memory job queue ☆`215`

<a id="concurrency--stream-processing"></a>
**Stream Processing**

- [reugn/go-streams](https://github.com/reugn/go-streams) — Stream processing library ☆`2,179`
- [Breeze0806/go-etl](https://github.com/Breeze0806/go-etl) — ETL toolset for Go ☆`193`
- [mariomac/gostream](https://github.com/mariomac/gostream) — Java Streams port for Go ☆`174`
- [fulminate-io/machine](https://github.com/fulminate-io/machine) — Machine is a workflow/pipeline library for processing data ☆`168`
- [Primetalk/goio](https://github.com/Primetalk/goio) — IO, Stream and Fiber for Go, in the style of cats and fs2 ☆`91`
- [rulego/streamsql](https://github.com/rulego/streamsql) — SQL-based stream processing for IoT ☆`66`
## Configuration

- [spf13/viper](https://github.com/spf13/viper) — Go configuration with fangs ☆`30,622`
- [caarlos0/env](https://github.com/caarlos0/env) — Parse environment variables to structs ☆`6,364`
- [knadh/koanf](https://github.com/knadh/koanf) — Lightweight config management ☆`4,256`
- [alecthomas/kong](https://github.com/alecthomas/kong) — Command-line parser for Go ☆`3,211`
- [adrg/xdg](https://github.com/adrg/xdg) — XDG Base Directory implementation ☆`1,033`
- [cristalhq/aconfig](https://github.com/cristalhq/aconfig) — Simple config loader ☆`657`
- [gookit/config](https://github.com/gookit/config) — Config management with formats ☆`584`
- [nil-go/konf](https://github.com/nil-go/konf) — Simplest config loader for Go ☆`397`
- [hjson/hjson-go](https://github.com/hjson/hjson-go) — Hjson for Go ☆`360`
- [kkyr/fig](https://github.com/kkyr/fig) — Minimalist config library ☆`381`
- [vrischmann/envconfig](https://github.com/vrischmann/envconfig) — Env config library ☆`250`
- [chaindead/zerocfg](https://github.com/chaindead/zerocfg) — Zero-effort config management ☆`201`
- [gurkankaymak/hocon](https://github.com/gurkankaymak/hocon) — HOCON config library for Go ☆`91`
- [BoRuDar/configuration](https://github.com/BoRuDar/configuration) — Set struct fields from env, flags, files ☆`108`
- [PaddleHQ/go-aws-ssm](https://github.com/PaddleHQ/go-aws-ssm) — AWS System Manager interface ☆`66`
- [omeid/uconfig](https://github.com/omeid/uconfig) — Lightweight config management ☆`75`
- [num30/config](https://github.com/num30/config) — Declarative configuration ☆`61`
- [wkhere/bcl](https://github.com/wkhere/bcl) — Basic Configuration Language ☆`34`
- [sakirsensoy/genv](https://github.com/sakirsensoy/genv) — Easy env variable handling ☆`45`
- [romshark/yamagiconf](https://github.com/romshark/yamagiconf) — YAML config framework ☆`19`
- [greencoda/confiq](https://github.com/greencoda/confiq) — Config struct decoder ☆`39`
- [atelpis/enflag](https://github.com/atelpis/enflag) — Unify env and flag parsing ☆`39`
- [deatil/go-array](https://github.com/deatil/go-array) — Read/set map, slice, JSON data ☆`23`
- [nasermirzaei89/env](https://github.com/nasermirzaei89/env) — Zero-dep env package ☆`22`
## Data Formats


<a id="data-formats--json"></a>
**JSON**

- [tidwall/gjson](https://github.com/tidwall/gjson) — Fast JSON value extraction ☆`15,583`
- [bytedance/sonic](https://github.com/bytedance/sonic) — A blazingly fast JSON serializing & deserializing library ☆`9,674`
- [valyala/fastjson](https://github.com/valyala/fastjson) — Fast JSON parser for Go ☆`2,468`
- [ohler55/ojg](https://github.com/ohler55/ojg) — Optimized JSON for Go ☆`955`
- [wI2L/jsondiff](https://github.com/wI2L/jsondiff) — JSON Patch diff computation ☆`632`
- [Andrew-M-C/go.jsonvalue](https://github.com/Andrew-M-C/go.jsonvalue) — Unstructured JSON solution ☆`201`
- [romshark/jscan](https://github.com/romshark/jscan) — High-performance JSON iterator ☆`101`
- [iOliverNguyen/ujson](https://github.com/iOliverNguyen/ujson) — Minimal JSON parser ☆`85`
- [neilotoole/jsoncolor](https://github.com/neilotoole/jsoncolor) — Colorized JSON output ☆`54`
- [simonnilsson/ask](https://github.com/simonnilsson/ask) — Nested property access for maps and slices ☆`59`

<a id="data-formats--serialization"></a>
**Serialization**

- [golang/protobuf](https://github.com/golang/protobuf) — Protocol buffers for Go ☆`10,080`
- [ugorji/go](https://github.com/ugorji/go) — Codec for msgpack, cbor, json ☆`1,970`
- [fxamacker/cbor](https://github.com/fxamacker/cbor) — CBOR codec with extensions ☆`1,112`
- [linkedin/goavro](https://github.com/linkedin/goavro) — Goavro is a library that encodes and decodes Avro data. ☆`1,075`
- [jszwec/csvutil](https://github.com/jszwec/csvutil) — CSV to struct mapping ☆`1,036`
- [o1egl/fwencoder](https://github.com/o1egl/fwencoder) — Fixed width file parser ☆`27`

<a id="data-formats--xml"></a>
**XML**

- [miku/zek](https://github.com/miku/zek) — Generate Go struct from XML ☆`820`
- [antchfx/xpath](https://github.com/antchfx/xpath) — XPath for Go ☆`743`
- [antchfx/xmlquery](https://github.com/antchfx/xmlquery) — XPath XML query ☆`490`
## Data Structures


<a id="data-structures--bit-packing-and-compression"></a>
**Bit-packing and Compression**

- [RoaringBitmap/roaring](https://github.com/RoaringBitmap/roaring) — Compressed bitmaps for Go ☆`2,958`
- [iancmcc/bingo](https://github.com/iancmcc/bingo) — Zero-allocation binary encoding ☆`52`

<a id="data-structures--bloom-and-cuckoo-filters"></a>
**Bloom and Cuckoo Filters**

- [bits-and-blooms/bloom](https://github.com/bits-and-blooms/bloom) — Bloom filter implementation ☆`2,838`
- [tylertreat/BoomFilters](https://github.com/tylertreat/BoomFilters) — Probabilistic data structures for streams ☆`1,646`
- [OldPanda/bloomfilter](https://github.com/OldPanda/bloomfilter) — Bloom filter compatible with pybloom ☆`21`

<a id="data-structures--maps"></a>
**Maps**

- [mhmtszr/concurrent-swiss-map](https://github.com/mhmtszr/concurrent-swiss-map) — Thread-safe concurrent hash map ☆`258`
- [lrita/cmap](https://github.com/lrita/cmap) — a thread-safe concurrent map for go ☆`104`
- [goradd/maps](https://github.com/goradd/maps) — Generic map library for Go ☆`54`
- [srfrog/dict](https://github.com/srfrog/dict) — Python-like dictionaries for Go ☆`48`

<a id="data-structures--miscellaneous"></a>
**Miscellaneous**

- [Workiva/go-datastructures](https://github.com/Workiva/go-datastructures) — Performant, threadsafe data structures ☆`7,977`
- [deckarep/golang-set](https://github.com/deckarep/golang-set) — Generic set type for Go ☆`4,784`
- [bits-and-blooms/bitset](https://github.com/bits-and-blooms/bitset) — Go package implementing bitsets ☆`1,514`
- [liyue201/gostl](https://github.com/liyue201/gostl) — Data structures modeled on C++ STL ☆`1,146`
- [axiomhq/hyperloglog](https://github.com/axiomhq/hyperloglog) — HyperLogLog with optimizations ☆`1,060`
- [kelindar/bitmap](https://github.com/kelindar/bitmap) — Simple dense bitmap index in Go with binary operators ☆`386`
- [seiflotfy/count-min-log](https://github.com/seiflotfy/count-min-log) — Go implementation of Count-Min-Log ☆`70`
- [s0rg/quadtree](https://github.com/s0rg/quadtree) — Generic, zero-alloc, 100%-test covered Quadtree for golang ☆`41`
- [nazar256/parapipe](https://github.com/nazar256/parapipe) — Paralleling pipeline ☆`38`
- [StudioSol/set](https://github.com/StudioSol/set) — Simple set data structure ☆`30`
- [bobg/merkle](https://github.com/bobg/merkle) — Merkle hash trees ☆`24`

<a id="data-structures--queues"></a>
**Queues**

- [gammazero/deque](https://github.com/gammazero/deque) — Fast ring-buffer deque (double-ended queue) ☆`792`
- [adrianbrad/queue](https://github.com/adrianbrad/queue) — Multiple queue implementations ☆`370`
- [mikestefanello/backlite](https://github.com/mikestefanello/backlite) — SQLite-backed task queues ☆`157`
## Databases


<a id="databases--caches"></a>
**Caches**

- [dgraph-io/ristretto](https://github.com/dgraph-io/ristretto) — A high performance memory-bound Go cache ☆`7,017`
- [eko/gocache](https://github.com/eko/gocache) — Multi-store caching library ☆`2,893`
- [maypok86/otter](https://github.com/maypok86/otter) — A high performance caching library for Go ☆`2,717`
- [VictoriaMetrics/fastcache](https://github.com/VictoriaMetrics/fastcache) — Fast in-memory cache for Go ☆`2,374`
- [jellydator/ttlcache](https://github.com/jellydator/ttlcache) — An in-memory cache with item expiration and generics ☆`1,320`
- [viccon/sturdyc](https://github.com/viccon/sturdyc) — Caching with advanced concurrency ☆`1,288`
- [EchoVault/SugarDB](https://github.com/EchoVault/SugarDB) — Embeddable and distributed in-memory alternative to Redis. ☆`538`
- [Yiling-J/theine-go](https://github.com/Yiling-J/theine-go) — high performance in-memory cache ☆`381`
- [samber/hot](https://github.com/samber/hot) — In-memory caching library for read-intensive Go applications ☆`282`
- [elastic/go-freelru](https://github.com/elastic/go-freelru) — GC-less, fast and generic LRU cache for Go ☆`272`
- [naughtygopher/pocache](https://github.com/naughtygopher/pocache) — Preemptive optimistic caching ☆`238`
- [OrlovEvgeny/go-mcache](https://github.com/OrlovEvgeny/go-mcache) — Sharded in-memory KV cache ☆`107`
- [erni27/imcache](https://github.com/erni27/imcache) — A zero-dependency generic in-memory cache Go library ☆`123`
- [mdaliyan/icache](https://github.com/mdaliyan/icache) — High-performance generic cache ☆`23`

<a id="databases--database-schema-migration"></a>
**Database Schema Migration**

- [golang-migrate/migrate](https://github.com/golang-migrate/migrate) — Database migrations. CLI and Golang library. ☆`19,199`
- [bytebase/bytebase](https://github.com/bytebase/bytebase) — Database DevSecOps platform ☆`14,772`
- [pressly/goose](https://github.com/pressly/goose) — A database migration tool. Supports SQL migrations and Go functions. ☆`11,870`
- [ariga/atlas](https://github.com/ariga/atlas) — Declarative schema migrations with schema-as-code workflows ☆`8,866`
- [amacneil/dbmate](https://github.com/amacneil/dbmate) — A lightweight, framework-agnostic database migration tool. ☆`7,588`
- [rubenv/sql-migrate](https://github.com/rubenv/sql-migrate) — SQL schema migration tool for Go. ☆`3,416`
- [skeema/skeema](https://github.com/skeema/skeema) — Declarative pure-SQL schema management for MySQL and MariaDB ☆`1,383`
- [go-gormigrate/gormigrate](https://github.com/go-gormigrate/gormigrate) — Minimalistic database migration helper for Gorm ORM ☆`1,179`
- [sunary/sqlize](https://github.com/sunary/sqlize) — SQL parsing and migration toolkit ☆`125`
- [robinjoseph08/go-pg-migrations](https://github.com/robinjoseph08/go-pg-migrations) — A Go package to help write migrations with go-pg/pg. ☆`87`
- [adlio/schema](https://github.com/adlio/schema) — Embedded schema migration package for Go ☆`44`
- [muir/libschema](https://github.com/muir/libschema) — database schema migrations on a per-library basis [Go] ☆`19`

<a id="databases--database-tools"></a>
**Database Tools**

- [vitessio/vitess](https://github.com/vitessio/vitess) — Database clustering for MySQL ☆`21,445`
- [benbjohnson/litestream](https://github.com/benbjohnson/litestream) — Streaming replication for SQLite. ☆`14,816`
- [sosedoff/pgweb](https://github.com/sosedoff/pgweb) — Cross-platform client for PostgreSQL databases ☆`9,568`
- [go-mysql-org/go-mysql](https://github.com/go-mysql-org/go-mysql) — a powerful mysql toolset with Go ☆`4,980`
- [prest/prest](https://github.com/prest/prest) — PostgreSQL REST API server ☆`4,640`
- [ContentSquare/chproxy](https://github.com/ContentSquare/chproxy) — Open-Source ClickHouse http proxy and load balancer ☆`1,488`
- [cybertec-postgresql/pg_timetable](https://github.com/cybertec-postgresql/pg_timetable) — Advanced PostgreSQL scheduler ☆`1,409`
- [liweiyi88/onedump](https://github.com/liweiyi88/onedump) — Effortless database administration tool ☆`1,002`
- [HDT3213/rdb](https://github.com/HDT3213/rdb) — Redis RDB parser for Go ☆`634`
- [nikepan/clickhouse-bulk](https://github.com/nikepan/clickhouse-bulk) — Batch inserts for ClickHouse ☆`512`
- [wesql/wescale](https://github.com/wesql/wescale) — MySQL proxy with read/write split ☆`316`
- [gatewayd-io/gatewayd](https://github.com/gatewayd-io/gatewayd) — database gateway for building data-driven applications ☆`291`
- [sj14/dbbench](https://github.com/sj14/dbbench) — Database benchmarking tool ☆`117`
- [bartventer/gorm-multitenancy](https://github.com/bartventer/gorm-multitenancy) — Multi-tenancy for GORM ☆`89`
- [kazhuravlev/database-gateway](https://github.com/kazhuravlev/database-gateway) — Safe access to production databases ☆`40`
- [codingconcepts/dg](https://github.com/codingconcepts/dg) — Generate CSV from data models ☆`46`

<a id="databases--databases-implemented-in-go"></a>
**Databases Implemented in Go**

- [prometheus/prometheus](https://github.com/prometheus/prometheus) — The Prometheus monitoring system and time series database. ☆`68,202`
- [milvus-io/milvus](https://github.com/milvus-io/milvus) — Cloud-native vector database ☆`46,817`
- [pingcap/tidb](https://github.com/pingcap/tidb) — Cloud-native distributed SQL DB ☆`40,805`
- [cockroachdb/cockroach](https://github.com/cockroachdb/cockroach) — Cloud native distributed SQL database ☆`32,658`
- [influxdata/influxdb](https://github.com/influxdata/influxdb) — Scalable datastore for metrics, events, and real-time analytics ☆`31,849`
- [dolthub/dolt](https://github.com/dolthub/dolt) — Dolt – Git for Data ☆`25,057`
- [dgraph-io/dgraph](https://github.com/dgraph-io/dgraph) — high-performance graph database for real-time use cases ☆`21,854`
- [VictoriaMetrics/VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) — Fast time series database and monitoring ☆`18,341`
- [rqlite/rqlite](https://github.com/rqlite/rqlite) — Lightweight distributed SQLite ☆`17,995`
- [weaviate/weaviate](https://github.com/weaviate/weaviate) — Vector database for objects and embeddings ☆`16,984`
- [dgraph-io/badger](https://github.com/dgraph-io/badger) — Fast key-value DB in Go. ☆`15,924`
- [dicedb/dicedb](https://github.com/dicedb/dicedb) — Low-latency key/value engine on Valkey with storage tiers ☆`10,777`
- [etcd-io/bbolt](https://github.com/etcd-io/bbolt) — An embedded key/value database for Go. ☆`9,945`
- [codenotary/immudb](https://github.com/codenotary/immudb) — Immutable database with SQL ☆`9,060`
- [cockroachdb/pebble](https://github.com/cockroachdb/pebble) — RocksDB/LevelDB inspired key-value database in Go ☆`6,215`
- [rosedblabs/rosedb](https://github.com/rosedblabs/rosedb) — Fast key/value storage engine ☆`4,887`
- [tidwall/buntdb](https://github.com/tidwall/buntdb) — Embeddable in-memory key/value DB ☆`4,876`
- [nalgeon/redka](https://github.com/nalgeon/redka) — Redis re-implemented with SQL ☆`4,569`
- [nutsdb/nutsdb](https://github.com/nutsdb/nutsdb) — Simple embeddable key/value store ☆`3,588`
- [lindb/lindb](https://github.com/lindb/lindb) — Scalable time-series database ☆`3,063`
- [lotusdblabs/lotusdb](https://github.com/lotusdblabs/lotusdb) — Key-value database with LSM and B+ tree ☆`2,256`
- [akrylysov/pogreb](https://github.com/akrylysov/pogreb) — Embedded key-value store for read-heavy workloads written in Go ☆`1,356`
- [objectbox/objectbox-go](https://github.com/objectbox/objectbox-go) — Embedded database for Go ☆`1,274`
- [couchbase/moss](https://github.com/couchbase/moss) — Simple, fast key-val storage ☆`1,013`
- [claygod/transaction](https://github.com/claygod/transaction) — Embedded database for accounts transactions. ☆`137`
- [xgzlucario/rotom](https://github.com/xgzlucario/rotom) — Tiny Redis server in Go ☆`43`

<a id="databases--distributed-storage"></a>
**Distributed Storage**

- [seaweedfs/seaweedfs](https://github.com/seaweedfs/seaweedfs) — Fast distributed storage for blobs ☆`36,434`
- [juicedata/juicefs](https://github.com/juicedata/juicefs) — Distributed POSIX filesystem ☆`14,804`

<a id="databases--interfaces-to-multiple-backends"></a>
**Interfaces to Multiple Backends**

- [philippgille/gokv](https://github.com/philippgille/gokv) — Key-value store abstraction ☆`829`
- [avito-tech/go-transaction-manager](https://github.com/avito-tech/go-transaction-manager) — Transaction manager for Go ☆`428`
- [fogfish/dynamo](https://github.com/fogfish/dynamo) — Generic Golang Key/Value trait for AWS storage services ☆`24`
- [viant/dsc](https://github.com/viant/dsc) — Datastore Connectivity in go ☆`38`

<a id="databases--nosql-database-drivers"></a>
**NoSQL Database Drivers**

- [redis/go-redis](https://github.com/redis/go-redis) — Redis Go client ☆`22,291`
- [gomodule/redigo](https://github.com/gomodule/redigo) — Go client for Redis ☆`9,842`
- [mongodb/mongo-go-driver](https://github.com/mongodb/mongo-go-driver) — The Official Golang driver for MongoDB ☆`8,549`
- [bradfitz/gomemcache](https://github.com/bradfitz/gomemcache) — Go Memcached client library #golang ☆`1,888`
- [qiniu/qmgo](https://github.com/qiniu/qmgo) — Go driver for MongoDB ☆`1,354`
- [Kamva/mgm](https://github.com/Kamva/mgm) — MongoDB ODM for Go based on official driver ☆`763`
- [aerospike/aerospike-client-go](https://github.com/aerospike/aerospike-client-go) — Aerospike Client Go ☆`459`
- [couchbase/gocb](https://github.com/couchbase/gocb) — The Couchbase Go SDK ☆`376`
- [go-kivik/kivik](https://github.com/go-kivik/kivik) — CouchDB client interface ☆`346`
- [couchbase/go-couchbase](https://github.com/couchbase/go-couchbase) — Couchbase client in Go ☆`321`
- [chenmingyong0423/go-mongox](https://github.com/chenmingyong0423/go-mongox) — MongoDB driver wrapper with generics ☆`222`
- [aliexpressru/gomemcached](https://github.com/aliexpressru/gomemcached) — Binary Memcached client with sharding ☆`23`

<a id="databases--orm"></a>
**ORM**

- [go-gorm/gorm](https://github.com/go-gorm/gorm) — The fantastic ORM library for Golang, aims to be developer friendly ☆`40,013`
- [ent/ent](https://github.com/ent/ent) — An entity framework for Go ☆`17,245`
- [aarondl/sqlboiler](https://github.com/aarondl/sqlboiler) — Generate a Go ORM tailored to your database schema. ☆`6,977`
- [uptrace/bun](https://github.com/uptrace/bun) — SQL-first Golang ORM ☆`5,009`
- [upper/db](https://github.com/upper/db) — Data access layer for databases ☆`3,664`
- [stephenafamo/bob](https://github.com/stephenafamo/bob) — SQL builder with ORM generator ☆`1,811`
- [huandu/go-sqlbuilder](https://github.com/huandu/go-sqlbuilder) — SQL builder with zero-config ORM ☆`1,729`
- [go-rel/rel](https://github.com/go-rel/rel) — Modern ORM for Golang ☆`788`
- [FrancoLiberali/cql](https://github.com/FrancoLiberali/cql) — CQL: Compiled Query Language ☆`17`
- [hashicorp/go-dbw](https://github.com/hashicorp/go-dbw) — A simple package that encapsulates database operations. ☆`19`

<a id="databases--query-language"></a>
**Query Language**

- [99designs/gqlgen](https://github.com/99designs/gqlgen) — go generate based graphql server library ☆`10,775`
- [TomWright/dasel](https://github.com/TomWright/dasel) — Query and modify data formats ☆`8,197`
- [graph-gophers/graphql-go](https://github.com/graph-gophers/graphql-go) — GraphQL server with a focus on ease of use ☆`4,751`
- [hashicorp/mql](https://github.com/hashicorp/mql) — Model Query Language (mql) is a query language for your database models. ☆`67`
- [AsaiYusuke/jsonpath](https://github.com/AsaiYusuke/jsonpath) — JSONPath query library ☆`32`

<a id="databases--relational-database-drivers"></a>
**Relational Database Drivers**

- [go-sql-driver/mysql](https://github.com/go-sql-driver/mysql) — MySQL driver for database/sql ☆`15,293`
- [jackc/pgx](https://github.com/jackc/pgx) — PostgreSQL driver and toolkit for Go ☆`14,565`
- [denisenkom/go-mssqldb](https://github.com/denisenkom/go-mssqldb) — Microsoft SQL server driver written in go language ☆`1,880`
- [ncruces/go-sqlite3](https://github.com/ncruces/go-sqlite3) — Go bindings to SQLite using wasm2go ☆`1,155`
- [godror/godror](https://github.com/godror/godror) — GO DRiver for ORacle DB ☆`600`
- [cvilsmeier/sqinn-go](https://github.com/cvilsmeier/sqinn-go) — Golang SQLite without cgo ☆`549`
- [VinGarcia/ksql](https://github.com/VinGarcia/ksql) — A Simple and Powerful Golang SQL Library ☆`360`
- [surrealdb/surrealdb.go](https://github.com/surrealdb/surrealdb.go) — SurrealDB SDK for Golang ☆`319`
- [nakagami/firebirdsql](https://github.com/nakagami/firebirdsql) — Firebird RDBMS sql driver for Go (golang) ☆`269`
- [ydb-platform/ydb-go-sdk](https://github.com/ydb-platform/ydb-go-sdk) — Pure Go native and database/sql driver for YDB ☆`184`
- [rqlite/gorqlite](https://github.com/rqlite/gorqlite) — A Go client for rqlite, the distributed database built on SQLite ☆`189`
- [apache/calcite-avatica-go](https://github.com/apache/calcite-avatica-go) — Apache Calcite Go ☆`126`

<a id="databases--sql-query-builders"></a>
**SQL Query Builders**

- [sqlc-dev/sqlc](https://github.com/sqlc-dev/sqlc) — Generate type-safe code from SQL ☆`18,608`
- [xo/dbtpl](https://github.com/xo/dbtpl) — Generate Go code for databases ☆`3,899`
- [go-jet/jet](https://github.com/go-jet/jet) — Type-safe SQL builder with codegen ☆`3,842`
- [doug-martin/goqu](https://github.com/doug-martin/goqu) — SQL builder and query library for golang ☆`2,677`
- [lqs/sqlingo](https://github.com/lqs/sqlingo) — A lightweight DSL & ORM which helps you to write SQL in Go. ☆`456`
- [nullism/bqb](https://github.com/nullism/bqb) — Lightweight query builder ☆`196`
- [arthurkushman/buildsqlx](https://github.com/arthurkushman/buildsqlx) — Go database query builder library for PostgreSQL ☆`185`
- [JiveGroup/FluentSQL](https://github.com/JiveGroup/FluentSQL) — Fluent SQL - flexible and powerful SQL string builder ☆`18`

<a id="databases--search-and-analytic-databases"></a>
**Search and Analytic Databases**

- [elastic/go-elasticsearch](https://github.com/elastic/go-elasticsearch) — The official Go client for Elasticsearch ☆`6,070`
- [ClickHouse/clickhouse-go](https://github.com/ClickHouse/clickhouse-go) — Golang driver for ClickHouse ☆`3,360`
- [sourcegraph/zoekt](https://github.com/sourcegraph/zoekt) — Fast trigram-based code search ☆`2,116`
- [sdqri/effdsl](https://github.com/sdqri/effdsl) — Elasticsearch query builder for golang ☆`35`
## DevOps & Build


<a id="devops--build--backup"></a>
**Backup**

- [syncthing/syncthing](https://github.com/syncthing/syncthing) — Open Source Continuous File Synchronization ☆`91,350`
- [rclone/rclone](https://github.com/rclone/rclone) — Syncs files with cloud storage ☆`61,574`
- [restic/restic](https://github.com/restic/restic) — Fast, secure backup program ☆`37,729`
- [gilbertchen/duplicacy](https://github.com/gilbertchen/duplicacy) — Cloud backup tool ☆`5,710`

<a id="devops--build--build-automation"></a>
**Build Automation**

- [air-verse/air](https://github.com/air-verse/air) — Live reload for Go apps ☆`24,164`
- [go-task/task](https://github.com/go-task/task) — Fast cross-platform build tool inspired by Make ☆`16,428`
- [joerdav/xc](https://github.com/joerdav/xc) — Markdown defined task runner. ☆`1,417`
- [goyek/goyek](https://github.com/goyek/goyek) — Task automation Go library ☆`702`
- [flowexec/flow](https://github.com/flowexec/flow) — Local-first CLI for defining and running your project's workflows. ☆`139`

<a id="devops--build--cicd"></a>
**CI/CD**

- [nektos/act](https://github.com/nektos/act) — Run your GitHub Actions locally ☆`72,886`
- [harness/harness](https://github.com/harness/harness) — End-to-end developer platform ☆`39,034`
- [woodpecker-ci/woodpecker](https://github.com/woodpecker-ci/woodpecker) — Simple, powerful CI/CD engine ☆`8,336`
- [ovh/cds](https://github.com/ovh/cds) — Enterprise CI/CD platform ☆`4,848`
- [raviqqe/muffet](https://github.com/raviqqe/muffet) — Fast website link checker ☆`2,620`
- [pipe-cd/pipecd](https://github.com/pipe-cd/pipecd) — The One CD for All {applications, platforms, operations} ☆`1,375`
- [jenkins-zh/jenkins-cli](https://github.com/jenkins-zh/jenkins-cli) — Jenkins CLI allows you to manage your Jenkins in an easy way ☆`430`
- [vladopajic/go-test-coverage](https://github.com/vladopajic/go-test-coverage) — Report test coverage threshold issues ☆`244`
- [appleboy/drone-scp](https://github.com/appleboy/drone-scp) — Copy files via SSH for Drone ☆`175`
- [nikogura/gomason](https://github.com/nikogura/gomason) — A tool for testing, building, signing, and publishing binaries. ☆`70`
- [appleboy/drone-jenkins](https://github.com/appleboy/drone-jenkins) — Drone plugin for trigger Jenkins jobs. ☆`43`

<a id="devops--build--containers"></a>
**Containers**

- [moby/moby](https://github.com/moby/moby) — Container ecosystem components ☆`72,355`
- [traefik/traefik](https://github.com/traefik/traefik) — The Cloud Native Application Proxy ☆`65,997`
- [jesseduffield/lazydocker](https://github.com/jesseduffield/lazydocker) — The lazier way to manage everything docker ☆`53,574`
- [abiosoft/colima](https://github.com/abiosoft/colima) — Container runtimes on macOS (and Linux) with minimal setup ☆`31,953`
- [goharbor/harbor](https://github.com/goharbor/harbor) — Container registry with access control and scanning ☆`29,853`
- [lima-vm/lima](https://github.com/lima-vm/lima) — Linux virtual machines, with a focus on running containers ☆`22,570`
- [containerd/containerd](https://github.com/containerd/containerd) — An open and reliable container runtime ☆`21,562`
- [google/cadvisor](https://github.com/google/cadvisor) — Reports resource use of running containers ☆`19,566`
- [opencontainers/runc](https://github.com/opencontainers/runc) — Runs containers from an OCI bundle ☆`13,604`
- [distribution/distribution](https://github.com/distribution/distribution) — Stores and serves OCI container images ☆`10,714`
- [ko-build/ko](https://github.com/ko-build/ko) — Build and deploy Go applications ☆`8,598`
- [nicholas-fedor/watchtower](https://github.com/nicholas-fedor/watchtower) — Automate Docker container image updates ☆`4,948`
- [s0rg/decompose](https://github.com/s0rg/decompose) — Reverse-engineering tool for docker environments ☆`144`
- [x1unix/docker-go-mingw](https://github.com/x1unix/docker-go-mingw) — Docker for Go with MinGW toolchain ☆`56`

<a id="devops--build--devops-utilities"></a>
**DevOps Utilities**

- [grafana/grafana](https://github.com/grafana/grafana) — Dashboards for metrics, logs, and traces ☆`78,471`
- [go-gitea/gitea](https://github.com/go-gitea/gitea) — Self-hosted Git service ☆`59,494`
- [aquasecurity/trivy](https://github.com/aquasecurity/trivy) — Finds vulnerabilities and secrets in images and repos ☆`40,053`
- [grafana/loki](https://github.com/grafana/loki) — Like Prometheus, but for logs. ☆`29,364`
- [influxdata/telegraf](https://github.com/influxdata/telegraf) — Collects metrics, logs, and events ☆`17,938`
- [TwiN/gatus](https://github.com/TwiN/gatus) — Developer-oriented status page with alerting ☆`13,050`
- [open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector) — OpenTelemetry Collector ☆`7,834`
- [fleetdm/fleet](https://github.com/fleetdm/fleet) — Open device management ☆`7,313`
- [bitfield/script](https://github.com/bitfield/script) — Making it easy to write shell-like scripts in Go ☆`7,050`
- [grafana/tempo](https://github.com/grafana/tempo) — Stores distributed traces ☆`5,610`
- [taubyte/tau](https://github.com/taubyte/tau) — Fullstack Workspace for Humans & Machines ☆`5,178`
- [megaease/easeprobe](https://github.com/megaease/easeprobe) — Service health monitoring tool ☆`2,298`
- [gabrie30/ghorg](https://github.com/gabrie30/ghorg) — Clone entire GitHub orgs ☆`2,175`
- [ajvb/kala](https://github.com/ajvb/kala) — Modern Job Scheduler ☆`2,157`
- [yusufcanb/tlm](https://github.com/yusufcanb/tlm) — Local CLI Copilot, powered by Ollama. ☆`1,488`
- [ovh/utask](https://github.com/ovh/utask) — Automation engine with YAML config ☆`1,414`
- [TimothyYe/skm](https://github.com/TimothyYe/skm) — A simple and powerful SSH keys manager ☆`1,091`
- [scaleway/scaleway-cli](https://github.com/scaleway/scaleway-cli) — Command Line Interface for Scaleway ☆`1,033`
- [alexliesenfeld/health](https://github.com/alexliesenfeld/health) — A simple and flexible health check library for Go. ☆`834`
- [kool-dev/kool](https://github.com/kool-dev/kool) — Dev to cloud web apps made easy ☆`725`
- [kevincobain2000/gobrew](https://github.com/kevincobain2000/gobrew) — Go version manager without root ☆`431`
- [appleboy/easyssh-proxy](https://github.com/appleboy/easyssh-proxy) — Simple SSH protocol implementation ☆`348`
- [xitonix/trubka](https://github.com/xitonix/trubka) — A CLI tool for Kafka ☆`337`
- [thevxn/dish](https://github.com/thevxn/dish) — A simple, remotely configurable monitoring service. ☆`279`
- [jkaninda/goma-gateway](https://github.com/jkaninda/goma-gateway) — Lightweight API gateway and proxy ☆`187`
- [datarootsio/tf-profile](https://github.com/datarootsio/tf-profile) — Profile Terraform runs ☆`162`
- [kazhuravlev/healthcheck](https://github.com/kazhuravlev/healthcheck) — Readiness probes for Kubernetes application ☆`26`

<a id="devops--build--infrastructure"></a>
**Infrastructure**

- [pulumi/pulumi](https://github.com/pulumi/pulumi) — Pulumi - Infrastructure as Code in any programming language ☆`25,980`
- [gravitational/teleport](https://github.com/gravitational/teleport) — Access gateway for servers, Kubernetes, and databases ☆`21,164`
- [hashicorp/packer](https://github.com/hashicorp/packer) — Build machine images from config ☆`15,843`
- [pomerium/pomerium](https://github.com/pomerium/pomerium) — Pomerium is an identity and context-aware access proxy. ☆`5,129`
- [peak/s5cmd](https://github.com/peak/s5cmd) — Parallel S3 and local filesystem execution tool. ☆`4,250`
- [aptly-dev/aptly](https://github.com/aptly-dev/aptly) — aptly - Debian repository management tool ☆`2,895`
- [KusionStack/kusion](https://github.com/KusionStack/kusion) — Declarative platform orchestrator ☆`1,321`
- [oxyno-zeta/s3-proxy](https://github.com/oxyno-zeta/s3-proxy) — S3 reverse proxy with auth ☆`499`

<a id="devops--build--kubernetes"></a>
**Kubernetes**

- [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) — Production-Grade Container Scheduling and Management ☆`128,946`
- [istio/istio](https://github.com/istio/istio) — Connect, secure, control, and observe services. ☆`38,563`
- [derailed/k9s](https://github.com/derailed/k9s) — Kubernetes CLI To Manage Your Clusters In Style! ☆`35,215`
- [k3s-io/k3s](https://github.com/k3s-io/k3s) — Lightweight Kubernetes ☆`34,667`
- [kubernetes/minikube](https://github.com/kubernetes/minikube) — Run Kubernetes locally ☆`32,289`
- [helm/helm](https://github.com/helm/helm) — The Kubernetes Package Manager ☆`30,605`
- [cilium/cilium](https://github.com/cilium/cilium) — eBPF-based Networking, Security, and Observability ☆`25,960`
- [argoproj/argo-cd](https://github.com/argoproj/argo-cd) — Declarative Continuous Deployment for Kubernetes ☆`24,764`
- [kubernetes/kops](https://github.com/kubernetes/kops) — Installs and upgrades Kubernetes clusters ☆`16,720`
- [GoogleContainerTools/skaffold](https://github.com/GoogleContainerTools/skaffold) — Easy and Repeatable Kubernetes Development ☆`15,925`
- [kubernetes-sigs/kind](https://github.com/kubernetes-sigs/kind) — Kubernetes IN Docker - local clusters for testing Kubernetes ☆`15,671`
- [kubernetes-sigs/kustomize](https://github.com/kubernetes-sigs/kustomize) — Customization of kubernetes YAML configurations ☆`12,227`
- [kubeshark/kubeshark](https://github.com/kubeshark/kubeshark) — API traffic analyzer for Kubernetes ☆`12,158`
- [linkerd/linkerd2](https://github.com/linkerd/linkerd2) — Service mesh for Kubernetes ☆`11,562`
- [flannel-io/flannel](https://github.com/flannel-io/flannel) — Network fabric for containers ☆`9,574`
- [getanteon/anteon](https://github.com/getanteon/anteon) — eBPF Kubernetes monitoring tool ☆`8,510`
- [kubevela/kubevela](https://github.com/kubevela/kubevela) — The Modern Application Platform. ☆`7,934`
- [kubernetes-sigs/metrics-server](https://github.com/kubernetes-sigs/metrics-server) — Container metrics for Kubernetes autoscaling ☆`6,801`
- [k3d-io/k3d](https://github.com/k3d-io/k3d) — Little helper to run CNCF's k3s in Docker ☆`6,636`
- [stefanprodan/podinfo](https://github.com/stefanprodan/podinfo) — Go microservice template for Kubernetes ☆`6,056`
- [stern/stern](https://github.com/stern/stern) — ⎈ Multi pod and container log tailing for Kubernetes ☆`4,935`
- [apecloud/kubeblocks](https://github.com/apecloud/kubeblocks) — Kubernetes operator for databases ☆`3,179`
- [kubenetworks/kubevpn](https://github.com/kubenetworks/kubevpn) — Connect to Kubernetes cluster network ☆`1,369`
- [abahmed/kwatch](https://github.com/abahmed/kwatch) — Watches Kubernetes and reports what broke, why, and what to do ☆`1,025`

<a id="devops--build--load-testing"></a>
**Load Testing**

- [grafana/k6](https://github.com/grafana/k6) — A modern load testing tool, using Go and JavaScript ☆`32,479`
- [tsenart/vegeta](https://github.com/tsenart/vegeta) — HTTP load testing tool and library. It's over 9000! ☆`25,261`
- [codesenberg/bombardier](https://github.com/codesenberg/bombardier) — Fast cross-platform HTTP benchmarking tool written in Go ☆`6,860`
- [rogerwelin/cassowary](https://github.com/rogerwelin/cassowary) — Modern cross-platform HTTP load-testing tool written in Go ☆`810`
## Email

- [axllent/mailpit](https://github.com/axllent/mailpit) — An email and SMTP testing tool with API for developers ☆`11,126`
- [foxcpp/maddy](https://github.com/foxcpp/maddy) — Composable all-in-one mail server. ☆`6,145`
- [mjl-/mox](https://github.com/mjl-/mox) — Modern secure mail server ☆`5,990`
- [matcornic/hermes](https://github.com/matcornic/hermes) — Clean HTML email generator ☆`3,049`
- [AfterShip/email-verifier](https://github.com/AfterShip/email-verifier) — Email verification without sending emails ☆`1,669`
- [wneessen/go-mail](https://github.com/wneessen/go-mail) — Easy to use, yet comprehensive library for sending mails with Go ☆`1,516`
- [sendgrid/sendgrid-go](https://github.com/sendgrid/sendgrid-go) — The Official Twilio SendGrid Golang API Library ☆`1,063`
- [mailgun/mailgun-go](https://github.com/mailgun/mailgun-go) — Go library for the Mailgun API. ☆`743`
- [xhit/go-simple-mail](https://github.com/xhit/go-simple-mail) — Simple mail sending with TLS/SSL ☆`699`
- [emersion/go-message](https://github.com/emersion/go-message) — Internet Message Format library ☆`461`
- [vanng822/go-premailer](https://github.com/vanng822/go-premailer) — Inline CSS for HTML mail ☆`209`
- [toorop/go-dkim](https://github.com/toorop/go-dkim) — DKIM package for golang ☆`99`
- [dimuska139/go-email-normalizer](https://github.com/dimuska139/go-email-normalizer) — Normalize email addresses ☆`79`
- [valord577/mailx](https://github.com/valord577/mailx) — A library that makes it easier to send email via SMTP. ☆`23`
## Finance & Blockchain


<a id="finance--blockchain--blockchain"></a>
**Blockchain**

- [ethereum/go-ethereum](https://github.com/ethereum/go-ethereum) — Go implementation of the Ethereum protocol ☆`51,505`
- [hyperledger/fabric](https://github.com/hyperledger/fabric) — Permissioned distributed ledger ☆`16,793`
- [ipfs/kubo](https://github.com/ipfs/kubo) — IPFS daemon with CLI, HTTP gateway, and RPC ☆`17,196`
- [lightningnetwork/lnd](https://github.com/lightningnetwork/lnd) — Lightning Network Daemon ☆`8,221`
- [cosmos/cosmos-sdk](https://github.com/cosmos/cosmos-sdk) — Framework for customizable interoperable blockchains ☆`7,094`
- [solana-foundation/solana-go](https://github.com/solana-foundation/solana-go) — Go SDK library and RPC client for the Solana Blockchain ☆`1,586`
- [gnolang/gno](https://github.com/gnolang/gno) — Interpreted Go virtual machine ☆`1,096`
- [cometbft/cometbft](https://github.com/cometbft/cometbft) — Byzantine fault-tolerant consensus ☆`944`
- [ChainSafe/gossamer](https://github.com/ChainSafe/gossamer) — Go Implementation of the Polkadot Host ☆`455`

<a id="finance--blockchain--financial"></a>
**Financial**

- [shopspring/decimal](https://github.com/shopspring/decimal) — Arbitrary-precision fixed-point decimal numbers in Go ☆`7,537`
- [achannarasappa/ticker](https://github.com/achannarasappa/ticker) — Terminal stock and crypto tracker ☆`6,278`
- [Rhymond/go-money](https://github.com/Rhymond/go-money) — Go implementation of Fowler's Money pattern ☆`1,915`
- [c9s/bbgo](https://github.com/c9s/bbgo) — The modern cryptocurrency trading bot framework written in Go. ☆`1,682`
- [formancehq/ledger](https://github.com/formancehq/ledger) — The programmable open source core ledger for fintech ☆`1,502`
- [bojanz/currency](https://github.com/bojanz/currency) — Currency handling for Go. ☆`643`
- [moov-io/ach](https://github.com/moov-io/ach) — ACH file reader, writer, validator ☆`575`
- [invopop/gobl](https://github.com/invopop/gobl) — Go Business Language ☆`324`
- [govalues/decimal](https://github.com/govalues/decimal) — Correctly rounded decimals for Go ☆`251`
- [quagmt/udecimal](https://github.com/quagmt/udecimal) — High-precision decimal library ☆`203`
- [jovandeginste/payme](https://github.com/jovandeginste/payme) — QR code generator (ASCII & PNG) for SEPA payments ☆`92`
- [jokruger/dec128](https://github.com/jokruger/dec128) — 128-bit fixed-point decimal with SQL NUMERIC semantics ☆`55`
- [nikolaydubina/fpmoney](https://github.com/nikolaydubina/fpmoney) — Fixed-Point Decimal Money ☆`36`
- [nikolaydubina/fpdecimal](https://github.com/nikolaydubina/fpdecimal) — Fixed-Point Decimals ☆`34`
- [govalues/money](https://github.com/govalues/money) — Correctly rounded monetary amounts and exchange rates for Go ☆`57`

<a id="finance--blockchain--payment-apis"></a>
**Payment APIs**

- [stripe/stripe-go](https://github.com/stripe/stripe-go) — Stripe API library for Go ☆`2,659`
- [plutov/paypal](https://github.com/plutov/paypal) — Golang client for PayPal REST API ☆`778`
- [brunovenceslau/ynab.go](https://github.com/brunovenceslau/ynab.go) — Client for YNAB API ☆`79`
## GUI & Desktop


<a id="gui--desktop--gui"></a>
**GUI**

- [fyne-io/fyne](https://github.com/fyne-io/fyne) — Cross platform GUI toolkit in Go inspired by Material Design ☆`28,874`
- [webview/webview](https://github.com/webview/webview) — Tiny webview library for Go ☆`14,352`
- [go-vgo/robotgo](https://github.com/go-vgo/robotgo) — Cross-platform RPA and GUI automation ☆`10,914`
- [maxence-charriere/go-app](https://github.com/maxence-charriere/go-app) — Build progressive web apps with Go and WASM ☆`8,989`
- [progrium/darwinkit](https://github.com/progrium/darwinkit) — Native Mac APIs for Go. Previously known as MacDriver ☆`5,443`
- [cogentcore/core](https://github.com/cogentcore/core) — Powerful GUI framework for Go ☆`2,357`
- [gotk3/gotk3](https://github.com/gotk3/gotk3) — Go bindings for GTK3 ☆`2,212`
- [roblillack/spot](https://github.com/roblillack/spot) — React-like desktop GUI toolkit for Go ☆`1,248`
- [ncruces/zenity](https://github.com/ncruces/zenity) — Zenity dialogs for Golang, Windows, macOS ☆`935`
- [energye/energy](https://github.com/energye/energy) — CEF-based GUI framework ☆`622`
- [AllenDang/cimgui-go](https://github.com/AllenDang/cimgui-go) — Auto generated Go wrapper for Dear ImGui via cimgui ☆`544`
- [richardwilkes/unison](https://github.com/richardwilkes/unison) — Unified GUI toolkit for Go ☆`356`

<a id="gui--desktop--windows"></a>
**Windows**

- [gonutz/d3d9](https://github.com/gonutz/d3d9) — Direct3D9 wrapper for Go. ☆`165`
## Game Development


<a id="game-development--game-engines"></a>
**Game Engines**

- [hajimehoshi/ebiten](https://github.com/hajimehoshi/ebiten) — A dead simple 2D game engine for Go ☆`13,687`
- [topfreegames/pitaya](https://github.com/topfreegames/pitaya) — Game server with clustering support ☆`2,859`
- [xiaonanln/goworld](https://github.com/xiaonanln/goworld) — Distributed game server engine ☆`2,721`
- [gen2brain/raylib-go](https://github.com/gen2brain/raylib-go) — Go bindings for raylib ☆`2,587`
- [oakmound/oak](https://github.com/oakmound/oak) — A pure Go game engine ☆`1,668`
- [gopxl/pixel](https://github.com/gopxl/pixel) — A hand-crafted 2D game library in Go. ☆`392`
- [ungerik/go3d](https://github.com/ungerik/go3d) — A performance oriented 2D/3D math package for Go ☆`345`
- [mlange-42/ark](https://github.com/mlange-42/ark) — Ark -- Archetype-based Entity Component System (ECS) for Go. ☆`313`
- [kelindar/tile](https://github.com/kelindar/tile) — 2D grid engine for games ☆`227`
- [andygeiss/ecs](https://github.com/andygeiss/ecs) — Entity Component System for games ☆`177`
- [gonutz/prototype](https://github.com/gonutz/prototype) — 2D game prototyping framework ☆`109`
- [s0rg/fantasyname](https://github.com/s0rg/fantasyname) — RinkWorks fantasy name generator for golang ☆`44`
- [s0rg/grid](https://github.com/s0rg/grid) — Generic 2D grid ☆`27`

<a id="game-development--opengl"></a>
**OpenGL**

- [go-gl/glfw](https://github.com/go-gl/glfw) — Go bindings for GLFW 3 ☆`1,695`
- [go-gl/gl](https://github.com/go-gl/gl) — Go bindings for OpenGL (generated via glow) ☆`1,210`
## Geospatial

- [tidwall/tile38](https://github.com/tidwall/tile38) — Real-time Geospatial and Geofencing ☆`9,763`
- [golang/geo](https://github.com/golang/geo) — S2 geometry library in Go ☆`1,856`
- [consbio/mbtileserver](https://github.com/consbio/mbtileserver) — MBTiles server in Go ☆`796`
- [paulmach/osm](https://github.com/paulmach/osm) — OpenStreetMap data library ☆`471`
- [uber/h3-go](https://github.com/uber/h3-go) — H3 hexagonal geospatial indexing ☆`462`
- [airbusgeo/godal](https://github.com/airbusgeo/godal) — GDAL wrapper for Go ☆`184`
- [peterstace/simplefeatures](https://github.com/peterstace/simplefeatures) — OpenGIS Simple Feature implementation ☆`176`
## Go Tooling


<a id="go-tooling--compilers"></a>
**Compilers**

- [gopherjs/gopherjs](https://github.com/gopherjs/gopherjs) — A compiler from Go to JavaScript for running Go code in a browser ☆`13,207`
- [yassinebenaid/bunster](https://github.com/yassinebenaid/bunster) — Compile shell scripts to static binaries. ☆`2,680`
- [go2hx/go2hx](https://github.com/go2hx/go2hx) — Import Go libraries in Haxe ☆`156`

<a id="go-tooling--editor-plugins"></a>
**Editor Plugins**

- [fatih/vim-go](https://github.com/fatih/vim-go) — Go development plugin for Vim ☆`16,220`
- [visualfc/liteide](https://github.com/visualfc/liteide) — LiteIDE is a simple, open source, cross-platform Go IDE. ☆`7,777`
- [nsf/gocode](https://github.com/nsf/gocode) — An autocompletion daemon for the Go programming language ☆`4,982`
- [golang/vscode-go](https://github.com/golang/vscode-go) — Go extension for Visual Studio Code ☆`4,283`
- [dominikh/go-mode.el](https://github.com/dominikh/go-mode.el) — Emacs mode for the Go programming language ☆`1,459`
- [incu6us/goimports-reviser](https://github.com/incu6us/goimports-reviser) — Imports sorting and code formatting tool ☆`720`

<a id="go-tooling--generate-tools"></a>
**Generate Tools**

- [xuri/xgen](https://github.com/xuri/xgen) — XSD parser and code generator ☆`426`
- [kazhuravlev/options-gen](https://github.com/kazhuravlev/options-gen) — Codegen for functional options in go projects ☆`111`
- [g4s8/envdoc](https://github.com/g4s8/envdoc) — Go tool to generate documentation for environment variables ☆`101`

<a id="go-tooling--go-tools"></a>
**Go Tools**

- [go-delve/delve](https://github.com/go-delve/delve) — Delve is a debugger for the Go programming language. ☆`24,986`
- [go-swagger/go-swagger](https://github.com/go-swagger/go-swagger) — Swagger 2.0 implementation for go ☆`10,006`
- [ondrajz/go-callvis](https://github.com/ondrajz/go-callvis) — Visualize call graph of a Go program using Graphviz ☆`6,525`
- [Zxilly/go-size-analyzer](https://github.com/Zxilly/go-size-analyzer) — Analyze compiled Go binary size ☆`2,198`
- [safedep/vet](https://github.com/safedep/vet) — Protect against malicious open source packages ☆`1,126`
- [pointlander/peg](https://github.com/pointlander/peg) — PEG parser generator for Go ☆`1,122`
- [janpfeifer/gonb](https://github.com/janpfeifer/gonb) — Go notebook kernel for Jupyter ☆`1,054`
- [alajmo/sake](https://github.com/alajmo/sake) — Task runner for local and remote hosts ☆`754`
- [goccmack/gocc](https://github.com/goccmack/gocc) — Parser and scanner generator ☆`665`
- [iyashjayesh/monigo](https://github.com/iyashjayesh/monigo) — Performance monitoring library ☆`413`
- [becheran/roumon](https://github.com/becheran/roumon) — Universal goroutine monitor using pprof and termui ☆`237`
- [bitfield/gotestdox](https://github.com/bitfield/gotestdox) — A tool for formatting Go test results as readable documentation ☆`205`
- [ahmedakef/gotutor](https://github.com/ahmedakef/gotutor) — Online Go Debugger & Visualizer ☆`90`
- [bobg/modver](https://github.com/bobg/modver) — a tool that helps you obey semantic versioning rules in your Go module ☆`23`
- [bobg/decouple](https://github.com/bobg/decouple) — find overspecified function parameters in Go code ☆`37`
## Hardware & IoT


<a id="hardware--iot--hardware"></a>
**Hardware**

- [shirou/gopsutil](https://github.com/shirou/gopsutil) — psutil for golang ☆`11,945`
- [arduino/arduino-cli](https://github.com/arduino/arduino-cli) — Arduino command line tool ☆`5,107`
- [jaypipes/ghw](https://github.com/jaypipes/ghw) — Go HardWare discovery/inspection library ☆`1,878`
- [zcalusic/sysinfo](https://github.com/zcalusic/sysinfo) — Linux system information library ☆`582`

<a id="hardware--iot--iot"></a>
**IoT**

- [hybridgroup/gobot](https://github.com/hybridgroup/gobot) — Robotics and IoT framework ☆`9,503`
- [lf-edge/ekuiper](https://github.com/lf-edge/ekuiper) — Lightweight data stream processing engine for IoT edge ☆`1,756`
- [rulego/rulego](https://github.com/rulego/rulego) — Lightweight rule engine framework ☆`1,642`
- [Edgenesis/shifu](https://github.com/Edgenesis/shifu) — Kubernetes-native IoT gateway ☆`1,435`
- [e154/smart-home](https://github.com/e154/smart-home) — software package for automation ☆`101`
- [maxatome/go-vitotrol](https://github.com/maxatome/go-vitotrol) — golang client library to Viessmann Vitotrol web service ☆`24`
## Networking


<a id="networking--consensus"></a>
**Consensus**

- [hashicorp/raft](https://github.com/hashicorp/raft) — Golang implementation of the Raft consensus protocol ☆`9,184`
- [etcd-io/raft](https://github.com/etcd-io/raft) — Raft library for maintaining a replicated state machine ☆`1,164`
- [vadiminshakov/committer](https://github.com/vadiminshakov/committer) — 2PC and 3PC protocols for Go ☆`45`

<a id="networking--dns"></a>
**DNS**

- [coredns/coredns](https://github.com/coredns/coredns) — CoreDNS is a DNS server that chains plugins ☆`14,488`
- [miekg/dns](https://github.com/miekg/dns) — DNS library in Go ☆`8,832`
- [0xERR0R/blocky](https://github.com/0xERR0R/blocky) — DNS ad-blocker for local networks ☆`7,293`
- [mr-karan/doggo](https://github.com/mr-karan/doggo) — Command-line DNS Client for Humans. Written in Golang ☆`4,575`
- [hashicorp/mdns](https://github.com/hashicorp/mdns) — Simple mDNS client/server library in Golang ☆`1,408`
- [semihalev/sdns](https://github.com/semihalev/sdns) — High-performance recursive DNS ☆`1,093`
- [FenkoHQ/dnsmonster](https://github.com/FenkoHQ/dnsmonster) — Passive DNS Capture and Monitoring Toolkit ☆`364`
- [joeig/go-powerdns](https://github.com/joeig/go-powerdns) — PowerDNS API client for Go (community project) ☆`106`

<a id="networking--distributed-utilities"></a>
**Distributed Utilities**

- [luraproject/lura](https://github.com/luraproject/lura) — Ultra-performant API gateway ☆`6,809`
- [chrislusf/gleam](https://github.com/chrislusf/gleam) — Distributed map/reduce in Go ☆`3,569`
- [bsm/redislock](https://github.com/bsm/redislock) — Simplified distributed locking implementation using Redis ☆`1,775`
- [k8gb-io/k8gb](https://github.com/k8gb-io/k8gb) — A cloud native Kubernetes Global Balancer ☆`1,361`
- [temporalio/sdk-go](https://github.com/temporalio/sdk-go) — Temporal Go SDK ☆`1,008`
- [AppsFlyer/go-sundheit](https://github.com/AppsFlyer/go-sundheit) — Health checks library for Go ☆`561`
- [tarmac-project/tarmac](https://github.com/tarmac-project/tarmac) — Functions as Monolith or Microservices ☆`345`
- [capillariesio/capillaries](https://github.com/capillariesio/capillaries) — Distributed batch data processing framework ☆`74`
- [pdupub/go-pdu](https://github.com/pdupub/go-pdu) — An PDU implementation in Go ☆`50`
- [mbrostami/consistenthash](https://github.com/mbrostami/consistenthash) — Consistent hashing implementation ☆`35`

<a id="networking--http--proxy"></a>
**HTTP & Proxy**

- [valyala/fasthttp](https://github.com/valyala/fasthttp) — Fast HTTP package for Go ☆`23,522`
- [elazarl/goproxy](https://github.com/elazarl/goproxy) — An HTTP proxy library for Go ☆`6,782`
- [wzshiming/httpproxy](https://github.com/wzshiming/httpproxy) — HTTP proxy handler and dialer ☆`33`

<a id="networking--http-clients"></a>
**HTTP Clients**

- [go-resty/resty](https://github.com/go-resty/resty) — Simple HTTP, REST, and SSE client library for Go ☆`11,832`
- [imroc/req](https://github.com/imroc/req) — Simple Go HTTP client with Black Magic ☆`4,879`
- [gojek/heimdall](https://github.com/gojek/heimdall) — An enhanced HTTP client for Go ☆`2,776`
- [hashicorp/go-retryablehttp](https://github.com/hashicorp/go-retryablehttp) — Retryable HTTP client in Go ☆`2,365`
- [bogdanfinn/tls-client](https://github.com/bogdanfinn/tls-client) — HTTP client with TLS fingerprint spoofing ☆`1,965`
- [dghubble/sling](https://github.com/dghubble/sling) — A Go HTTP client library for creating and sending API requests ☆`1,719`
- [gophertools/requests](https://github.com/gophertools/requests) — HTTP requests for Gophers ☆`1,672`
- [Noooste/azuretls-client](https://github.com/Noooste/azuretls-client) — HTTP client to spoof TLS/JA3 fingerprint ☆`475`
- [opus-domini/fast-shot](https://github.com/opus-domini/fast-shot) — Fluent HTTP client for Go ☆`128`
- [NdoleStudio/go-otelroundtripper](https://github.com/NdoleStudio/go-otelroundtripper) — OpenTelemetry metrics for HTTP clients ☆`88`
- [go-zoox/fetch](https://github.com/go-zoox/fetch) — Powerful HTTP client for Go ☆`91`
- [rezmoss/axios4go](https://github.com/rezmoss/axios4go) — Axios-inspired HTTP client ☆`39`
- [lib4u/fake-useragent](https://github.com/lib4u/fake-useragent) — Current real-world user-agent faker for HTTP clients ☆`19`

<a id="networking--servers"></a>
**Servers**

- [caddyserver/caddy](https://github.com/caddyserver/caddy) — Multi-platform web server with HTTPS ☆`80,020`
- [etcd-io/etcd](https://github.com/etcd-io/etcd) — Distributed key-value store ☆`52,700`
- [drakkan/sftpgo](https://github.com/drakkan/sftpgo) — Full-featured SFTP/FTP/HTTP server ☆`12,902`
- [adnanh/webhook](https://github.com/adnanh/webhook) — Lightweight webhook server ☆`12,250`
- [roadrunner-server/roadrunner](https://github.com/roadrunner-server/roadrunner) — High-performance PHP application server ☆`8,523`
- [easegress-io/easegress](https://github.com/easegress-io/easegress) — A Cloud Native traffic orchestration system. (CNCF Project) ☆`5,867`
- [charmbracelet/wish](https://github.com/charmbracelet/wish) — Make SSH apps, just like that! ☆`5,627`
- [flipt-io/flipt](https://github.com/flipt-io/flipt) — Enterprise-ready, Git native feature management solution ☆`4,959`
- [getfider/fider](https://github.com/getfider/fider) — Open platform to collect and prioritize feedback ☆`4,668`
- [xyproto/algernon](https://github.com/xyproto/algernon) — Web server with Lua and Markdown ☆`3,030`
- [openflagr/flagr](https://github.com/openflagr/flagr) — Feature flagging and A/B testing ☆`2,617`
- [thomaspoignant/go-feature-flag](https://github.com/thomaspoignant/go-feature-flag) — Open source feature flag solution ☆`2,156`
- [msoap/shell2http](https://github.com/msoap/shell2http) — Executing shell commands via HTTP server ☆`1,519`
- [openrundev/openrun](https://github.com/openrundev/openrun) — Open source Cloud Run alternative ☆`1,010`
- [webhookx-io/webhookx](https://github.com/webhookx-io/webhookx) — The Next-Generation Webhooks Gateway. ☆`301`
- [blind-oracle/cortex-tenant](https://github.com/blind-oracle/cortex-tenant) — Prometheus proxy with tenant ID injection ☆`143`
- [baalimago/wd-41](https://github.com/baalimago/wd-41) — Web-Development 41, a static web server with live-reload ☆`153`
- [42atomys/webhooked](https://github.com/42atomys/webhooked) — A webhook receiver on steroids. ☆`43`

<a id="networking--network-utilities"></a>
**Network Utilities**

- [fortio/fortio](https://github.com/fortio/fortio) — Load testing and echo server ☆`3,741`
- [hashicorp/go-getter](https://github.com/hashicorp/go-getter) — Download files from URLs ☆`1,829`
- [TimothyYe/godns](https://github.com/TimothyYe/godns) — Dynamic DNS client for multiple providers ☆`1,788`
- [cavaliergopher/grab](https://github.com/cavaliergopher/grab) — Download manager package ☆`1,486`
- [schollz/peerdiscovery](https://github.com/schollz/peerdiscovery) — Cross-platform local peer discovery ☆`678`
- [fclairamb/ftpserverlib](https://github.com/fclairamb/ftpserverlib) — FTP server library for Go ☆`480`
- [skibish/ddns](https://github.com/skibish/ddns) — Personal DDNS client with Digital Ocean Networking DNS as backend. ☆`268`
- [assafmo/joincap](https://github.com/assafmo/joincap) — Merge pcap files ☆`218`
- [gaissmai/bart](https://github.com/gaissmai/bart) — Balanced routing table ☆`178`
- [c-robinson/iplib](https://github.com/c-robinson/iplib) — A library for working with IP addresses and networks in Go ☆`153`
- [alegrey91/fwdctl](https://github.com/alegrey91/fwdctl) — Manage IPTables forwards via CLI ☆`72`

<a id="networking--p2p--torrent"></a>
**P2P & Torrent**

- [anacrolix/torrent](https://github.com/anacrolix/torrent) — Full-featured BitTorrent client package and utilities ☆`6,144`
- [dragonflyoss/dragonfly](https://github.com/dragonflyoss/dragonfly) — P2P-based container image distribution ☆`3,376`
- [cenkalti/rain](https://github.com/cenkalti/rain) — BitTorrent client and library in Go ☆`1,150`
- [anacrolix/dht](https://github.com/anacrolix/dht) — DHT for BitTorrent ☆`363`

<a id="networking--protocols"></a>
**Protocols**

- [pion/webrtc](https://github.com/pion/webrtc) — Pure Go implementation of the WebRTC API ☆`16,944`
- [quic-go/quic-go](https://github.com/quic-go/quic-go) — A production-ready QUIC implementation in pure Go ☆`11,873`
- [google/gopacket](https://github.com/google/gopacket) — Provides packet processing capabilities for Go ☆`6,799`
- [osrg/gobgp](https://github.com/osrg/gobgp) — BGP implemented in the Go Programming Language ☆`4,126`
- [lxzan/gws](https://github.com/lxzan/gws) — Fast websocket server and client ☆`1,811`
- [gosnmp/gosnmp](https://github.com/gosnmp/gosnmp) — An SNMP library written in Go ☆`1,262`
- [bluenviron/gortsplib](https://github.com/bluenviron/gortsplib) — RTSP client and server library for the Go programming language ☆`951`
- [ccding/go-stun](https://github.com/ccding/go-stun) — A go implementation of the STUN client (RFC 3489 and RFC 5389) ☆`721`
- [google/gnxi](https://github.com/google/gnxi) — gNXI Tools - gRPC Network Management/Operations Interface Tools ☆`288`
- [jeroenrinzema/psql-wire](https://github.com/jeroenrinzema/psql-wire) — PostgreSQL wire protocol for Go ☆`242`
- [jimlambrt/gldap](https://github.com/jimlambrt/gldap) — Build LDAP services w/ Go ☆`122`
- [soypat/natiu-mqtt](https://github.com/soypat/natiu-mqtt) — Extensible MQTT for embedded systems ☆`106`

<a id="networking--rpc"></a>
**RPC**

- [grpc/grpc-go](https://github.com/grpc/grpc-go) — The Go language implementation of gRPC. HTTP/2 based RPC ☆`23,135`
- [lesismal/arpc](https://github.com/lesismal/arpc) — Two-way RPC with broadcast support ☆`1,090`
- [ybbus/jsonrpc](https://github.com/ybbus/jsonrpc) — A simple go implementation of json rpc 2.0 client over http ☆`372`
- [osamingo/jsonrpc](https://github.com/osamingo/jsonrpc) — The jsonrpc package helps implement of JSON-RPC 2.0 ☆`193`

<a id="networking--ssh--sftp"></a>
**SSH & SFTP**

- [gliderlabs/ssh](https://github.com/gliderlabs/ssh) — Easy SSH servers in Golang ☆`4,200`
- [pkg/sftp](https://github.com/pkg/sftp) — SFTP support for the go.crypto/ssh package ☆`1,672`
- [masterzen/winrm](https://github.com/masterzen/winrm) — Windows remote command library ☆`482`

<a id="networking--tcpudp-frameworks"></a>
**TCP/UDP Frameworks**

- [panjf2000/gnet](https://github.com/panjf2000/gnet) — High-performance event-loop network ☆`11,280`
- [xtaci/kcp-go](https://github.com/xtaci/kcp-go) — Reliable UDP library for Go, with error correction ☆`4,555`
- [cloudwego/netpoll](https://github.com/cloudwego/netpoll) — High-performance I/O framework ☆`4,617`
- [lesismal/nbio](https://github.com/lesismal/nbio) — High-performance network library ☆`2,756`
- [xtaci/gaio](https://github.com/xtaci/gaio) — High-performance, minimalist async-io (proactor) networking for Golang. ☆`916`
- [cheng-zhongliang/event](https://github.com/cheng-zhongliang/event) — Simple I/O event notification library wirtten in Golang ☆`119`
- [fish-tennis/gnet](https://github.com/fish-tennis/gnet) — high performance net library for game server ☆`27`

<a id="networking--vpn--tunneling"></a>
**VPN & Tunneling**

- [fatedier/frp](https://github.com/fatedier/frp) — Reverse proxy for a server behind NAT ☆`111,041`
- [juanfont/headscale](https://github.com/juanfont/headscale) — Self-hosted control server for Tailscale ☆`46,506`
- [tailscale/tailscale](https://github.com/tailscale/tailscale) — The easiest, most secure way to use WireGuard and 2FA. ☆`40,385`
- [netbirdio/netbird](https://github.com/netbirdio/netbird) — Mesh network across machines you control ☆`31,566`
- [slackhq/nebula](https://github.com/slackhq/nebula) — Overlay network for hosts you control ☆`18,603`
- [cloudflare/cloudflared](https://github.com/cloudflare/cloudflared) — Cloudflare Tunnel client ☆`16,937`
- [xjasonlyu/tun2socks](https://github.com/xjasonlyu/tun2socks) — TUN to SOCKS proxy ☆`5,607`
- [NodePassProject/nodepass](https://github.com/NodePassProject/nodepass) — Secure TCP/UDP tunneling with TLS ☆`300`
## Queues & Pub/Sub


<a id="queues--pubsub--brokers"></a>
**Brokers**

- [nats-io/nats-server](https://github.com/nats-io/nats-server) — High-performance NATS message server ☆`21,342`
- [emitter-io/emitter](https://github.com/emitter-io/emitter) — High-performance pub/sub broker ☆`4,010`
- [mochi-mqtt/server](https://github.com/mochi-mqtt/server) — Embeddable MQTT v5 broker ☆`1,971`

<a id="queues--pubsub--clients--libraries"></a>
**Clients & Libraries**

- [hibiken/asynq](https://github.com/hibiken/asynq) — Simple, reliable, and efficient distributed task queue in Go ☆`13,864`
- [IBM/sarama](https://github.com/IBM/sarama) — Sarama is a Go library for Apache Kafka. ☆`12,524`
- [centrifugal/centrifugo](https://github.com/centrifugal/centrifugo) — Scalable real-time messaging server ☆`11,073`
- [ThreeDotsLabs/watermill](https://github.com/ThreeDotsLabs/watermill) — Building event-driven applications the easy way in Go. ☆`9,983`
- [appleboy/gorush](https://github.com/appleboy/gorush) — A push notification server written in Go (Golang). ☆`8,806`
- [RichardKnop/machinery](https://github.com/RichardKnop/machinery) — Async task queue with message passing ☆`7,979`
- [nats-io/nats.go](https://github.com/nats-io/nats.go) — Golang client for NATS, the cloud native messaging system. ☆`6,826`
- [dunglas/mercure](https://github.com/dunglas/mercure) — Server-Sent Events hub ☆`5,372`
- [confluentinc/confluent-kafka-go](https://github.com/confluentinc/confluent-kafka-go) — Confluent's Apache Kafka Golang client ☆`5,177`
- [olahol/melody](https://github.com/olahol/melody) — Minimalist websocket framework for Go ☆`4,076`
- [sideshow/apns2](https://github.com/sideshow/apns2) — Apple Push Notification Service ☆`3,189`
- [lovoo/goka](https://github.com/lovoo/goka) — Kafka stream processing library ☆`2,552`
- [rabbitmq/amqp091-go](https://github.com/rabbitmq/amqp091-go) — An AMQP 0-9-1 Go client maintained by the RabbitMQ team ☆`2,046`
- [timbray/quamina](https://github.com/timbray/quamina) — Fast pattern-matching library ☆`511`
- [cskr/pubsub](https://github.com/cskr/pubsub) — A simple pubsub package for go. ☆`453`
- [jandelgado/rabtap](https://github.com/jandelgado/rabtap) — RabbitMQ wire tap and swiss army knife ☆`289`
- [mehdihadeli/Go-MediatR](https://github.com/mehdihadeli/Go-MediatR) — Mediator pattern for CQRS ☆`283`
- [goptics/varmq](https://github.com/goptics/varmq) — Zero-dep message queue library ☆`210`
- [oagudo/outbox](https://github.com/oagudo/outbox) — Transactional outbox pattern ☆`140`
- [hyperonym/ratus](https://github.com/hyperonym/ratus) — RESTful async task queue server ☆`127`
- [Protocol-Lattice/GoEventBus](https://github.com/Protocol-Lattice/GoEventBus) — High-performance Go event bus with a decision layer ☆`75`
- [jirenius/go-res](https://github.com/jirenius/go-res) — RES Service protocol library for Go ☆`70`
- [SchwarzDigits/hypermatch](https://github.com/SchwarzDigits/hypermatch) — High-performance rule matching ☆`41`
## Science

- [gonum/gonum](https://github.com/gonum/gonum) — Numeric libraries for Go ☆`8,466`
- [gonum/plot](https://github.com/gonum/plot) — Plotting and visualization ☆`2,972`
- [paulmach/orb](https://github.com/paulmach/orb) — 2D geometry types and utilities ☆`1,145`
- [madelynnblue/go-dsp](https://github.com/madelynnblue/go-dsp) — Digital Signal Processing for Go ☆`912`
- [bebop/poly](https://github.com/bebop/poly) — Synthetic biology library for Go ☆`740`
- [DavidBelicza/TextRank](https://github.com/DavidBelicza/TextRank) — TextRank summarization and keyphrase extraction ☆`225`
- [hmdsefi/gograph](https://github.com/hmdsefi/gograph) — Generic graph algorithms library ☆`151`
- [claygod/PiHex](https://github.com/claygod/PiHex) — Generate hexadecimal Pi digits ☆`20`
## Scripting


<a id="scripting--embeddable-languages"></a>
**Embeddable Languages**

- [php/frankenphp](https://github.com/php/frankenphp) — The modern PHP app server ☆`11,578`
- [expr-lang/expr](https://github.com/expr-lang/expr) — Expression evaluation for Go ☆`8,098`
- [dop251/goja](https://github.com/dop251/goja) — ECMAScript engine in pure Go ☆`7,216`
- [yuin/gopher-lua](https://github.com/yuin/gopher-lua) — Lua VM and compiler in Go ☆`7,016`
- [d5/tengo](https://github.com/d5/tengo) — Fast script language for Go ☆`3,850`
- [Shopify/go-lua](https://github.com/Shopify/go-lua) — Lua VM in Go ☆`3,469`
- [cel-expr/cel-go](https://github.com/cel-expr/cel-go) — Common Expression Language for Go ☆`3,173`
- [google/starlark-go](https://github.com/google/starlark-go) — Starlark config language in Go ☆`2,807`
- [metacall/core](https://github.com/metacall/core) — Polyglot programming runtime ☆`1,835`
- [wa-lang/wa](https://github.com/wa-lang/wa) — The Wa Programming Language ☆`1,771`
- [mattn/anko](https://github.com/mattn/anko) — Scriptable interpreter in Go ☆`1,588`
- [PaesslerAG/gval](https://github.com/PaesslerAG/gval) — Expression evaluation in Go ☆`820`
- [ichiban/prolog](https://github.com/ichiban/prolog) — Prolog scripting engine for Go ☆`742`
- [aarzilli/golua](https://github.com/aarzilli/golua) — Lua C API bindings for Go ☆`701`
- [1set/starlet](https://github.com/1set/starlet) — Starlark wrapper with batteries ☆`51`

<a id="scripting--code-generators"></a>
**Code Generators**

- [oapi-codegen/oapi-codegen](https://github.com/oapi-codegen/oapi-codegen) — Generate Go code from OpenAPI 3 specs ☆`8,688`
- [dave/jennifer](https://github.com/dave/jennifer) — Code generator for Go ☆`3,642`
- [hexdigest/gowrap](https://github.com/hexdigest/gowrap) — Generate interface decorators ☆`1,342`
- [abice/go-enum](https://github.com/abice/go-enum) — Enum generator for Go ☆`963`
- [jmattheis/goverter](https://github.com/jmattheis/goverter) — Generate type-safe converters ☆`891`
- [rjeczalik/interfaces](https://github.com/rjeczalik/interfaces) — Code generation tools for Go ☆`431`
- [switchupcb/copygen](https://github.com/switchupcb/copygen) — Copy values between types ☆`406`
- [reedom/convergen](https://github.com/reedom/convergen) — Type-to-type copy code generator ☆`51`
## Security


<a id="security--certificates"></a>
**Certificates**

- [go-acme/lego](https://github.com/go-acme/lego) — Let's Encrypt/ACME client and library written in Go ☆`10,074`
- [smallstep/certificates](https://github.com/smallstep/certificates) — Private certificate authority and ACME server ☆`9,136`
- [caddyserver/certmagic](https://github.com/caddyserver/certmagic) — Automatic HTTPS certificate management ☆`5,625`
- [tg123/go-htpasswd](https://github.com/tg123/go-htpasswd) — Apache htpasswd Parser for Go. ☆`50`
- [adrianosela/sslmgr](https://github.com/adrianosela/sslmgr) — SSL certificate abstraction ☆`33`

<a id="security--cryptography"></a>
**Cryptography**

- [FiloSottile/age](https://github.com/FiloSottile/age) — Simple encryption tool ☆`24,763`
- [authzed/spicedb](https://github.com/authzed/spicedb) — Zanzibar-inspired permissions DB ☆`7,265`
- [rfjakob/gocryptfs](https://github.com/rfjakob/gocryptfs) — Encrypted overlay filesystem written in Go ☆`4,823`
- [awnumar/memguard](https://github.com/awnumar/memguard) — Software sandbox for storage of sensitive information in memory. ☆`2,771`
- [cossacklabs/themis](https://github.com/cossacklabs/themis) — Cryptographic framework for data protection ☆`1,984`
- [dromara/dongle](https://github.com/dromara/dongle) — A simple, semantic and developer-friendly crypto package for golang ☆`1,104`
- [anatol/booster](https://github.com/anatol/booster) — Fast and secure initramfs generator ☆`695`
- [kevinburke/nacl](https://github.com/kevinburke/nacl) — Pure Go implementation of the NaCL set of API's ☆`552`
- [ssh-vault/ssh-vault](https://github.com/ssh-vault/ssh-vault) — encrypt/decrypt using ssh keys ☆`512`
- [number571/go-peer](https://github.com/number571/go-peer) — Secure decentralized networking ☆`326`
- [lingrino/vaku](https://github.com/lingrino/vaku) — Extended Vault API and CLI ☆`161`
- [anatol/luks.go](https://github.com/anatol/luks.go) — Pure Golang library to manage LUKS partitions ☆`100`
- [zitadel/passwap](https://github.com/zitadel/passwap) — Unified password hashing ☆`79`
- [andskur/argon2-hashing](https://github.com/andskur/argon2-hashing) — Argon2 password hashing ☆`25`

<a id="security--waf--protection"></a>
**WAF & Protection**

- [Ullaakut/cameradar](https://github.com/Ullaakut/cameradar) — Cameradar hacks its way into RTSP videosurveillance cameras ☆`5,418`
- [corazawaf/coraza](https://github.com/corazawaf/coraza) — ModSecurity-compatible WAF in Go ☆`4,083`
- [mojocn/base64Captcha](https://github.com/mojocn/base64Captcha) — captcha of base64 image string ☆`2,363`
- [unrolled/secure](https://github.com/unrolled/secure) — HTTP middleware for Go that facilitates some quick security wins. ☆`2,361`
- [beelzebub-labs/beelzebub](https://github.com/beelzebub-labs/beelzebub) — AI-powered honeypot framework ☆`2,284`
- [securitybunker/databunker](https://github.com/securitybunker/databunker) — Secure vault for PII/PHI/KYC records ☆`1,499`
- [cossacklabs/acra](https://github.com/cossacklabs/acra) — Database security proxy ☆`1,501`
- [hillu/go-yara](https://github.com/hillu/go-yara) — Go bindings for YARA ☆`390`
- [steambap/captcha](https://github.com/steambap/captcha) — Easy captcha library ☆`163`

<a id="security--zero-trust"></a>
**Zero Trust**

- [sigstore/cosign](https://github.com/sigstore/cosign) — Code signing and transparency for containers and binaries ☆`6,506`
- [openziti/ziti](https://github.com/openziti/ziti) — Zero trust networking platform ☆`4,526`
- [spiffe/spire](https://github.com/spiffe/spire) — The SPIFFE Runtime Environment ☆`2,651`
- [philips-labs/spiffe-vault](https://github.com/philips-labs/spiffe-vault) — SPIFFE plus Vault for secretless authentication ☆`101`
## Testing & Quality


<a id="testing--quality--benchmarks"></a>
**Benchmarks**

- [smallnest/go-web-framework-benchmark](https://github.com/smallnest/go-web-framework-benchmark) — Web framework benchmarks ☆`2,129`
- [alecthomas/go_serialization_benchmarks](https://github.com/alecthomas/go_serialization_benchmarks) — Serialization benchmarks for Go ☆`1,624`
- [SimonWaldherr/golang-benchmarks](https://github.com/SimonWaldherr/golang-benchmarks) — Go(lang) benchmarks - (measure the speed of golang) ☆`144`

<a id="testing--quality--code-analysis"></a>
**Code Analysis**

- [golangci/golangci-lint](https://github.com/golangci/golangci-lint) — Fast linters runner for Go ☆`19,570`
- [boyter/scc](https://github.com/boyter/scc) — Fast code counter and stats ☆`8,925`
- [revive-lint/revive](https://github.com/revive-lint/revive) — Fast, extensible Go linter ☆`5,575`
- [kisielk/errcheck](https://github.com/kisielk/errcheck) — errcheck checks that you checked errors. ☆`2,536`
- [go-critic/go-critic](https://github.com/go-critic/go-critic) — The most opinionated Go source code linter for code audit. ☆`2,084`
- [daveshanley/vacuum](https://github.com/daveshanley/vacuum) — Fast OpenAPI linter ☆`1,160`
- [mdempsky/unconvert](https://github.com/mdempsky/unconvert) — Remove unnecessary type conversions ☆`391`
- [tomarrell/wrapcheck](https://github.com/tomarrell/wrapcheck) — Check errors are wrapped ☆`375`
- [mibk/dupl](https://github.com/mibk/dupl) — Code clone detection tool ☆`372`
- [shurcooL/gostatus](https://github.com/shurcooL/gostatus) — Show status of Go repositories ☆`246`
- [Antonboom/testifylint](https://github.com/Antonboom/testifylint) — Linter for testify usage ☆`174`
- [Crocmagnon/fatcontext](https://github.com/Crocmagnon/fatcontext) — Detect nested contexts in loops ☆`83`
- [antham/ghokin](https://github.com/antham/ghokin) — Parallelized Gherkin formatter ☆`59`
- [borovikovd/gomsort](https://github.com/borovikovd/gomsort) — Go msort - linter that sorts methods ☆`26`
- [sashamelentyev/usestdlibvars](https://github.com/sashamelentyev/usestdlibvars) — Linter for stdlib variables usage ☆`48`

<a id="testing--quality--mock"></a>
**Mock**

- [vektra/mockery](https://github.com/vektra/mockery) — Mock code autogenerator for Go ☆`7,186`
- [DATA-DOG/go-sqlmock](https://github.com/DATA-DOG/go-sqlmock) — SQL mock driver for testing ☆`6,575`
- [brianvoe/gofakeit](https://github.com/brianvoe/gofakeit) — Random fake data generator written in go ☆`5,411`
- [uber-go/mock](https://github.com/uber-go/mock) — GoMock is a mocking framework for the Go programming language. ☆`3,436`
- [SpectoLabs/hoverfly](https://github.com/SpectoLabs/hoverfly) — API simulation and virtualization ☆`2,533`
- [matryer/moq](https://github.com/matryer/moq) — Interface mocking via go generate ☆`2,208`
- [jarcoal/httpmock](https://github.com/jarcoal/httpmock) — HTTP mocking for Go ☆`2,078`
- [maxbrunsfeld/counterfeiter](https://github.com/maxbrunsfeld/counterfeiter) — Generate type-safe test doubles ☆`1,148`
- [gojuno/minimock](https://github.com/gojuno/minimock) — Powerful mock generator ☆`753`
- [DATA-DOG/go-txdb](https://github.com/DATA-DOG/go-txdb) — Transaction-isolated SQL driver ☆`749`
- [pashagolub/pgxmock](https://github.com/pashagolub/pgxmock) — pgx mock driver for testing ☆`600`
- [xhd2015/xgo](https://github.com/xhd2015/xgo) — All-in-one Go testing library ☆`431`
- [seborama/govcr](https://github.com/seborama/govcr) — Record and replay HTTP interactions ☆`200`
- [mocktools/go-smtp-mock](https://github.com/mocktools/go-smtp-mock) — SMTP mock server for testing ☆`170`
- [elgohr/go-localstack](https://github.com/elgohr/go-localstack) — Go wrapper for LocalStack ☆`89`

<a id="testing--quality--performance"></a>
**Performance**

- [jaegertracing/jaeger](https://github.com/jaegertracing/jaeger) — Distributed tracing platform ☆`23,488`
- [pixie-io/pixie](https://github.com/pixie-io/pixie) — Kubernetes-native observability ☆`6,564`
- [arl/statsviz](https://github.com/arl/statsviz) — Visualize Go runtime metrics ☆`3,649`
- [nikolaydubina/go-instrument](https://github.com/nikolaydubina/go-instrument) — Add trace spans to Go functions ☆`303`
- [joetifa2003/mm-go](https://github.com/joetifa2003/mm-go) — Manual memory management for Go ☆`196`

<a id="testing--quality--browser-automation"></a>
**Browser Automation**

- [chromedp/chromedp](https://github.com/chromedp/chromedp) — Chrome DevTools Protocol driver ☆`13,395`
- [go-rod/rod](https://github.com/go-rod/rod) — Chrome DevTools driver for scraping ☆`7,164`
- [sensepost/gowitness](https://github.com/sensepost/gowitness) — Web screenshot utility with Chrome ☆`4,577`
- [mxschmitt/playwright-go](https://github.com/mxschmitt/playwright-go) — Browser automation for Chromium, Firefox, WebKit ☆`3,553`
- [mafredri/cdp](https://github.com/mafredri/cdp) — Chrome DevTools Protocol bindings ☆`794`

<a id="testing--quality--testing-frameworks"></a>
**Testing Frameworks**

- [stretchr/testify](https://github.com/stretchr/testify) — Assertions and mocks for testing ☆`26,264`
- [keploy/keploy](https://github.com/keploy/keploy) — API testing with auto mocks ☆`20,113`
- [Shopify/toxiproxy](https://github.com/Shopify/toxiproxy) — TCP proxy for chaos testing ☆`12,575`
- [testcontainers/testcontainers-go](https://github.com/testcontainers/testcontainers-go) — Docker containers for integration tests ☆`5,056`
- [google/go-cmp](https://github.com/google/go-cmp) — Package for comparing Go values in tests ☆`4,686`
- [cucumber/godog](https://github.com/cucumber/godog) — Cucumber for golang ☆`2,694`
- [gavv/httpexpect](https://github.com/gavv/httpexpect) — End-to-end HTTP and REST API testing for Go. ☆`2,724`
- [orlangure/gnomock](https://github.com/orlangure/gnomock) — Test with ephemeral Docker containers ☆`1,486`
- [dnaeon/go-vcr](https://github.com/dnaeon/go-vcr) — Record and replay HTTP for tests ☆`1,401`
- [fergusstrange/embedded-postgres](https://github.com/fergusstrange/embedded-postgres) — Embedded PostgreSQL for testing ☆`1,264`
- [go-testfixtures/testfixtures](https://github.com/go-testfixtures/testfixtures) — Rails-like test fixtures for Go ☆`1,240`
- [chapar-rest/chapar](https://github.com/chapar-rest/chapar) — API testing for HTTP and gRPC ☆`764`
- [gotestyourself/gotest.tools](https://github.com/gotestyourself/gotest.tools) — Testing utilities for Go ☆`577`
- [maxatome/go-testdeep](https://github.com/maxatome/go-testdeep) — Flexible deep comparison in tests ☆`465`
- [appleboy/gofight](https://github.com/appleboy/gofight) — Testing API Handler written in Golang. ☆`445`
- [viant/endly](https://github.com/viant/endly) — End to end functional test and automation framework ☆`268`
- [ysmood/got](https://github.com/ysmood/got) — An enjoyable golang test framework. ☆`265`
- [kinbiko/jsonassert](https://github.com/kinbiko/jsonassert) — JSON assertion library for tests ☆`145`
- [earthboundkid/be](https://github.com/earthboundkid/be) — The Go test helper for minimalists ☆`134`
- [corbym/gocrest](https://github.com/corbym/gocrest) — GoCrest - Hamcrest-like matchers for Go ☆`107`
- [hedhyw/gherkingen](https://github.com/hedhyw/gherkingen) — Behaviour Driven Development tests generator for Golang ☆`99`
- [madflojo/testcerts](https://github.com/madflojo/testcerts) — Generate test certificates on the fly ☆`84`
- [viant/dsunit](https://github.com/viant/dsunit) — Datastore Testibility ☆`47`
- [go-restit/restit](https://github.com/go-restit/restit) — A Go library help testing your RESTful API application ☆`54`
- [rekby/fixenv](https://github.com/rekby/fixenv) — Pytest-inspired fixture caching for Go tests ☆`35`
- [abecodes/dft](https://github.com/abecodes/dft) — Docker wrapper for testing ☆`19`

<a id="testing--quality--testing-utilities"></a>
**Testing Utilities**

- [pingcap/failpoint](https://github.com/pingcap/failpoint) — Failpoint implementation for Go ☆`898`

<a id="testing--quality--validation"></a>
**Validation**

- [go-playground/validator](https://github.com/go-playground/validator) — Struct and field validation for Go ☆`20,245`
- [Oudwins/zog](https://github.com/Oudwins/zog) — Zod-inspired schema validation ☆`1,223`
- [gookit/validate](https://github.com/gookit/validate) — Struct and data validation ☆`1,167`
- [twharmon/govalid](https://github.com/twharmon/govalid) — Struct validation using tags ☆`120`
- [osamingo/checkdigit](https://github.com/osamingo/checkdigit) — Check digit algorithms ☆`114`
- [marrow16/valix](https://github.com/marrow16/valix) — Request validation package ☆`32`
## Text & NLP


<a id="text--nlp--formatters"></a>
**Formatters**

- [dustin/go-humanize](https://github.com/dustin/go-humanize) — Human-friendly unit formatting ☆`4,862`
- [neilotoole/sq](https://github.com/neilotoole/sq) — SQL data wrangler ☆`2,579`
- [bojanz/address](https://github.com/bojanz/address) — Address handling for Go ☆`86`

<a id="text--nlp--markup-languages"></a>
**Markup Languages**

- [yuin/goldmark](https://github.com/yuin/goldmark) — Markdown parser for Go ☆`5,125`
- [BurntSushi/toml](https://github.com/BurntSushi/toml) — TOML parser with reflection ☆`5,040`
- [JohannesKaufmann/html-to-markdown](https://github.com/JohannesKaufmann/html-to-markdown) — Convert HTML to Markdown ☆`3,854`
- [pelletier/go-toml](https://github.com/pelletier/go-toml) — TOML library for Go ☆`2,010`
- [antchfx/htmlquery](https://github.com/antchfx/htmlquery) — XPath for HTML queries ☆`783`
- [mmalcek/bafi](https://github.com/mmalcek/bafi) — Universal format converter ☆`118`

<a id="text--nlp--miscellaneous"></a>
**Miscellaneous**

- [gosimple/slug](https://github.com/gosimple/slug) — URL-friendly slugify ☆`1,337`
- [mattn/go-runewidth](https://github.com/mattn/go-runewidth) — Rune width for terminals ☆`730`
- [hedhyw/rex](https://github.com/hedhyw/rex) — Flexible regex constructor ☆`213`
- [JoshuaDoes/gofuckyourself](https://github.com/JoshuaDoes/gofuckyourself) — Swear filter for Go ☆`71`

<a id="text--nlp--morphological-analyzers"></a>
**Morphological Analyzers**

- [ikawaha/kagome](https://github.com/ikawaha/kagome) — Japanese morphological analyzer ☆`990`
- [afjoseph/RAKE.Go](https://github.com/afjoseph/RAKE.Go) — Rapid Keyword Extraction in Go ☆`124`
- [jonreiter/govader](https://github.com/jonreiter/govader) — VADER sentiment analysis ☆`55`

<a id="text--nlp--parsersencodersdecoders"></a>
**Parsers/Encoders/Decoders**

- [mvdan/sh](https://github.com/mvdan/sh) — Shell parser and formatter ☆`9,247`
- [mmcdole/gofeed](https://github.com/mmcdole/gofeed) — Parse RSS, Atom, JSON feeds ☆`2,890`
- [google/go-querystring](https://github.com/google/go-querystring) — Encode structs to URL query strings ☆`2,146`
- [olebedev/when](https://github.com/olebedev/when) — Natural language date parser ☆`1,468`
- [adrianmo/go-nmea](https://github.com/adrianmo/go-nmea) — NMEA sentence parser ☆`268`
- [yassinebenaid/godump](https://github.com/yassinebenaid/godump) — Dump any Go variable ☆`224`
- [editorconfig/editorconfig-core-go](https://github.com/editorconfig/editorconfig-core-go) — EditorConfig core in Go ☆`160`
- [bzick/tokenizer](https://github.com/bzick/tokenizer) — Tokenizer/lexer for Go ☆`143`
- [emersion/go-vcard](https://github.com/emersion/go-vcard) — vCard parser and formatter ☆`129`

<a id="text--nlp--scrapers"></a>
**Scrapers**

- [gocolly/colly](https://github.com/gocolly/colly) — Web scraping framework for Go ☆`25,610`
- [PuerkitoBio/goquery](https://github.com/PuerkitoBio/goquery) — jQuery-like HTML manipulation ☆`14,999`
- [mvdan/xurls](https://github.com/mvdan/xurls) — Extract URLs from text ☆`1,265`
- [s0rg/crawley](https://github.com/s0rg/crawley) — The unix-way web crawler ☆`340`

<a id="text--nlp--text-analysis"></a>
**Text Analysis**

- [blevesearch/bleve](https://github.com/blevesearch/bleve) — Text/numeric/geo/vector indexing library ☆`11,264`
- [derekparker/trie](https://github.com/derekparker/trie) — Trie for extremely fast prefix search ☆`797`
- [agnivade/levenshtein](https://github.com/agnivade/levenshtein) — Go implementation to calculate Levenshtein Distance. ☆`483`
- [plar/go-adaptive-radix-tree](https://github.com/plar/go-adaptive-radix-tree) — Adaptive Radix Trees implemented in Go ☆`413`
- [BlackRabbitt/mspm](https://github.com/BlackRabbitt/mspm) — Multi-String Pattern Matching Algorithm Using TrieNode ☆`31`

<a id="text--nlp--tokenizers"></a>
**Tokenizers**

- [go-ego/gse](https://github.com/go-ego/gse) — Multilingual text segmentation ☆`2,851`
- [pebbe/textcat](https://github.com/pebbe/textcat) — N-gram text categorization ☆`73`

<a id="text--nlp--translation"></a>
**Translation**

- [nicksnyder/go-i18n](https://github.com/nicksnyder/go-i18n) — Translate Go programs ☆`3,556`
- [leonelquinteros/gotext](https://github.com/leonelquinteros/gotext) — GNU gettext for Go ☆`515`
- [vorlif/spreak](https://github.com/vorlif/spreak) — Gettext-based translation library ☆`95`
- [mehanizm/iuliia-go](https://github.com/mehanizm/iuliia-go) — Cyrillic to Latin transliteration ☆`56`
## Third-party APIs


<a id="third-party-apis--cloud-provider-apis"></a>
**Cloud Provider APIs**

- [googleapis/google-cloud-go](https://github.com/googleapis/google-cloud-go) — Google Cloud Client Libraries for Go. ☆`4,557`
- [googleapis/google-api-go-client](https://github.com/googleapis/google-api-go-client) — Auto-generated Google APIs for Go. ☆`4,498`
- [aws/aws-sdk-go-v2](https://github.com/aws/aws-sdk-go-v2) — AWS SDK for the Go programming language. ☆`3,695`
- [minio/minio-go](https://github.com/minio/minio-go) — High-performance object storage ☆`3,024`
- [rhnvrm/simples3](https://github.com/rhnvrm/simples3) — Simple AWS S3 library using REST ☆`216`
- [circa10a/go-aws-news](https://github.com/circa10a/go-aws-news) — Go app + library to fetch what's new from AWS ☆`19`
- [chainifynet/aws-encryption-sdk-go](https://github.com/chainifynet/aws-encryption-sdk-go) — AWS Encryption SDK for Go ☆`23`

<a id="third-party-apis--other-apis"></a>
**Other APIs**

- [codingsince1985/geo-golang](https://github.com/codingsince1985/geo-golang) — Go library to access geocoding and reverse geocoding APIs ☆`551`
- [cyruzin/golang-tmdb](https://github.com/cyruzin/golang-tmdb) — Wrapper for TMDb API ☆`170`
- [gregdel/pushover](https://github.com/gregdel/pushover) — Go wrapper for the Pushover API ☆`157`
- [mvrilo/go-redoc](https://github.com/mvrilo/go-redoc) — Embedded OpenAPI documentation ☆`94`
- [staskobzar/goami2](https://github.com/staskobzar/goami2) — Simple Asterisk Manager Interface (AMI) library fo golang ☆`22`
- [Icelain/jokeapi](https://github.com/Icelain/jokeapi) — Official golang wrapper for Sv443's jokeapi. ☆`27`

<a id="third-party-apis--productivity-apis"></a>
**Productivity APIs**

- [mk-5/fjira](https://github.com/mk-5/fjira) — The golang fuzzy-find cli jira interface ☆`275`
- [adlio/trello](https://github.com/adlio/trello) — Trello API wrapper for Go ☆`228`
- [ctreminiom/go-atlassian](https://github.com/ctreminiom/go-atlassian) — Atlassian Cloud API client ☆`218`
- [koltyakov/gosip](https://github.com/koltyakov/gosip) — SharePoint SDK for Go ☆`171`
- [FreeLeh/GoFreeDB](https://github.com/FreeLeh/GoFreeDB) — Database on top of Google Sheets ☆`91`
- [mehanizm/airtable](https://github.com/mehanizm/airtable) — Simple golang airtable API wrapper ☆`85`
- [k-capehart/go-salesforce](https://github.com/k-capehart/go-salesforce) — Salesforce REST API client ☆`56`
## Utilities


<a id="utilities--build--release"></a>
**Build & Release**

- [goreleaser/goreleaser](https://github.com/goreleaser/goreleaser) — Release engineering simplified ☆`16,192`
- [miniscruff/changie](https://github.com/miniscruff/changie) — Automated changelog tool ☆`928`
- [karl-cardenas-coding/go-lambda-cleanup](https://github.com/karl-cardenas-coding/go-lambda-cleanup) — Remove old AWS Lambda versions ☆`98`

<a id="utilities--cli-tools"></a>
**CLI Tools**

- [gohugoio/hugo](https://github.com/gohugoio/hugo) — The world’s fastest framework for building websites. ☆`90,653`
- [junegunn/fzf](https://github.com/junegunn/fzf) — Command-line fuzzy finder ☆`84,870`
- [jesseduffield/lazygit](https://github.com/jesseduffield/lazygit) — simple terminal UI for git commands ☆`84,360`
- [wagoodman/dive](https://github.com/wagoodman/dive) — Explore Docker image layers ☆`54,797`
- [cli/cli](https://github.com/cli/cli) — GitHub’s official command line tool ☆`47,546`
- [charmbracelet/gum](https://github.com/charmbracelet/gum) — A tool for glamorous shell scripts ☆`24,803`
- [wtfutil/wtf](https://github.com/wtfutil/wtf) — The personal information dashboard for your terminal ☆`17,160`
- [xo/usql](https://github.com/xo/usql) — Universal SQL CLI ☆`10,191`
- [joshmedeski/sesh](https://github.com/joshmedeski/sesh) — Terminal session manager ☆`2,947`
- [owenthereal/upterm](https://github.com/owenthereal/upterm) — Instant terminal sharing ☆`1,362`
- [itchyny/bed](https://github.com/itchyny/bed) — Binary editor in Go ☆`1,346`
- [alajmo/mani](https://github.com/alajmo/mani) — CLI for managing repositories ☆`799`
- [Unrud/remote-touchpad](https://github.com/Unrud/remote-touchpad) — Control mouse/keyboard remotely ☆`699`
- [chenquan/diskusage](https://github.com/chenquan/diskusage) — Fast disk usage analyzer ☆`310`
- [reugn/wifiqr](https://github.com/reugn/wifiqr) — Generate Wi-Fi QR codes ☆`288`
- [hedhyw/json-log-viewer](https://github.com/hedhyw/json-log-viewer) — Interactive JSON log viewer ☆`244`
- [hrtsegv/gitcs](https://github.com/hrtsegv/gitcs) — Git contributions graph generator ☆`137`
- [antham/yogo](https://github.com/antham/yogo) — Check yopmail from CLI ☆`48`

<a id="utilities--data-conversion"></a>
**Data Conversion**

- [samber/lo](https://github.com/samber/lo) — Lodash-style utilities for Go ☆`21,454`
- [duke-git/lancet](https://github.com/duke-git/lancet) — Comprehensive util library ☆`5,303`
- [darccio/mergo](https://github.com/darccio/mergo) — Merge Go structs and maps ☆`3,109`
- [goforj/godump](https://github.com/goforj/godump) — Pretty-printer for Go structs ☆`1,764`
- [gookit/filter](https://github.com/gookit/filter) — Data filtering and conversion ☆`151`
- [tiendc/gofn](https://github.com/tiendc/gofn) — High-performance generic functions ☆`54`
- [xorcare/pointer](https://github.com/xorcare/pointer) — Create optional field pointers ☆`48`

<a id="utilities--database-extensions"></a>
**Database Extensions**

- [georgysavva/scany](https://github.com/georgysavva/scany) — Scan database rows to structs ☆`1,525`

<a id="utilities--date-and-time"></a>
**Date and Time**

- [dromara/carbon](https://github.com/dromara/carbon) — Developer-friendly time package ☆`5,228`
- [yaa110/go-persian-calendar](https://github.com/yaa110/go-persian-calendar) — Persian calendar for Go ☆`244`
- [bykof/gostradamus](https://github.com/bykof/gostradamus) — Better DateTimes for Go ☆`208`
- [relvacode/iso8601](https://github.com/relvacode/iso8601) — Fast ISO8601 date parser ☆`170`
- [rickb777/date](https://github.com/rickb777/date) — Date handling package ☆`142`

<a id="utilities--dependency-injection"></a>
**Dependency Injection**

- [uber-go/fx](https://github.com/uber-go/fx) — DI-based application framework ☆`7,736`
- [uber-go/dig](https://github.com/uber-go/dig) — Reflection-based DI toolkit ☆`4,513`
- [goioc/di](https://github.com/goioc/di) — Simple DI for Go ☆`378`
- [i-love-flamingo/dingo](https://github.com/i-love-flamingo/dingo) — DI framework for Go ☆`189`
- [go-kod/kod](https://github.com/go-kod/kod) — DI with aspect-oriented support ☆`200`
- [NVIDIA/gontainer](https://github.com/NVIDIA/gontainer) — Simple DI container ☆`157`
- [junioryono/godi](https://github.com/junioryono/godi) — DI with service lifetimes ☆`78`
- [matzefriedrich/parsley](https://github.com/matzefriedrich/parsley) — Reflection-based DI package ☆`37`
- [muir/nject](https://github.com/muir/nject) — Type-safe DI for Go ☆`33`
- [logrange/linker](https://github.com/logrange/linker) — DI and IoC package ☆`35`
- [firasdarwish/ore](https://github.com/firasdarwish/ore) — Advanced DI solution ☆`28`

<a id="utilities--error-handling"></a>
**Error Handling**

- [hashicorp/go-multierror](https://github.com/hashicorp/go-multierror) — Represent multiple errors as one ☆`2,596`
- [cockroachdb/errors](https://github.com/cockroachdb/errors) — Error library with portability ☆`2,485`
- [rotisserie/eris](https://github.com/rotisserie/eris) — Errors with readable stack traces ☆`1,793`
- [ztrue/tracerr](https://github.com/ztrue/tracerr) — Errors with stack trace ☆`1,126`
- [samber/oops](https://github.com/samber/oops) — Structured error handling ☆`999`
- [Southclaws/fault](https://github.com/Southclaws/fault) — Composable error wrapping ☆`306`

<a id="utilities--file-handling"></a>
**File Handling**

- [schollz/croc](https://github.com/schollz/croc) — Easily and securely send things from one computer to another ☆`41,116`
- [qax-os/excelize](https://github.com/qax-os/excelize) — Excel XLSX library for Go ☆`21,166`
- [pdfcpu/pdfcpu](https://github.com/pdfcpu/pdfcpu) — PDF processor in Go ☆`8,933`
- [spf13/afero](https://github.com/spf13/afero) — Filesystem abstraction for Go ☆`6,730`
- [dundee/gdu](https://github.com/dundee/gdu) — Fast disk usage analyzer ☆`6,249`
- [unidoc/unioffice](https://github.com/unidoc/unioffice) — Office document library ☆`4,950`
- [root-gg/plik](https://github.com/root-gg/plik) — Temporary file upload system ☆`1,856`
- [SebastiaanKlippert/go-wkhtmltopdf](https://github.com/SebastiaanKlippert/go-wkhtmltopdf) — HTML to PDF wrapper ☆`1,180`
- [ulikunitz/xz](https://github.com/ulikunitz/xz) — Pure golang package for reading and writing xz-compressed files ☆`564`
- [mholt/archives](https://github.com/mholt/archives) — Create and extract archives ☆`456`
- [viant/afs](https://github.com/viant/afs) — Abstract file storage ☆`418`
- [C2FO/vfs](https://github.com/C2FO/vfs) — Virtual file system for Go ☆`371`
- [gen2brain/go-unarr](https://github.com/gen2brain/go-unarr) — Decompression library bindings ☆`311`
- [gomutex/godocx](https://github.com/gomutex/godocx) — Go library for reading and writing Microsoft Docx ☆`276`
- [charlievieth/fastwalk](https://github.com/charlievieth/fastwalk) — Fast directory traversal ☆`147`
- [artonge/go-csv-tag](https://github.com/artonge/go-csv-tag) — CSV reading with tags ☆`130`
- [parsyl/parquet](https://github.com/parsyl/parquet) — Parquet file library ☆`127`
- [adelowo/gulter](https://github.com/adelowo/gulter) — Multipart form handling ☆`73`
- [go-the-way/exl](https://github.com/go-the-way/exl) — Excel binding to struct written in Go.(Only supports Go1.18+) ☆`33`

<a id="utilities--forms"></a>
**Forms**

- [justinas/nosurf](https://github.com/justinas/nosurf) — CSRF protection middleware ☆`1,759`
- [gorilla/csrf](https://github.com/gorilla/csrf) — CSRF prevention middleware ☆`1,212`
- [go-playground/form](https://github.com/go-playground/form) — URL values to structs ☆`939`
- [ggicci/httpin](https://github.com/ggicci/httpin) — HTTP request to struct binding ☆`391`
- [sonh/qs](https://github.com/sonh/qs) — Encode structs to query params ☆`82`
- [cinar/checker](https://github.com/cinar/checker) — Input validation with struct tags ☆`58`

<a id="utilities--functional"></a>
**Functional**

- [samber/mo](https://github.com/samber/mo) — Monads and FP for Go ☆`3,440`
- [BooleanCat/go-functional](https://github.com/BooleanCat/go-functional) — Iterator library for Go ☆`536`
- [rjNemo/underscore](https://github.com/rjNemo/underscore) — Functional helpers for Go ☆`118`

<a id="utilities--general"></a>
**General**

- [wabarc/wayback](https://github.com/wabarc/wayback) — Web archiving tool with IM interface ☆`2,264`
- [gabriel-vasile/mimetype](https://github.com/gabriel-vasile/mimetype) — MIME type detection by magic numbers ☆`2,030`
- [qmuntal/stateless](https://github.com/qmuntal/stateless) — Go library for creating finite state machines ☆`1,400`
- [jonboulle/clockwork](https://github.com/jonboulle/clockwork) — a fake clock for golang ☆`729`
- [Boeing/config-file-validator](https://github.com/Boeing/config-file-validator) — Validate 18 config formats with JSON Schema and XSD ☆`519`
- [ungerik/go-dry](https://github.com/ungerik/go-dry) — DRY (don't repeat yourself) package for Go ☆`488`
- [subosito/gotenv](https://github.com/subosito/gotenv) — Load environment variables from `.env` or `io.Reader` in Go. ☆`310`
- [viant/toolbox](https://github.com/viant/toolbox) — Toolbox - go utility library ☆`230`
- [maja42/goval](https://github.com/maja42/goval) — Expression evaluation in golang ☆`176`
- [jfcg/sorty](https://github.com/jfcg/sorty) — Fast Concurrent / Parallel Sorting in Go ☆`146`
- [commander-cli/cmd](https://github.com/commander-cli/cmd) — A simple package to execute shell commands on linux, windows and osx ☆`161`
- [syntaqx/cookie](https://github.com/syntaqx/cookie) — Cookies, but with structs, for happiness. ☆`114`
- [tiendc/go-deepcopy](https://github.com/tiendc/go-deepcopy) — Fast deep-copy library for Go ☆`129`
- [pioz/countries](https://github.com/pioz/countries) — All you need when you are working with countries in Go. ☆`101`
- [icza/backscanner](https://github.com/icza/backscanner) — Scan file lines backward ☆`70`
- [arthurkushman/pgo](https://github.com/arthurkushman/pgo) — Go library for PHP community with convenient functions ☆`88`
- [wzshiming/gotype](https://github.com/wzshiming/gotype) — Golang source code parsing, usage like reflect package ☆`65`
- [floatdrop/debounce](https://github.com/floatdrop/debounce) — A zero-allocation debouncer ☆`37`
- [rkoesters/xdg](https://github.com/rkoesters/xdg) — FreeDesktop.org (xdg) Specs implemented in Go ☆`50`
- [kazhuravlev/just](https://github.com/kazhuravlev/just) — Collection of useful functions. Complete simple tasks faster! ☆`38`
- [osamingo/gosh](https://github.com/osamingo/gosh) — Provide Go Statistics Handler, Struct, Measure Method ☆`37`
- [mikekonan/go-types](https://github.com/mikekonan/go-types) — OpenAPI3 types for Go ☆`24`
- [skovtunenko/graterm](https://github.com/skovtunenko/graterm) — Graceful termination primitives ☆`30`

<a id="utilities--logging"></a>
**Logging**

- [sirupsen/logrus](https://github.com/sirupsen/logrus) — Structured, pluggable logging for Go. ☆`25,776`
- [uber-go/zap](https://github.com/uber-go/zap) — Fast structured logging ☆`24,705`
- [rs/zerolog](https://github.com/rs/zerolog) — Zero allocation JSON logger ☆`12,535`
- [golang/glog](https://github.com/golang/glog) — Leveled execution logs ☆`3,595`
- [k0kubun/pp](https://github.com/k0kubun/pp) — Colored pretty printer for Go ☆`2,055`
- [Lifailon/lazyjournal](https://github.com/Lifailon/lazyjournal) — TUI for journald, Docker, K8s logs ☆`1,463`
- [lmittmann/tint](https://github.com/lmittmann/tint) — Colorized slog handler ☆`1,378`
- [getsentry/sentry-go](https://github.com/getsentry/sentry-go) — Official Sentry SDK for Go ☆`1,109`
- [phuslu/log](https://github.com/phuslu/log) — Fastest structured logging ☆`881`
- [samber/slog-multi](https://github.com/samber/slog-multi) — Workflow design for slog handlers ☆`646`
- [gookit/slog](https://github.com/gookit/slog) — Configurable logging library ☆`556`
- [henvic/httpretty](https://github.com/henvic/httpretty) — Pretty-print HTTP requests ☆`457`
- [hashicorp/logutils](https://github.com/hashicorp/logutils) — Logging utilities for Go ☆`372`
- [simukti/sqldb-logger](https://github.com/simukti/sqldb-logger) — SQL database logger ☆`379`
- [samber/slog-formatter](https://github.com/samber/slog-formatter) — Slog attribute formatting ☆`230`
- [DeRuina/timberjack](https://github.com/DeRuina/timberjack) — Log rolling library ☆`175`
- [yuseferi/zax](https://github.com/yuseferi/zax) — Zap logger with context ☆`39`
- [clok/kemba](https://github.com/clok/kemba) — Tiny debug logging tool ☆`18`

<a id="utilities--networking-utils"></a>
**Networking Utils**

- [cristianoliveira/ergo](https://github.com/cristianoliveira/ergo) — Manage apps on different ports ☆`651`
- [htcat/htcat](https://github.com/htcat/htcat) — Parallel HTTP download ☆`557`
- [ferama/rospo](https://github.com/ferama/rospo) — Persistent SSH tunnels ☆`378`

<a id="utilities--project-layout"></a>
**Project Layout**

- [golang-standards/project-layout](https://github.com/golang-standards/project-layout) — Standard Go project layout ☆`56,758`
- [Melkeydev/go-blueprint](https://github.com/Melkeydev/go-blueprint) — Spin up Go projects with popular frameworks ☆`8,986`
- [ardanlabs/service](https://github.com/ardanlabs/service) — K8s service starter kit ☆`4,138`
- [Shpota/goxygen](https://github.com/Shpota/goxygen) — Generate full-stack web projects ☆`3,583`
- [mikestefanello/pagoda](https://github.com/mikestefanello/pagoda) — Full-stack web development starter kit ☆`2,965`
- [go-nunu/nunu](https://github.com/go-nunu/nunu) — CLI for building Go apps ☆`2,613`
- [naughtygopher/goapp](https://github.com/naughtygopher/goapp) — Opinionated web app structure ☆`1,075`
- [lacion/cookiecutter-golang](https://github.com/lacion/cookiecutter-golang) — Go project template ☆`735`
- [allaboutapps/go-starter](https://github.com/allaboutapps/go-starter) — Production-ready RESTful API template ☆`623`
- [golang-templates/seed](https://github.com/golang-templates/seed) — Go app GitHub template ☆`564`
- [Fs02/go-todo-backend](https://github.com/Fs02/go-todo-backend) — Modular todo backend as a product microservice example ☆`339`
- [raeperd/kickstart.go](https://github.com/raeperd/kickstart.go) — Minimal HTTP server template ☆`112`
- [wangyoucao577/go-project-layout](https://github.com/wangyoucao577/go-project-layout) — Go project structure guide ☆`26`

<a id="utilities--resilience--retry"></a>
**Resilience & Retry**

- [avast/retry-go](https://github.com/avast/retry-go) — Simple retry mechanism ☆`2,961`
- [eapache/go-resiliency](https://github.com/eapache/go-resiliency) — Resiliency patterns for golang ☆`2,369`
- [failsafe-go/failsafe-go](https://github.com/failsafe-go/failsafe-go) — Fault tolerance patterns ☆`2,269`
- [cep21/circuit](https://github.com/cep21/circuit) — Hystrix-like circuit breaker ☆`815`
- [mennanov/limiters](https://github.com/mennanov/limiters) — Distributed rate limiters ☆`654`
- [kamilsk/retry](https://github.com/kamilsk/retry) — Advanced retry mechanism ☆`344`
- [webriots/rate](https://github.com/webriots/rate) — High-performance rate limiter ☆`172`

<a id="utilities--strings"></a>
**Strings**

- [huandu/xstrings](https://github.com/huandu/xstrings) — String functions from other langs ☆`1,414`
- [abhimanyu003/sttr](https://github.com/abhimanyu003/sttr) — CLI string operations ☆`1,349`
- [gobeam/stringy](https://github.com/gobeam/stringy) — String case conversions ☆`249`
- [ozgio/strutil](https://github.com/ozgio/strutil) — String utilities for Go ☆`206`

<a id="utilities--system--process"></a>
**System & Process**

- [cilium/ebpf](https://github.com/cilium/ebpf) — eBPF library for Go ☆`8,054`
- [maruel/panicparse](https://github.com/maruel/panicparse) — Crash your app in style ☆`3,704`
- [immortal/immortal](https://github.com/immortal/immortal) — Cross-platform supervisor ☆`844`
- [derekparker/delve](https://github.com/derekparker/delve) — Delve is a debugger for the Go programming language. ☆`660`
- [gotranspile/cxgo](https://github.com/gotranspile/cxgo) — Transpile C to Go ☆`400`

<a id="utilities--uuid"></a>
**UUID**

- [oklog/ulid](https://github.com/oklog/ulid) — ULID implementation ☆`5,050`
- [gofrs/uuid](https://github.com/gofrs/uuid) — UUID library for Go ☆`1,813`
- [osamingo/indigo](https://github.com/osamingo/indigo) — Sonyflake-based ID generator ☆`111`
- [sdrapkin/guid](https://github.com/sdrapkin/guid) — Fast cryptographically safe Guid generator for Go ☆`75`
- [twharmon/gouid](https://github.com/twharmon/gouid) — Fast, dependable universally unique ids ☆`25`
## Version Control & Packages


<a id="version-control--packages--git-apis"></a>
**Git APIs**

- [google/go-github](https://github.com/google/go-github) — Go library for accessing the GitHub v3 API ☆`11,354`
- [shurcooL/githubv4](https://github.com/shurcooL/githubv4) — GitHub GraphQL API v4 client ☆`1,205`
- [andygrunwald/go-trending](https://github.com/andygrunwald/go-trending) — Access GitHub trending repositories ☆`146`
- [andygrunwald/go-gerrit](https://github.com/andygrunwald/go-gerrit) — Go client/library for Gerrit Code Review ☆`106`

<a id="version-control--packages--package-management"></a>
**Package Management**

- [anchore/syft](https://github.com/anchore/syft) — SBOM generator for containers ☆`10,027`
- [gomods/athens](https://github.com/gomods/athens) — A Go module datastore and proxy ☆`4,835`
- [nao1215/gup](https://github.com/nao1215/gup) — Update, export, and migrate binaries from $GOBIN ☆`634`
- [marwanhawari/stew](https://github.com/marwanhawari/stew) — An independent package manager for compiled binaries. ☆`365`
- [chaindead/modup](https://github.com/chaindead/modup) — TUI for Go dependency updates ☆`65`

<a id="version-control--packages--version-control"></a>
**Version Control**

- [go-git/go-git](https://github.com/go-git/go-git) — Pure Go Git implementation ☆`7,871`
- [antham/chyle](https://github.com/antham/chyle) — Changelog generator from Git ☆`165`
- [gabyx/Githooks](https://github.com/gabyx/Githooks) — Per-repo shared Git hooks ☆`133`
- [antham/gommit](https://github.com/antham/gommit) — Enforce git message commit consistency ☆`115`
- [sourcegraph/go-vcs](https://github.com/sourcegraph/go-vcs) — manipulate and inspect VCS repositories in Go ☆`82`
- [jfrog/froggit-go](https://github.com/jfrog/froggit-go) — Universal VCS client library ☆`54`
- [kazhuravlev/git-tools](https://github.com/kazhuravlev/git-tools) — Useful set of tools which helps to manage git tags ☆`33`
## Web Development


<a id="web-development--microservices"></a>
**Microservices**

- [zeromicro/go-zero](https://github.com/zeromicro/go-zero) — Microservices framework with CLI tools ☆`33,458`
- [go-kratos/kratos](https://github.com/go-kratos/kratos) — Your ultimate Go microservices framework for the cloud-native era. ☆`26,048`
- [micro/go-micro](https://github.com/micro/go-micro) — A framework for agents, tools and services ☆`23,076`
- [smallnest/rpcx](https://github.com/smallnest/rpcx) — Feature-rich RPC framework ☆`8,313`
- [cloudwego/kitex](https://github.com/cloudwego/kitex) — High-performance Go RPC framework ☆`8,077`
- [go-dev-frame/sponge](https://github.com/go-dev-frame/sponge) — Code generation framework for Go ☆`2,862`
- [go-eagle/eagle](https://github.com/go-eagle/eagle) — A Go framework for the API or Microservice ☆`2,420`
- [trpc-group/trpc-go](https://github.com/trpc-group/trpc-go) — A pluggable, high-performance RPC framework written in golang ☆`1,231`
- [unionj-cloud/go-doudou](https://github.com/unionj-cloud/go-doudou) — OpenAPI 3 and gRPC microservices framework ☆`1,171`
- [gmsec/micro](https://github.com/gmsec/micro) — A Go distributed systems development framework ☆`27`

<a id="web-development--middlewares"></a>
**Middlewares**

- [urfave/negroni](https://github.com/urfave/negroni) — Idiomatic HTTP Middleware for Golang ☆`7,526`
- [tdewolff/minify](https://github.com/tdewolff/minify) — Go minifiers for web formats ☆`4,163`
- [rs/cors](https://github.com/rs/cors) — Go net/http configurable handler to handle CORS requests ☆`2,902`
- [didip/tollbooth](https://github.com/didip/tollbooth) — Simple middleware to rate-limit HTTP requests. ☆`2,848`
- [unrolled/render](https://github.com/unrolled/render) — Render JSON, XML, HTML, binary ☆`1,998`
- [lingrino/go-fault](https://github.com/lingrino/go-fault) — go fault injection library ☆`556`
- [jub0bs/cors](https://github.com/jub0bs/cors) — perhaps the best CORS middleware library for Go ☆`228`
- [faabiosr/echo-middleware](https://github.com/faabiosr/echo-middleware) — Middlewares for Echo framework ☆`16`

<a id="web-development--routers"></a>
**Routers**

- [go-chi/chi](https://github.com/go-chi/chi) — Lightweight idiomatic HTTP router ☆`23,298`
- [gowww/router](https://github.com/gowww/router) — A lightning fast HTTP router ☆`185`
- [claygod/Bxog](https://github.com/claygod/Bxog) — Bxog is a simple and fast HTTP router for Go (HTTP request multiplexer). ☆`104`
- [bmf-san/goblin](https://github.com/bmf-san/goblin) — A golang http router based on trie tree. ☆`82`
- [ngamux/ngamux](https://github.com/ngamux/ngamux) — Simple HTTP router for Go ☆`71`
- [muir/nchi](https://github.com/muir/nchi) — golang http router with elegance, speed, and flexibility ☆`19`

<a id="web-development--template-engines"></a>
**Template Engines**

- [a-h/templ](https://github.com/a-h/templ) — A language for writing HTML user interfaces in Go. ☆`10,625`
- [valyala/quicktemplate](https://github.com/valyala/quicktemplate) — Fast template engine for Go ☆`3,326`
- [johnfercher/maroto](https://github.com/johnfercher/maroto) — Create PDFs with Bootstrap grid ☆`2,789`
- [CloudyKit/jet](https://github.com/CloudyKit/jet) — Jet template engine ☆`1,410`
- [osteele/liquid](https://github.com/osteele/liquid) — A Liquid template engine in Go ☆`362`
- [go-sprout/sprout](https://github.com/go-sprout/sprout) — Template functions for Go ☆`232`
- [goradd/got](https://github.com/goradd/got) — Template engine with Go code output ☆`38`

<a id="web-development--web-frameworks"></a>
**Web Frameworks**

- [gin-gonic/gin](https://github.com/gin-gonic/gin) — High-performance HTTP framework ☆`89,717`
- [gofiber/fiber](https://github.com/gofiber/fiber) — Express inspired web framework written in Go ☆`40,420`
- [beego/beego](https://github.com/beego/beego) — High-performance web framework ☆`32,472`
- [labstack/echo](https://github.com/labstack/echo) — High performance, minimalist Go web framework ☆`32,914`
- [gofr-dev/gofr](https://github.com/gofr-dev/gofr) — Microservice framework for Go ☆`20,766`
- [gogf/gf](https://github.com/gogf/gf) — Powerful full-stack framework ☆`13,324`
- [cloudwego/hertz](https://github.com/cloudwego/hertz) — High-performance HTTP framework ☆`7,413`
- [goadesign/goa](https://github.com/goadesign/goa) — Design-first API framework ☆`6,122`
- [apache/dubbo-go](https://github.com/apache/dubbo-go) — Go Implementation For Apache Dubbo . ☆`4,987`
- [goravel/goravel](https://github.com/goravel/goravel) — The full-featured Golang Development Framework skeleton ☆`4,978`
- [danielgtaylor/huma](https://github.com/danielgtaylor/huma) — Huma REST/HTTP API Framework for Golang with OpenAPI 3.1 ☆`4,588`
- [documize/community](https://github.com/documize/community) — Modern Confluence alternative ☆`2,421`
- [axadrn/shadcn-templ](https://github.com/axadrn/shadcn-templ) — UI components for Templ ☆`1,818`
- [go-fuego/fuego](https://github.com/go-fuego/fuego) — Web framework with OpenAPI 3 ☆`1,782`
- [go-goyave/goyave](https://github.com/go-goyave/goyave) — The enterprise REST API framework ☆`1,786`
- [savsgio/atreugo](https://github.com/savsgio/atreugo) — Micro web framework on fasthttp ☆`1,302`
- [ankorstore/yokai](https://github.com/ankorstore/yokai) — Modular framework for Go apps ☆`838`
- [indeedeng/iwf](https://github.com/indeedeng/iwf) — Workflow-as-code orchestration ☆`664`
- [i-love-flamingo/flamingo-commerce](https://github.com/i-love-flamingo/flamingo-commerce) — Flexible Go web framework ☆`596`
- [i-love-flamingo/flamingo](https://github.com/i-love-flamingo/flamingo) — Flexible Go web framework ☆`562`
- [fastschema/fastschema](https://github.com/fastschema/fastschema) — All-in-One Backend as a Service with Headless CMS Power ☆`576`
- [uadmin/uadmin](https://github.com/uadmin/uadmin) — The web framework for Golang ☆`356`
- [xxjwxc/ginrpc](https://github.com/xxjwxc/ginrpc) — gin auto binding, grpc and annotated route ☆`303`
- [hidevopsio/hiboot](https://github.com/hidevopsio/hiboot) — High-performance CLI and web apps ☆`179`
- [beatlabs/patron](https://github.com/beatlabs/patron) — Cloud-native microservice framework ☆`127`
- [gone-io/gone](https://github.com/gone-io/gone) — Lightweight DI framework ☆`130`
- [claygod/microservice](https://github.com/claygod/microservice) — Simple microservice framework ☆`123`
- [gookit/rux](https://github.com/gookit/rux) — Simple and fast web framework ☆`101`
- [yaitoo/xun](https://github.com/yaitoo/xun) — Web framework on html/template ☆`93`
- [napsy/go-css](https://github.com/napsy/go-css) — A very simple CSS parser, written in Go ☆`95`
- [abemedia/go-don](https://github.com/abemedia/go-don) — API framework written in Golang. ☆`59`
- [JiveGroup/gFly](https://github.com/JiveGroup/gFly) — Laravel inspired web framework written in Go ☆`50`
- [clubpay/ronykit](https://github.com/clubpay/ronykit) — API Framework supporting REST and RPC. ☆`38`
- [SaiNageswarS/go-api-boot](https://github.com/SaiNageswarS/go-api-boot) — gRPC + HTTP/2 production framework ☆`35`

<a id="web-development--webassembly"></a>
**WebAssembly**

- [tinygo-org/tinygo](https://github.com/tinygo-org/tinygo) — Go compiler for microcontrollers ☆`18,190`
- [agnivade/wasmbrowsertest](https://github.com/agnivade/wasmbrowsertest) — Run WASM tests inside your browser ☆`213`
- [extism/go-sdk](https://github.com/extism/go-sdk) — Extism Go SDK - easily run WebAssembly modules in your Go applications ☆`187`
## Workflow & Scheduling


<a id="workflow--scheduling--job-scheduler"></a>
**Job Scheduler**

- [hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet) — Background tasks, AI agents, and durable workflows ☆`8,396`
- [go-co-op/gocron](https://github.com/go-co-op/gocron) — Easy and fluent Go cron scheduling ☆`7,204`
- [reugn/go-quartz](https://github.com/reugn/go-quartz) — Minimalist and zero-dependency scheduling library for Go ☆`2,016`
- [adhocore/gronx](https://github.com/adhocore/gronx) — Lightweight cron expression parser ☆`514`
- [fieldryand/goflow](https://github.com/fieldryand/goflow) — Simple but powerful DAG scheduler and dashboard ☆`484`
- [madflojo/tasks](https://github.com/madflojo/tasks) — In-process task scheduler ☆`335`
- [bart6114/cheek](https://github.com/bart6114/cheek) — cheek: a pico-sized declarative job scheduler ☆`202`
- [deepaksinghvi/cdule](https://github.com/deepaksinghvi/cdule) — Golang job scheduler ☆`61`
- [pardnchiu/go-scheduler](https://github.com/pardnchiu/go-scheduler) — Task dependencies, timeouts, and cron expressions ☆`37`
- [romshark/sched](https://github.com/romshark/sched) — A job scheduler for Go with the ability to fast-forward time. ☆`30`

<a id="workflow--scheduling--workflow-frameworks"></a>
**Workflow Frameworks**

- [temporalio/temporal](https://github.com/temporalio/temporal) — Temporal service ☆`24,900`
- [argoproj/argo-workflows](https://github.com/argoproj/argo-workflows) — Workflow Engine for Kubernetes ☆`17,140`
- [redpanda-data/connect](https://github.com/redpanda-data/connect) — Fancy stream processing made operationally mundane ☆`8,821`
- [dagucloud/dagu](https://github.com/dagucloud/dagu) — Workflow engine with Web UI ☆`4,765`
- [jf-tech/omniparser](https://github.com/jf-tech/omniparser) — ETL streaming parser for Go ☆`1,084`
- [noneback/go-taskflow](https://github.com/noneback/go-taskflow) — Task-parallel programming library ☆`645`
- [cadence-workflow/cadence-go-client](https://github.com/cadence-workflow/cadence-go-client) — Cadence workflow client for Go ☆`381`
- [luno/workflow](https://github.com/luno/workflow) — Type-safe workflow orchestration ☆`265`


---

## 🏆 Top 100 by Stars

> The most starred projects in this list, sorted by GitHub stars.

1. [ollama/ollama](https://github.com/ollama/ollama) — Run LLMs locally ☆`189,307`
1. [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) — Production-Grade Container Scheduling and Management ☆`128,946`
1. [fatedier/frp](https://github.com/fatedier/frp) — Reverse proxy for a server behind NAT ☆`111,041`
1. [syncthing/syncthing](https://github.com/syncthing/syncthing) — Open Source Continuous File Synchronization ☆`91,350`
1. [gohugoio/hugo](https://github.com/gohugoio/hugo) — The world’s fastest framework for building websites. ☆`90,653`
1. [gin-gonic/gin](https://github.com/gin-gonic/gin) — High-performance HTTP framework ☆`89,717`
1. [junegunn/fzf](https://github.com/junegunn/fzf) — Command-line fuzzy finder ☆`84,870`
1. [jesseduffield/lazygit](https://github.com/jesseduffield/lazygit) — simple terminal UI for git commands ☆`84,360`
1. [caddyserver/caddy](https://github.com/caddyserver/caddy) — Multi-platform web server with HTTPS ☆`80,020`
1. [grafana/grafana](https://github.com/grafana/grafana) — Dashboards for metrics, logs, and traces ☆`78,471`
1. [nektos/act](https://github.com/nektos/act) — Run your GitHub Actions locally ☆`72,886`
1. [moby/moby](https://github.com/moby/moby) — Container ecosystem components ☆`72,355`
1. [prometheus/prometheus](https://github.com/prometheus/prometheus) — The Prometheus monitoring system and time series database. ☆`68,202`
1. [traefik/traefik](https://github.com/traefik/traefik) — The Cloud Native Application Proxy ☆`65,997`
1. [rclone/rclone](https://github.com/rclone/rclone) — Syncs files with cloud storage ☆`61,574`
1. [go-gitea/gitea](https://github.com/go-gitea/gitea) — Self-hosted Git service ☆`59,494`
1. [golang-standards/project-layout](https://github.com/golang-standards/project-layout) — Standard Go project layout ☆`56,758`
1. [wagoodman/dive](https://github.com/wagoodman/dive) — Explore Docker image layers ☆`54,797`
1. [jesseduffield/lazydocker](https://github.com/jesseduffield/lazydocker) — The lazier way to manage everything docker ☆`53,574`
1. [etcd-io/etcd](https://github.com/etcd-io/etcd) — Distributed key-value store ☆`52,700`
1. [ethereum/go-ethereum](https://github.com/ethereum/go-ethereum) — Go implementation of the Ethereum protocol ☆`51,505`
1. [mudler/LocalAI](https://github.com/mudler/LocalAI) — Local OpenAI alternative ☆`50,719`
1. [cli/cli](https://github.com/cli/cli) — GitHub’s official command line tool ☆`47,546`
1. [milvus-io/milvus](https://github.com/milvus-io/milvus) — Cloud-native vector database ☆`46,817`
1. [juanfont/headscale](https://github.com/juanfont/headscale) — Self-hosted control server for Tailscale ☆`46,506`
1. [charmbracelet/bubbletea](https://github.com/charmbracelet/bubbletea) — A powerful little TUI framework ☆`46,054`
1. [spf13/cobra](https://github.com/spf13/cobra) — A Commander for modern Go CLI interactions ☆`44,968`
1. [schollz/croc](https://github.com/schollz/croc) — Easily and securely send things from one computer to another ☆`41,116`
1. [pingcap/tidb](https://github.com/pingcap/tidb) — Cloud-native distributed SQL DB ☆`40,805`
1. [gofiber/fiber](https://github.com/gofiber/fiber) — Express inspired web framework written in Go ☆`40,420`
1. [tailscale/tailscale](https://github.com/tailscale/tailscale) — The easiest, most secure way to use WireGuard and 2FA. ☆`40,385`
1. [aquasecurity/trivy](https://github.com/aquasecurity/trivy) — Finds vulnerabilities and secrets in images and repos ☆`40,053`
1. [go-gorm/gorm](https://github.com/go-gorm/gorm) — The fantastic ORM library for Golang, aims to be developer friendly ☆`40,013`
1. [harness/harness](https://github.com/harness/harness) — End-to-end developer platform ☆`39,034`
1. [istio/istio](https://github.com/istio/istio) — Connect, secure, control, and observe services. ☆`38,563`
1. [restic/restic](https://github.com/restic/restic) — Fast, secure backup program ☆`37,729`
1. [seaweedfs/seaweedfs](https://github.com/seaweedfs/seaweedfs) — Fast distributed storage for blobs ☆`36,434`
1. [derailed/k9s](https://github.com/derailed/k9s) — Kubernetes CLI To Manage Your Clusters In Style! ☆`35,215`
1. [k3s-io/k3s](https://github.com/k3s-io/k3s) — Lightweight Kubernetes ☆`34,667`
1. [zeromicro/go-zero](https://github.com/zeromicro/go-zero) — Microservices framework with CLI tools ☆`33,458`
1. [labstack/echo](https://github.com/labstack/echo) — High performance, minimalist Go web framework ☆`32,914`
1. [cockroachdb/cockroach](https://github.com/cockroachdb/cockroach) — Cloud native distributed SQL database ☆`32,658`
1. [grafana/k6](https://github.com/grafana/k6) — A modern load testing tool, using Go and JavaScript ☆`32,479`
1. [beego/beego](https://github.com/beego/beego) — High-performance web framework ☆`32,472`
1. [kubernetes/minikube](https://github.com/kubernetes/minikube) — Run Kubernetes locally ☆`32,289`
1. [abiosoft/colima](https://github.com/abiosoft/colima) — Container runtimes on macOS (and Linux) with minimal setup ☆`31,953`
1. [influxdata/influxdb](https://github.com/influxdata/influxdb) — Scalable datastore for metrics, events, and real-time analytics ☆`31,849`
1. [netbirdio/netbird](https://github.com/netbirdio/netbird) — Mesh network across machines you control ☆`31,566`
1. [spf13/viper](https://github.com/spf13/viper) — Go configuration with fangs ☆`30,622`
1. [helm/helm](https://github.com/helm/helm) — The Kubernetes Package Manager ☆`30,605`
1. [goharbor/harbor](https://github.com/goharbor/harbor) — Container registry with access control and scanning ☆`29,853`
1. [grafana/loki](https://github.com/grafana/loki) — Like Prometheus, but for logs. ☆`29,364`
1. [fyne-io/fyne](https://github.com/fyne-io/fyne) — Cross platform GUI toolkit in Go inspired by Material Design ☆`28,874`
1. [stretchr/testify](https://github.com/stretchr/testify) — Assertions and mocks for testing ☆`26,264`
1. [go-kratos/kratos](https://github.com/go-kratos/kratos) — Your ultimate Go microservices framework for the cloud-native era. ☆`26,048`
1. [pulumi/pulumi](https://github.com/pulumi/pulumi) — Pulumi - Infrastructure as Code in any programming language ☆`25,980`
1. [cilium/cilium](https://github.com/cilium/cilium) — eBPF-based Networking, Security, and Observability ☆`25,960`
1. [sirupsen/logrus](https://github.com/sirupsen/logrus) — Structured, pluggable logging for Go. ☆`25,776`
1. [gocolly/colly](https://github.com/gocolly/colly) — Web scraping framework for Go ☆`25,610`
1. [tsenart/vegeta](https://github.com/tsenart/vegeta) — HTTP load testing tool and library. It's over 9000! ☆`25,261`
1. [dolthub/dolt](https://github.com/dolthub/dolt) — Dolt – Git for Data ☆`25,057`
1. [go-delve/delve](https://github.com/go-delve/delve) — Delve is a debugger for the Go programming language. ☆`24,986`
1. [temporalio/temporal](https://github.com/temporalio/temporal) — Temporal service ☆`24,900`
1. [charmbracelet/gum](https://github.com/charmbracelet/gum) — A tool for glamorous shell scripts ☆`24,803`
1. [argoproj/argo-cd](https://github.com/argoproj/argo-cd) — Declarative Continuous Deployment for Kubernetes ☆`24,764`
1. [FiloSottile/age](https://github.com/FiloSottile/age) — Simple encryption tool ☆`24,763`
1. [uber-go/zap](https://github.com/uber-go/zap) — Fast structured logging ☆`24,705`
1. [urfave/cli](https://github.com/urfave/cli) — Fast CLI framework for Go ☆`24,332`
1. [air-verse/air](https://github.com/air-verse/air) — Live reload for Go apps ☆`24,164`
1. [valyala/fasthttp](https://github.com/valyala/fasthttp) — Fast HTTP package for Go ☆`23,522`
1. [jaegertracing/jaeger](https://github.com/jaegertracing/jaeger) — Distributed tracing platform ☆`23,488`
1. [go-chi/chi](https://github.com/go-chi/chi) — Lightweight idiomatic HTTP router ☆`23,298`
1. [grpc/grpc-go](https://github.com/grpc/grpc-go) — The Go language implementation of gRPC. HTTP/2 based RPC ☆`23,135`
1. [micro/go-micro](https://github.com/micro/go-micro) — A framework for agents, tools and services ☆`23,076`
1. [lima-vm/lima](https://github.com/lima-vm/lima) — Linux virtual machines, with a focus on running containers ☆`22,570`
1. [redis/go-redis](https://github.com/redis/go-redis) — Redis Go client ☆`22,291`
1. [dgraph-io/dgraph](https://github.com/dgraph-io/dgraph) — high-performance graph database for real-time use cases ☆`21,854`
1. [containerd/containerd](https://github.com/containerd/containerd) — An open and reliable container runtime ☆`21,562`
1. [samber/lo](https://github.com/samber/lo) — Lodash-style utilities for Go ☆`21,454`
1. [vitessio/vitess](https://github.com/vitessio/vitess) — Database clustering for MySQL ☆`21,445`
1. [nats-io/nats-server](https://github.com/nats-io/nats-server) — High-performance NATS message server ☆`21,342`
1. [qax-os/excelize](https://github.com/qax-os/excelize) — Excel XLSX library for Go ☆`21,166`
1. [gravitational/teleport](https://github.com/gravitational/teleport) — Access gateway for servers, Kubernetes, and databases ☆`21,164`
1. [gofr-dev/gofr](https://github.com/gofr-dev/gofr) — Microservice framework for Go ☆`20,766`
1. [antonmedv/fx](https://github.com/antonmedv/fx) — Terminal JSON viewer & processor ☆`20,730`
1. [apache/casbin](https://github.com/apache/casbin) — Authorization library for Go ☆`20,530`
1. [go-playground/validator](https://github.com/go-playground/validator) — Struct and field validation for Go ☆`20,245`
1. [keploy/keploy](https://github.com/keploy/keploy) — API testing with auto mocks ☆`20,113`
1. [golangci/golangci-lint](https://github.com/golangci/golangci-lint) — Fast linters runner for Go ☆`19,570`
1. [google/cadvisor](https://github.com/google/cadvisor) — Reports resource use of running containers ☆`19,566`
1. [golang-migrate/migrate](https://github.com/golang-migrate/migrate) — Database migrations. CLI and Golang library. ☆`19,199`
1. [sqlc-dev/sqlc](https://github.com/sqlc-dev/sqlc) — Generate type-safe code from SQL ☆`18,608`
1. [slackhq/nebula](https://github.com/slackhq/nebula) — Overlay network for hosts you control ☆`18,603`
1. [VictoriaMetrics/VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) — Fast time series database and monitoring ☆`18,341`
1. [tinygo-org/tinygo](https://github.com/tinygo-org/tinygo) — Go compiler for microcontrollers ☆`18,190`
1. [rqlite/rqlite](https://github.com/rqlite/rqlite) — Lightweight distributed SQLite ☆`17,995`
1. [influxdata/telegraf](https://github.com/influxdata/telegraf) — Collects metrics, logs, and events ☆`17,938`
1. [ory/hydra](https://github.com/ory/hydra) — OAuth2 and OpenID Connect server ☆`17,703`
1. [ent/ent](https://github.com/ent/ent) — An entity framework for Go ☆`17,245`
1. [ipfs/kubo](https://github.com/ipfs/kubo) — IPFS daemon with CLI, HTTP gateway, and RPC ☆`17,196`


---

## 🌱 2 rising

> Updated in the last two months, and still under the star threshold. Newest first.

1. [balinomad/go-mockfs](https://github.com/balinomad/go-mockfs) — Filesystem mocks for Go tests, with errors and latency ☆`9`
1. [yanet-platform/xnetip](https://github.com/yanet-platform/xnetip) — Fast IPv4/IPv6 set operations with arbitrary masks ☆`1`



## Gophers

- [MariaLetta/free-gophers-pack](https://github.com/MariaLetta/free-gophers-pack) — This pack of 100+ gopher pictures and elements
- [keygx/Go-gopher-Vector](https://github.com/keygx/Go-gopher-Vector) — Go gopher Vector Data (.ai, .svg)
- [ashleymcnamara/gophers](https://github.com/ashleymcnamara/gophers) — Gopher Artwork by Ashley McNamara
- [sillecelik/go-gopher](https://github.com/sillecelik/go-gopher) — The Go Gopher Amigurumi Pattern
- [GolangUA/gopher-logos](https://github.com/GolangUA/gopher-logos) — adorable gopher logos
- [egonelbre/gophers](https://github.com/egonelbre/gophers) — gophers artwork
- [scraly/gophers](https://github.com/scraly/gophers) — Gopher artwork (Golang mascot)

## Contributing

Please see [CONTRIBUTING](.github/CONTRIBUTING.md) for details.

## Feedback

Found something wrong? Open an issue or submit a pull request — contributions are welcome!

## Credits

- [avelino/awesome-go](https://github.com/avelino/awesome-go)
- [All Contributors](https://github.com/abordage/awesome-go/graphs/contributors)

## License

The MIT License (MIT). Please see [License File](LICENSE) for more information.