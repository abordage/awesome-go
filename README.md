# Awesome Go

![Awesome](https://raw.githubusercontent.com/abordage/schemas/main/badges/awesome.svg)
[![Last update](https://img.shields.io/github/last-commit/abordage/awesome-go?label=last%20update)](README.md)
![Repositories](https://img.shields.io/badge/repositories-1,127-06b6d4)
[![Contributors](https://img.shields.io/github/contributors/abordage/awesome-go?color=blue)](https://github.com/abordage/awesome-go/graphs/contributors)
![Total Stars](https://img.shields.io/badge/total%20stars-6,520,275-gold)
[![License](https://img.shields.io/github/license/abordage/awesome-go)](LICENSE)

**Automated. Curated. Ranked.**

Go libraries, tools, and applications from the community. This awesome list is automatically maintained with daily GitHub API updates. Projects are re-ranked daily based on current activity metrics.

**Daily process:** Merge community PRs → Scan repos → Filter stale projects → Recalculate scores → Rebuild list

<details>
<summary>Contents</summary>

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

</details>


## AI & Machine Learning


<a id="ai--machine-learning--ai-apis"></a>
**AI APIs**

- Calls the OpenAI API, including chat, images, and audio [sashabaranov/go-openai](https://github.com/sashabaranov/go-openai) ☆`10,811`
- Calls the wit.ai HTTP API [wit-ai/wit-go](https://github.com/wit-ai/wit-go) ☆`170`

<a id="ai--machine-learning--artificial-intelligence"></a>
**Artificial Intelligence**

- Runs open models on your machine, or through its cloud [ollama/ollama](https://github.com/ollama/ollama) ☆`189,542`
- Runs open models for chat, images, and speech on your machines [mudler/LocalAI](https://github.com/mudler/LocalAI) ☆`50,765`
- Routes one OpenAI-style API to many model providers [maximhq/bifrost](https://github.com/maximhq/bifrost) ☆`10,309`
- Builds LLM apps in Go from chains, tools, and models [tmc/langchaingo](https://github.com/tmc/langchaingo) ☆`9,813`
- Stores embeddings in the process, with no separate database [philippgille/chromem-go](https://github.com/philippgille/chromem-go) ☆`1,079`
- Finds and calls UTCP tools from one client [universal-tool-calling-protocol/go-utcp](https://github.com/universal-tool-calling-protocol/go-utcp) ☆`139`
- Picks an Ollama server and fails over when one is down [presbrey/ollamafarm](https://github.com/presbrey/ollamafarm) ☆`103`

<a id="ai--machine-learning--machine-learning"></a>
**Machine Learning**

- Trains and runs models in Go, with GPU math [gomlx/gomlx](https://github.com/gomlx/gomlx) ☆`1,708`
- Classifies text with a naive Bayes model [jbrukh/bayesian](https://github.com/jbrukh/bayesian) ☆`815`
- Runs ONNX transformer pipelines for text, vision, and audio [knights-analytics/hugot](https://github.com/knights-analytics/hugot) ☆`668`
- Trains a small feed-forward network on the CPU [patrikeh/go-deep](https://github.com/patrikeh/go-deep) ☆`555`
## Audio & Video


<a id="audio--video--audio"></a>
**Audio**

- Plays sound from memory or a stream, with no Cgo [ebitengine/oto](https://github.com/ebitengine/oto) ☆`1,992`
- Plays and records audio through PortAudio [gordonklaus/portaudio](https://github.com/gordonklaus/portaudio) ☆`845`
- Plays and captures audio through miniaudio [gen2brain/malgo](https://github.com/gen2brain/malgo) ☆`441`
- Reads FLAC streams, frames, and metadata [mewkiz/flac](https://github.com/mewkiz/flac) ☆`368`
- Decodes MP3 frames into PCM [tosone/minimp3](https://github.com/tosone/minimp3) ☆`135`

<a id="audio--video--images"></a>
**Images**

- Calls OpenCV 4 for computer vision [hybridgroup/gocv](https://github.com/hybridgroup/gocv) ☆`7,521`
- Processes images in parallel, in pure Go [anthonynsimon/bild](https://github.com/anthonynsimon/bild) ☆`4,222`
- Resizes and transforms images through an HTTP server [cshum/imagor](https://github.com/cshum/imagor) ☆`4,073`
- Resizes images in front of your own storage [thoas/picfit](https://github.com/thoas/picfit) ☆`2,340`
- Calls ImageMagick through the MagickWand C API [gographics/imagick](https://github.com/gographics/imagick) ☆`1,878`
- Draws vector graphics to SVG, PDF, and raster images [tdewolff/canvas](https://github.com/tdewolff/canvas) ☆`1,852`
- Resizes and processes images through libvips [davidbyttow/govips](https://github.com/davidbyttow/govips) ☆`1,685`
- Draws a QR code from version 1 through 40 [yeqown/go-qrcode](https://github.com/yeqown/go-qrcode) ☆`868`
- Encodes lossless WebP without libwebp [HugoSmits86/nativewebp](https://github.com/HugoSmits86/nativewebp) ☆`461`
- Hides a file in an image and reads it back [auyer/steganography](https://github.com/auyer/steganography) ☆`353`
- Encodes and decodes lossy and lossless WebP, with no cgo [kolesa-team/go-webp](https://github.com/kolesa-team/go-webp) ☆`320`
- Reads and writes glTF and GLB files [qmuntal/gltf](https://github.com/qmuntal/gltf) ☆`290`
- Transforms images over HTTP, including WebP and AVIF [Pixboost/transformimgs](https://github.com/Pixboost/transformimgs) ☆`293`
- Draws with cairo and can use a Go image [ungerik/go-cairo](https://github.com/ungerik/go-cairo) ☆`152`
- Draws GitHub-style identicon avatars [aofei/cameron](https://github.com/aofei/cameron) ☆`131`
- Encodes, styles, and decodes a QR code [piglig/go-qr](https://github.com/piglig/go-qr) ☆`71`

<a id="audio--video--video"></a>
**Video**

- Calls FFmpeg through Go bindings for n9.0 [asticode/go-astiav](https://github.com/asticode/go-astiav) ☆`752`
- Reads and writes SRT, WebVTT, ASS, and TTML subtitles [asticode/go-astisub](https://github.com/asticode/go-astisub) ☆`728`
- Parses and writes fragmented and progressive MP4 files [Eyevinn/mp4ff](https://github.com/Eyevinn/mp4ff) ☆`671`
- Demuxes and muxes MPEG transport streams [asticode/go-astits](https://github.com/asticode/go-astits) ☆`619`
- Plays media through libVLC [adrg/libvlc-go](https://github.com/adrg/libvlc-go) ☆`509`
- Parses and writes HLS m3u8 playlists [Eyevinn/hls-m3u8](https://github.com/Eyevinn/hls-m3u8) ☆`74`
- Watches IP cameras and records when it sees a person or a car [jonoton/scout](https://github.com/jonoton/scout) ☆`30`
- Parses and writes MPEG-DASH manifests [unki2aut/go-mpd](https://github.com/unki2aut/go-mpd) ☆`32`
## Auth


<a id="auth--authentication"></a>
**Authentication**

- Serves OAuth 2.0 and OpenID Connect, and uses your login app [ory/hydra](https://github.com/ory/hydra) ☆`17,707`
- Signs users in through OAuth, OIDC, SAML, and LDAP [casdoor/casdoor](https://github.com/casdoor/casdoor) ☆`15,051`
- Creates and checks JSON Web Tokens [golang-jwt/jwt](https://github.com/golang-jwt/jwt) ☆`9,285`
- Signs a web app in through many OAuth providers [markbates/goth](https://github.com/markbates/goth) ☆`6,630`
- Acts as an OAuth 2.0 client [golang/oauth2](https://github.com/golang/oauth2) ☆`5,912`
- Adds modular login and account features to a web app [aarondl/authboss](https://github.com/aarondl/authboss) ☆`4,203`
- Loads and saves HTTP session data in middleware [alexedwards/scs](https://github.com/alexedwards/scs) ☆`2,649`
- Signs, encrypts, and checks JOSE tokens, including JWT [lestrrat-go/jwx](https://github.com/lestrrat-go/jwx) ☆`2,451`
- Golang OAuth2 server library [openshift/osin](https://github.com/openshift/osin) ☆`1,936`
- Go login handlers for authentication providers (OAuth1, OAuth2) [dghubble/gologin](https://github.com/dghubble/gologin) ☆`1,958`
- OpenID Connect client and server [zitadel/oidc](https://github.com/zitadel/oidc) ☆`1,932`
- An implementation of JOSE standards (JWE, JWS, JWT) in Go [go-jose/go-jose](https://github.com/go-jose/go-jose) ☆`554`
- Jeff provides the simplest way to manage web sessions in Go. [abraithwaite/jeff](https://github.com/abraithwaite/jeff) ☆`270`
- Goiabada is an OAuth2 / OpenID Connect server written in Go. [leodip/goiabada](https://github.com/leodip/goiabada) ☆`206`
- Straightforward HTTP session management [jellydator/sessionup](https://github.com/jellydator/sessionup) ☆`131`
- Encrypted API tokens [essentialkaos/branca](https://github.com/essentialkaos/branca) ☆`100`
- Simple JWT Golang [brianvoe/sjwt](https://github.com/brianvoe/sjwt) ☆`123`
- Cookiestxt implement parser of cookies txt format [mengzhuo/cookiestxt](https://github.com/mengzhuo/cookiestxt) ☆`23`

<a id="auth--authorization"></a>
**Authorization**

- Authorization library for Go [apache/casbin](https://github.com/apache/casbin) ☆`20,536`
- Fine-grained authorization server [openfga/openfga](https://github.com/openfga/openfga) ☆`6,257`
- Customizable permission server [ory/keto](https://github.com/ory/keto) ☆`5,428`
- Open core authorization layer [cerbos/cerbos](https://github.com/cerbos/cerbos) ☆`4,679`
## Bots & Chat


<a id="bots--chat--bot-frameworks"></a>
**Bot Frameworks**

- Telebot is a Telegram bot framework in Go. [tucnak/telebot](https://github.com/tucnak/telebot) ☆`4,656`
- Telegram Bot API Go framework [go-telegram/bot](https://github.com/go-telegram/bot) ☆`1,898`
- Telegram Bot API library for Go [mymmrac/telego](https://github.com/mymmrac/telego) ☆`1,084`
- A Golang library and framework for the Discord API. [diamondburned/arikawa](https://github.com/diamondburned/arikawa) ☆`610`
- An elegant and concurrent library for the Telegram bot API in Go. [NicoNex/echotron](https://github.com/NicoNex/echotron) ☆`447`
- Go irc client for twitch.tv [gempir/go-twitch-irc](https://github.com/gempir/go-twitch-irc) ☆`405`
- Slack bot for Jenkins, Jira, PRs [innogames/slack-bot](https://github.com/innogames/slack-bot) ☆`211`
- Telegram Bot API client [mr-linch/go-tg](https://github.com/mr-linch/go-tg) ☆`138`
- Client lib for Telegram bot api [onrik/micha](https://github.com/onrik/micha) ☆`35`

<a id="bots--chat--chat-apis"></a>
**Chat APIs**

- (Golang) Go bindings for Discord [bwmarrin/discordgo](https://github.com/bwmarrin/discordgo) ☆`5,999`
- Slack API in Go [slack-go/slack](https://github.com/slack-go/slack) ☆`4,979`
- A Facebook Graph API SDK For Go. [huandu/facebook](https://github.com/huandu/facebook) ☆`1,495`
- Lark/Feishu Open API SDK [chyroc/lark](https://github.com/chyroc/lark) ☆`476`
- Feishu/Lark SDK for Go [go-lark/lark](https://github.com/go-lark/lark) ☆`248`
- Next-gen Discord API library [switchupcb/disgo](https://github.com/switchupcb/disgo) ☆`116`
## CLI & Terminal


<a id="cli--terminal--advanced-console-uis"></a>
**Advanced Console UIs**

- A powerful little TUI framework [charmbracelet/bubbletea](https://github.com/charmbracelet/bubbletea) ☆`46,101`
- Terminal JSON viewer & processor [antonmedv/fx](https://github.com/antonmedv/fx) ☆`20,731`
- Golang terminal dashboard [gizak/termui](https://github.com/gizak/termui) ☆`13,592`
- Style definitions for nice terminal layouts [charmbracelet/lipgloss](https://github.com/charmbracelet/lipgloss) ☆`12,207`
- Minimalist Go package aimed at creating Console User Interfaces. [jroimartin/gocui](https://github.com/jroimartin/gocui) ☆`10,623`
- TUI components for Bubble Tea [charmbracelet/bubbles](https://github.com/charmbracelet/bubbles) ☆`9,094`
- Modern terminal output library [pterm/pterm](https://github.com/pterm/pterm) ☆`5,571`
- Interactive prompts for Go [c-bata/go-prompt](https://github.com/c-bata/go-prompt) ☆`5,498`
- Thread-safe progress bar [schollz/progressbar](https://github.com/schollz/progressbar) ☆`4,704`
- ASCII line graphs in terminal [guptarohit/asciigraph](https://github.com/guptarohit/asciigraph) ☆`3,109`
- Terminal-based dashboard [mum4k/termdash](https://github.com/mum4k/termdash) ☆`3,048`
- Terminal spinner indicators [briandowns/spinner](https://github.com/briandowns/spinner) ☆`2,534`
- Multi progress bar [vbauerster/mpb](https://github.com/vbauerster/mpb) ☆`2,513`
- Terminal color support [muesli/termenv](https://github.com/muesli/termenv) ☆`2,031`
- Terminal color rendering [gookit/color](https://github.com/gookit/color) ☆`1,607`
- ANSI colors for Printf [logrusorgru/aurora](https://github.com/logrusorgru/aurora) ☆`1,494`
- Check if terminal is TTY [mattn/go-isatty](https://github.com/mattn/go-isatty) ☆`927`
- Colorable writer for Windows [mattn/go-colorable](https://github.com/mattn/go-colorable) ☆`820`
- Render highly customizable boxes in the terminal [box-cli-maker/box-cli-maker](https://github.com/box-cli-maker/box-cli-maker) ☆`668`
- Table component for Bubble Tea [Evertras/bubble-table](https://github.com/Evertras/bubble-table) ☆`576`
- TUI application written in GO inspired by tiny-care-terminal [DMcP89/tinycare-tui](https://github.com/DMcP89/tinycare-tui) ☆`22`

<a id="cli--terminal--standard-cli"></a>
**Standard CLI**

- A Commander for modern Go CLI interactions [spf13/cobra](https://github.com/spf13/cobra) ☆`44,996`
- Fast CLI framework for Go [urfave/cli](https://github.com/urfave/cli) ☆`24,334`
- Scripting shell for Go [elves/elvish](https://github.com/elves/elvish) ☆`6,403`
- Command-line notebook [dnote/dnote](https://github.com/dnote/dnote) ☆`3,105`
- POSIX/GNU-style flags [spf13/pflag](https://github.com/spf13/pflag) ☆`2,789`
- Command-line option parser [jessevdk/go-flags](https://github.com/jessevdk/go-flags) ☆`2,695`
- Struct-based argument parsing [alexflint/go-arg](https://github.com/alexflint/go-arg) ☆`2,300`
- Multi-shell completion binary [carapace-sh/carapace-bin](https://github.com/carapace-sh/carapace-bin) ☆`2,036`
- Build and run unikernels [nanovms/ops](https://github.com/nanovms/ops) ☆`1,535`
- Multi-shell completion library [carapace-sh/carapace](https://github.com/carapace-sh/carapace) ☆`1,508`
- Pure Go line editor with history, inspired by linenoise [peterh/liner](https://github.com/peterh/liner) ☆`1,101`
- Generate ASCII tree from Markdown [ddddddO/gtree](https://github.com/ddddddO/gtree) ☆`366`
- Shell library with inputrc [reeflective/readline](https://github.com/reeflective/readline) ☆`154`
- Generate flags from structs [urfave/sflags](https://github.com/urfave/sflags) ☆`168`
- POSIX-compliant CLI parser [hedzr/cmdr](https://github.com/hedzr/cmdr) ☆`143`
- Console library for Cobra [reeflective/console](https://github.com/reeflective/console) ☆`118`
- Minimal but powerful CLI [jxskiss/mcli](https://github.com/jxskiss/mcli) ☆`47`
- CLI library for Go [hashicorp/cli](https://github.com/hashicorp/cli) ☆`42`
- Readline for Go [nyaosorg/go-readline-ny](https://github.com/nyaosorg/go-readline-ny) ☆`38`
- Multi-shell completion library [carapace-sh/carapace-spec](https://github.com/carapace-sh/carapace-spec) ☆`37`
- Command line option parser with completion [DavidGamba/go-getoptions](https://github.com/DavidGamba/go-getoptions) ☆`59`
## Concurrency


<a id="concurrency--actor-model"></a>
**Actor Model**

- Ultra fast distributed actors for Go [asynkron/protoactor-go](https://github.com/asynkron/protoactor-go) ☆`5,524`
- Actor framework with network transparency [ergo-services/ergo](https://github.com/ergo-services/ergo) ☆`4,713`
- Blazingly fast and light-weight Actor engine written in Golang [anthdm/hollywood](https://github.com/anthdm/hollywood) ☆`2,352`
- Distributed actor framework [Tochemey/goakt](https://github.com/Tochemey/goakt) ☆`398`

<a id="concurrency--goroutines"></a>
**Goroutines**

- Ants is the most powerful and reliable pooling solution for Go. [panjf2000/ants](https://github.com/panjf2000/ants) ☆`14,523`
- Resque-compatible background worker [benmanns/goworker](https://github.com/benmanns/goworker) ☆`2,846`
- High-performance worker pool [alitto/pond](https://github.com/alitto/pond) ☆`2,203`
- Channel-based concurrency toolkit [destel/rill](https://github.com/destel/rill) ☆`1,896`
- Actor model library [vladopajic/go-actor](https://github.com/vladopajic/go-actor) ☆`313`
- Async computation package [reugn/async](https://github.com/reugn/async) ☆`315`
- ThreadLocal for Go [timandy/routine](https://github.com/timandy/routine) ☆`292`
- In-memory job queue [mborders/artifex](https://github.com/mborders/artifex) ☆`215`

<a id="concurrency--stream-processing"></a>
**Stream Processing**

- Stream processing library [reugn/go-streams](https://github.com/reugn/go-streams) ☆`2,179`
- ETL toolset for Go [Breeze0806/go-etl](https://github.com/Breeze0806/go-etl) ☆`193`
- Java Streams port for Go [mariomac/gostream](https://github.com/mariomac/gostream) ☆`174`
- Machine is a workflow/pipeline library for processing data [fulminate-io/machine](https://github.com/fulminate-io/machine) ☆`168`
- IO, Stream and Fiber for Go, in the style of cats and fs2 [Primetalk/goio](https://github.com/Primetalk/goio) ☆`91`
- SQL-based stream processing for IoT [rulego/streamsql](https://github.com/rulego/streamsql) ☆`66`
## Configuration

- Go configuration with fangs [spf13/viper](https://github.com/spf13/viper) ☆`30,646`
- Parse environment variables to structs [caarlos0/env](https://github.com/caarlos0/env) ☆`6,365`
- Lightweight config management [knadh/koanf](https://github.com/knadh/koanf) ☆`4,259`
- Command-line parser for Go [alecthomas/kong](https://github.com/alecthomas/kong) ☆`3,217`
- XDG Base Directory implementation [adrg/xdg](https://github.com/adrg/xdg) ☆`1,033`
- Simple config loader [cristalhq/aconfig](https://github.com/cristalhq/aconfig) ☆`657`
- Config management with formats [gookit/config](https://github.com/gookit/config) ☆`584`
- Simplest config loader for Go [nil-go/konf](https://github.com/nil-go/konf) ☆`397`
- Hjson for Go [hjson/hjson-go](https://github.com/hjson/hjson-go) ☆`360`
- Minimalist config library [kkyr/fig](https://github.com/kkyr/fig) ☆`381`
- Env config library [vrischmann/envconfig](https://github.com/vrischmann/envconfig) ☆`250`
- Zero-effort config management [chaindead/zerocfg](https://github.com/chaindead/zerocfg) ☆`201`
- HOCON config library for Go [gurkankaymak/hocon](https://github.com/gurkankaymak/hocon) ☆`91`
- Set struct fields from env, flags, files [BoRuDar/configuration](https://github.com/BoRuDar/configuration) ☆`108`
- AWS System Manager interface [PaddleHQ/go-aws-ssm](https://github.com/PaddleHQ/go-aws-ssm) ☆`66`
- Lightweight config management [omeid/uconfig](https://github.com/omeid/uconfig) ☆`75`
- Declarative configuration [num30/config](https://github.com/num30/config) ☆`61`
- Basic Configuration Language [wkhere/bcl](https://github.com/wkhere/bcl) ☆`34`
- Easy env variable handling [sakirsensoy/genv](https://github.com/sakirsensoy/genv) ☆`45`
- YAML config framework [romshark/yamagiconf](https://github.com/romshark/yamagiconf) ☆`19`
- Config struct decoder [greencoda/confiq](https://github.com/greencoda/confiq) ☆`39`
- Unify env and flag parsing [atelpis/enflag](https://github.com/atelpis/enflag) ☆`39`
- Read/set map, slice, JSON data [deatil/go-array](https://github.com/deatil/go-array) ☆`23`
- Zero-dep env package [nasermirzaei89/env](https://github.com/nasermirzaei89/env) ☆`22`
## Data Formats


<a id="data-formats--json"></a>
**JSON**

- Fast JSON value extraction [tidwall/gjson](https://github.com/tidwall/gjson) ☆`15,585`
- A blazingly fast JSON serializing & deserializing library [bytedance/sonic](https://github.com/bytedance/sonic) ☆`9,675`
- Fast JSON parser for Go [valyala/fastjson](https://github.com/valyala/fastjson) ☆`2,469`
- Optimized JSON for Go [ohler55/ojg](https://github.com/ohler55/ojg) ☆`956`
- JSON Patch diff computation [wI2L/jsondiff](https://github.com/wI2L/jsondiff) ☆`632`
- Unstructured JSON solution [Andrew-M-C/go.jsonvalue](https://github.com/Andrew-M-C/go.jsonvalue) ☆`201`
- High-performance JSON iterator [romshark/jscan](https://github.com/romshark/jscan) ☆`101`
- Minimal JSON parser [iOliverNguyen/ujson](https://github.com/iOliverNguyen/ujson) ☆`85`
- Colorized JSON output [neilotoole/jsoncolor](https://github.com/neilotoole/jsoncolor) ☆`54`
- Nested property access for maps and slices [simonnilsson/ask](https://github.com/simonnilsson/ask) ☆`59`

<a id="data-formats--serialization"></a>
**Serialization**

- Protocol buffers for Go [golang/protobuf](https://github.com/golang/protobuf) ☆`10,081`
- Codec for msgpack, cbor, json [ugorji/go](https://github.com/ugorji/go) ☆`1,970`
- CBOR codec with extensions [fxamacker/cbor](https://github.com/fxamacker/cbor) ☆`1,112`
- Goavro is a library that encodes and decodes Avro data. [linkedin/goavro](https://github.com/linkedin/goavro) ☆`1,075`
- CSV to struct mapping [jszwec/csvutil](https://github.com/jszwec/csvutil) ☆`1,036`
- Fixed width file parser [o1egl/fwencoder](https://github.com/o1egl/fwencoder) ☆`27`

<a id="data-formats--xml"></a>
**XML**

- Generate Go struct from XML [miku/zek](https://github.com/miku/zek) ☆`820`
- XPath for Go [antchfx/xpath](https://github.com/antchfx/xpath) ☆`743`
- XPath XML query [antchfx/xmlquery](https://github.com/antchfx/xmlquery) ☆`490`
## Data Structures


<a id="data-structures--bit-packing-and-compression"></a>
**Bit-packing and Compression**

- Compressed bitmaps for Go [RoaringBitmap/roaring](https://github.com/RoaringBitmap/roaring) ☆`2,958`
- Zero-allocation binary encoding [iancmcc/bingo](https://github.com/iancmcc/bingo) ☆`52`

<a id="data-structures--bloom-and-cuckoo-filters"></a>
**Bloom and Cuckoo Filters**

- Bloom filter implementation [bits-and-blooms/bloom](https://github.com/bits-and-blooms/bloom) ☆`2,838`
- Probabilistic data structures for streams [tylertreat/BoomFilters](https://github.com/tylertreat/BoomFilters) ☆`1,646`
- Bloom filter compatible with pybloom [OldPanda/bloomfilter](https://github.com/OldPanda/bloomfilter) ☆`21`

<a id="data-structures--maps"></a>
**Maps**

- Thread-safe concurrent hash map [mhmtszr/concurrent-swiss-map](https://github.com/mhmtszr/concurrent-swiss-map) ☆`259`
- A thread-safe concurrent map for go [lrita/cmap](https://github.com/lrita/cmap) ☆`104`
- Generic map library for Go [goradd/maps](https://github.com/goradd/maps) ☆`54`
- Python-like dictionaries for Go [srfrog/dict](https://github.com/srfrog/dict) ☆`48`

<a id="data-structures--miscellaneous"></a>
**Miscellaneous**

- Performant, threadsafe data structures [Workiva/go-datastructures](https://github.com/Workiva/go-datastructures) ☆`7,980`
- Generic set type for Go [deckarep/golang-set](https://github.com/deckarep/golang-set) ☆`4,784`
- Go package implementing bitsets [bits-and-blooms/bitset](https://github.com/bits-and-blooms/bitset) ☆`1,514`
- Data structures modeled on C++ STL [liyue201/gostl](https://github.com/liyue201/gostl) ☆`1,146`
- HyperLogLog with optimizations [axiomhq/hyperloglog](https://github.com/axiomhq/hyperloglog) ☆`1,060`
- Simple dense bitmap index in Go with binary operators [kelindar/bitmap](https://github.com/kelindar/bitmap) ☆`386`
- Go implementation of Count-Min-Log [seiflotfy/count-min-log](https://github.com/seiflotfy/count-min-log) ☆`70`
- Generic, zero-alloc, 100%-test covered Quadtree for golang [s0rg/quadtree](https://github.com/s0rg/quadtree) ☆`41`
- Paralleling pipeline [nazar256/parapipe](https://github.com/nazar256/parapipe) ☆`38`
- Simple set data structure [StudioSol/set](https://github.com/StudioSol/set) ☆`30`
- Merkle hash trees [bobg/merkle](https://github.com/bobg/merkle) ☆`24`

<a id="data-structures--queues"></a>
**Queues**

- Fast ring-buffer deque (double-ended queue) [gammazero/deque](https://github.com/gammazero/deque) ☆`792`
- Multiple queue implementations [adrianbrad/queue](https://github.com/adrianbrad/queue) ☆`371`
- SQLite-backed task queues [mikestefanello/backlite](https://github.com/mikestefanello/backlite) ☆`157`
## Databases


<a id="databases--caches"></a>
**Caches**

- A high performance memory-bound Go cache [dgraph-io/ristretto](https://github.com/dgraph-io/ristretto) ☆`7,017`
- Multi-store caching library [eko/gocache](https://github.com/eko/gocache) ☆`2,893`
- A high performance caching library for Go [maypok86/otter](https://github.com/maypok86/otter) ☆`2,722`
- Fast in-memory cache for Go [VictoriaMetrics/fastcache](https://github.com/VictoriaMetrics/fastcache) ☆`2,375`
- An in-memory cache with item expiration and generics [jellydator/ttlcache](https://github.com/jellydator/ttlcache) ☆`1,320`
- Caching with advanced concurrency [viccon/sturdyc](https://github.com/viccon/sturdyc) ☆`1,288`
- Embeddable and distributed in-memory alternative to Redis. [EchoVault/SugarDB](https://github.com/EchoVault/SugarDB) ☆`538`
- High performance in-memory cache [Yiling-J/theine-go](https://github.com/Yiling-J/theine-go) ☆`381`
- In-memory caching library for read-intensive Go applications [samber/hot](https://github.com/samber/hot) ☆`283`
- GC-less, fast and generic LRU cache for Go [elastic/go-freelru](https://github.com/elastic/go-freelru) ☆`272`
- Preemptive optimistic caching [naughtygopher/pocache](https://github.com/naughtygopher/pocache) ☆`238`
- Sharded in-memory KV cache [OrlovEvgeny/go-mcache](https://github.com/OrlovEvgeny/go-mcache) ☆`107`
- A zero-dependency generic in-memory cache Go library [erni27/imcache](https://github.com/erni27/imcache) ☆`123`
- High-performance generic cache [mdaliyan/icache](https://github.com/mdaliyan/icache) ☆`23`

<a id="databases--database-schema-migration"></a>
**Database Schema Migration**

- Database migrations. CLI and Golang library. [golang-migrate/migrate](https://github.com/golang-migrate/migrate) ☆`19,232`
- Database DevSecOps platform [bytebase/bytebase](https://github.com/bytebase/bytebase) ☆`14,774`
- A database migration tool. Supports SQL migrations and Go functions. [pressly/goose](https://github.com/pressly/goose) ☆`11,902`
- Declarative schema migrations with schema-as-code workflows [ariga/atlas](https://github.com/ariga/atlas) ☆`8,868`
- A lightweight, framework-agnostic database migration tool. [amacneil/dbmate](https://github.com/amacneil/dbmate) ☆`7,592`
- SQL schema migration tool for Go. [rubenv/sql-migrate](https://github.com/rubenv/sql-migrate) ☆`3,416`
- Declarative pure-SQL schema management for MySQL and MariaDB [skeema/skeema](https://github.com/skeema/skeema) ☆`1,383`
- Minimalistic database migration helper for Gorm ORM [go-gormigrate/gormigrate](https://github.com/go-gormigrate/gormigrate) ☆`1,179`
- SQL parsing and migration toolkit [sunary/sqlize](https://github.com/sunary/sqlize) ☆`125`
- A Go package to help write migrations with go-pg/pg. [robinjoseph08/go-pg-migrations](https://github.com/robinjoseph08/go-pg-migrations) ☆`87`
- Embedded schema migration package for Go [adlio/schema](https://github.com/adlio/schema) ☆`44`
- Database schema migrations on a per-library basis [Go] [muir/libschema](https://github.com/muir/libschema) ☆`19`

<a id="databases--database-tools"></a>
**Database Tools**

- Database clustering for MySQL [vitessio/vitess](https://github.com/vitessio/vitess) ☆`21,448`
- Streaming replication for SQLite. [benbjohnson/litestream](https://github.com/benbjohnson/litestream) ☆`14,854`
- Cross-platform client for PostgreSQL databases [sosedoff/pgweb](https://github.com/sosedoff/pgweb) ☆`9,570`
- A powerful mysql toolset with Go [go-mysql-org/go-mysql](https://github.com/go-mysql-org/go-mysql) ☆`4,980`
- PostgreSQL REST API server [prest/prest](https://github.com/prest/prest) ☆`4,641`
- Open-Source ClickHouse http proxy and load balancer [ContentSquare/chproxy](https://github.com/ContentSquare/chproxy) ☆`1,488`
- Advanced PostgreSQL scheduler [cybertec-postgresql/pg_timetable](https://github.com/cybertec-postgresql/pg_timetable) ☆`1,409`
- Effortless database administration tool [liweiyi88/onedump](https://github.com/liweiyi88/onedump) ☆`1,003`
- Redis RDB parser for Go [HDT3213/rdb](https://github.com/HDT3213/rdb) ☆`633`
- Batch inserts for ClickHouse [nikepan/clickhouse-bulk](https://github.com/nikepan/clickhouse-bulk) ☆`512`
- MySQL proxy with read/write split [wesql/wescale](https://github.com/wesql/wescale) ☆`316`
- Database gateway for building data-driven applications [gatewayd-io/gatewayd](https://github.com/gatewayd-io/gatewayd) ☆`291`
- Database benchmarking tool [sj14/dbbench](https://github.com/sj14/dbbench) ☆`117`
- Multi-tenancy for GORM [bartventer/gorm-multitenancy](https://github.com/bartventer/gorm-multitenancy) ☆`89`
- Safe access to production databases [kazhuravlev/database-gateway](https://github.com/kazhuravlev/database-gateway) ☆`40`
- Generate CSV from data models [codingconcepts/dg](https://github.com/codingconcepts/dg) ☆`46`

<a id="databases--databases-implemented-in-go"></a>
**Databases Implemented in Go**

- The Prometheus monitoring system and time series database. [prometheus/prometheus](https://github.com/prometheus/prometheus) ☆`68,292`
- Cloud-native vector database [milvus-io/milvus](https://github.com/milvus-io/milvus) ☆`46,830`
- Cloud-native distributed SQL DB [pingcap/tidb](https://github.com/pingcap/tidb) ☆`40,815`
- Cloud native distributed SQL database [cockroachdb/cockroach](https://github.com/cockroachdb/cockroach) ☆`32,673`
- Scalable datastore for metrics, events, and real-time analytics [influxdata/influxdb](https://github.com/influxdata/influxdb) ☆`31,853`
- Dolt – Git for Data [dolthub/dolt](https://github.com/dolthub/dolt) ☆`25,075`
- High-performance graph database for real-time use cases [dgraph-io/dgraph](https://github.com/dgraph-io/dgraph) ☆`21,854`
- Fast time series database and monitoring [VictoriaMetrics/VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) ☆`18,393`
- Lightweight distributed SQLite [rqlite/rqlite](https://github.com/rqlite/rqlite) ☆`17,998`
- Vector database for objects and embeddings [weaviate/weaviate](https://github.com/weaviate/weaviate) ☆`16,987`
- Fast key-value DB in Go. [dgraph-io/badger](https://github.com/dgraph-io/badger) ☆`15,954`
- Low-latency key/value engine on Valkey with storage tiers [dicedb/dicedb](https://github.com/dicedb/dicedb) ☆`10,777`
- An embedded key/value database for Go. [etcd-io/bbolt](https://github.com/etcd-io/bbolt) ☆`9,978`
- Immutable database with SQL [codenotary/immudb](https://github.com/codenotary/immudb) ☆`9,062`
- RocksDB/LevelDB inspired key-value database in Go [cockroachdb/pebble](https://github.com/cockroachdb/pebble) ☆`6,237`
- Fast key/value storage engine [rosedblabs/rosedb](https://github.com/rosedblabs/rosedb) ☆`4,888`
- Embeddable in-memory key/value DB [tidwall/buntdb](https://github.com/tidwall/buntdb) ☆`4,876`
- Redis re-implemented with SQL [nalgeon/redka](https://github.com/nalgeon/redka) ☆`4,569`
- Simple embeddable key/value store [nutsdb/nutsdb](https://github.com/nutsdb/nutsdb) ☆`3,590`
- Scalable time-series database [lindb/lindb](https://github.com/lindb/lindb) ☆`3,063`
- Key-value database with LSM and B+ tree [lotusdblabs/lotusdb](https://github.com/lotusdblabs/lotusdb) ☆`2,256`
- Embedded key-value store for read-heavy workloads written in Go [akrylysov/pogreb](https://github.com/akrylysov/pogreb) ☆`1,356`
- Embedded database for Go [objectbox/objectbox-go](https://github.com/objectbox/objectbox-go) ☆`1,274`
- Simple, fast key-val storage [couchbase/moss](https://github.com/couchbase/moss) ☆`1,013`
- Embedded database for accounts transactions. [claygod/transaction](https://github.com/claygod/transaction) ☆`137`
- Tiny Redis server in Go [xgzlucario/rotom](https://github.com/xgzlucario/rotom) ☆`43`

<a id="databases--distributed-storage"></a>
**Distributed Storage**

- Fast distributed storage for blobs [seaweedfs/seaweedfs](https://github.com/seaweedfs/seaweedfs) ☆`36,481`
- Distributed POSIX filesystem [juicedata/juicefs](https://github.com/juicedata/juicefs) ☆`14,813`

<a id="databases--interfaces-to-multiple-backends"></a>
**Interfaces to Multiple Backends**

- Key-value store abstraction [philippgille/gokv](https://github.com/philippgille/gokv) ☆`829`
- Transaction manager for Go [avito-tech/go-transaction-manager](https://github.com/avito-tech/go-transaction-manager) ☆`428`
- Generic Golang Key/Value trait for AWS storage services [fogfish/dynamo](https://github.com/fogfish/dynamo) ☆`24`
- Datastore Connectivity in go [viant/dsc](https://github.com/viant/dsc) ☆`38`

<a id="databases--nosql-database-drivers"></a>
**NoSQL Database Drivers**

- Redis Go client [redis/go-redis](https://github.com/redis/go-redis) ☆`22,296`
- Go client for Redis [gomodule/redigo](https://github.com/gomodule/redigo) ☆`9,841`
- The Official Golang driver for MongoDB [mongodb/mongo-go-driver](https://github.com/mongodb/mongo-go-driver) ☆`8,549`
- Go Memcached client library #golang [bradfitz/gomemcache](https://github.com/bradfitz/gomemcache) ☆`1,888`
- Go driver for MongoDB [qiniu/qmgo](https://github.com/qiniu/qmgo) ☆`1,354`
- MongoDB ODM for Go based on official driver [Kamva/mgm](https://github.com/Kamva/mgm) ☆`763`
- Aerospike Client Go [aerospike/aerospike-client-go](https://github.com/aerospike/aerospike-client-go) ☆`459`
- The Couchbase Go SDK [couchbase/gocb](https://github.com/couchbase/gocb) ☆`376`
- CouchDB client interface [go-kivik/kivik](https://github.com/go-kivik/kivik) ☆`346`
- Couchbase client in Go [couchbase/go-couchbase](https://github.com/couchbase/go-couchbase) ☆`321`
- MongoDB driver wrapper with generics [chenmingyong0423/go-mongox](https://github.com/chenmingyong0423/go-mongox) ☆`222`
- Binary Memcached client with sharding [aliexpressru/gomemcached](https://github.com/aliexpressru/gomemcached) ☆`23`

<a id="databases--orm"></a>
**ORM**

- The fantastic ORM library for Golang, aims to be developer friendly [go-gorm/gorm](https://github.com/go-gorm/gorm) ☆`40,019`
- An entity framework for Go [ent/ent](https://github.com/ent/ent) ☆`17,248`
- Generate a Go ORM tailored to your database schema. [aarondl/sqlboiler](https://github.com/aarondl/sqlboiler) ☆`6,977`
- SQL-first Golang ORM [uptrace/bun](https://github.com/uptrace/bun) ☆`5,009`
- Data access layer for databases [upper/db](https://github.com/upper/db) ☆`3,665`
- SQL builder with ORM generator [stephenafamo/bob](https://github.com/stephenafamo/bob) ☆`1,811`
- SQL builder with zero-config ORM [huandu/go-sqlbuilder](https://github.com/huandu/go-sqlbuilder) ☆`1,729`
- Modern ORM for Golang [go-rel/rel](https://github.com/go-rel/rel) ☆`788`
- CQL: Compiled Query Language [FrancoLiberali/cql](https://github.com/FrancoLiberali/cql) ☆`17`
- A simple package that encapsulates database operations. [hashicorp/go-dbw](https://github.com/hashicorp/go-dbw) ☆`19`

<a id="databases--query-language"></a>
**Query Language**

- Go generate based graphql server library [99designs/gqlgen](https://github.com/99designs/gqlgen) ☆`10,775`
- Query and modify data formats [TomWright/dasel](https://github.com/TomWright/dasel) ☆`8,231`
- GraphQL server with a focus on ease of use [graph-gophers/graphql-go](https://github.com/graph-gophers/graphql-go) ☆`4,751`
- Model Query Language (mql) is a query language for your database models. [hashicorp/mql](https://github.com/hashicorp/mql) ☆`67`
- JSONPath query library [AsaiYusuke/jsonpath](https://github.com/AsaiYusuke/jsonpath) ☆`32`

<a id="databases--relational-database-drivers"></a>
**Relational Database Drivers**

- MySQL driver for database/sql [go-sql-driver/mysql](https://github.com/go-sql-driver/mysql) ☆`15,294`
- PostgreSQL driver and toolkit for Go [jackc/pgx](https://github.com/jackc/pgx) ☆`14,602`
- Microsoft SQL server driver written in go language [denisenkom/go-mssqldb](https://github.com/denisenkom/go-mssqldb) ☆`1,880`
- Go bindings to SQLite using wasm2go [ncruces/go-sqlite3](https://github.com/ncruces/go-sqlite3) ☆`1,156`
- GO DRiver for ORacle DB [godror/godror](https://github.com/godror/godror) ☆`600`
- Golang SQLite without cgo [cvilsmeier/sqinn-go](https://github.com/cvilsmeier/sqinn-go) ☆`549`
- A Simple and Powerful Golang SQL Library [VinGarcia/ksql](https://github.com/VinGarcia/ksql) ☆`360`
- SurrealDB SDK for Golang [surrealdb/surrealdb.go](https://github.com/surrealdb/surrealdb.go) ☆`320`
- Firebird RDBMS sql driver for Go (golang) [nakagami/firebirdsql](https://github.com/nakagami/firebirdsql) ☆`269`
- Pure Go native and database/sql driver for YDB [ydb-platform/ydb-go-sdk](https://github.com/ydb-platform/ydb-go-sdk) ☆`184`
- A Go client for rqlite, the distributed database built on SQLite [rqlite/gorqlite](https://github.com/rqlite/gorqlite) ☆`189`
- Apache Calcite Go [apache/calcite-avatica-go](https://github.com/apache/calcite-avatica-go) ☆`126`

<a id="databases--sql-query-builders"></a>
**SQL Query Builders**

- Generate type-safe code from SQL [sqlc-dev/sqlc](https://github.com/sqlc-dev/sqlc) ☆`18,632`
- Generate Go code for databases [xo/dbtpl](https://github.com/xo/dbtpl) ☆`3,900`
- Type-safe SQL builder with codegen [go-jet/jet](https://github.com/go-jet/jet) ☆`3,844`
- SQL builder and query library for golang [doug-martin/goqu](https://github.com/doug-martin/goqu) ☆`2,678`
- A lightweight DSL & ORM which helps you to write SQL in Go. [lqs/sqlingo](https://github.com/lqs/sqlingo) ☆`457`
- Lightweight query builder [nullism/bqb](https://github.com/nullism/bqb) ☆`196`
- Go database query builder library for PostgreSQL [arthurkushman/buildsqlx](https://github.com/arthurkushman/buildsqlx) ☆`185`
- Fluent SQL - flexible and powerful SQL string builder [JiveGroup/FluentSQL](https://github.com/JiveGroup/FluentSQL) ☆`18`

<a id="databases--search-and-analytic-databases"></a>
**Search and Analytic Databases**

- The official Go client for Elasticsearch [elastic/go-elasticsearch](https://github.com/elastic/go-elasticsearch) ☆`6,068`
- Golang driver for ClickHouse [ClickHouse/clickhouse-go](https://github.com/ClickHouse/clickhouse-go) ☆`3,362`
- Fast trigram-based code search [sourcegraph/zoekt](https://github.com/sourcegraph/zoekt) ☆`2,127`
- Elasticsearch query builder for golang [sdqri/effdsl](https://github.com/sdqri/effdsl) ☆`35`
## DevOps & Build


<a id="devops--build--backup"></a>
**Backup**

- Open Source Continuous File Synchronization [syncthing/syncthing](https://github.com/syncthing/syncthing) ☆`91,546`
- Syncs files with cloud storage [rclone/rclone](https://github.com/rclone/rclone) ☆`61,608`
- Fast, secure backup program [restic/restic](https://github.com/restic/restic) ☆`37,830`
- Cloud backup tool [gilbertchen/duplicacy](https://github.com/gilbertchen/duplicacy) ☆`5,711`

<a id="devops--build--build-automation"></a>
**Build Automation**

- Live reload for Go apps [air-verse/air](https://github.com/air-verse/air) ☆`24,167`
- Fast cross-platform build tool inspired by Make [go-task/task](https://github.com/go-task/task) ☆`16,437`
- Markdown defined task runner. [joerdav/xc](https://github.com/joerdav/xc) ☆`1,418`
- Task automation Go library [goyek/goyek](https://github.com/goyek/goyek) ☆`702`
- Local-first CLI for defining and running your project's workflows. [flowexec/flow](https://github.com/flowexec/flow) ☆`139`

<a id="devops--build--cicd"></a>
**CI/CD**

- Run your GitHub Actions locally [nektos/act](https://github.com/nektos/act) ☆`72,902`
- End-to-end developer platform [harness/harness](https://github.com/harness/harness) ☆`39,049`
- Simple, powerful CI/CD engine [woodpecker-ci/woodpecker](https://github.com/woodpecker-ci/woodpecker) ☆`8,344`
- Enterprise CI/CD platform [ovh/cds](https://github.com/ovh/cds) ☆`4,850`
- Fast website link checker [raviqqe/muffet](https://github.com/raviqqe/muffet) ☆`2,620`
- The One CD for All {applications, platforms, operations} [pipe-cd/pipecd](https://github.com/pipe-cd/pipecd) ☆`1,380`
- Jenkins CLI allows you to manage your Jenkins in an easy way [jenkins-zh/jenkins-cli](https://github.com/jenkins-zh/jenkins-cli) ☆`430`
- Report test coverage threshold issues [vladopajic/go-test-coverage](https://github.com/vladopajic/go-test-coverage) ☆`244`
- Copy files via SSH for Drone [appleboy/drone-scp](https://github.com/appleboy/drone-scp) ☆`175`
- A tool for testing, building, signing, and publishing binaries. [nikogura/gomason](https://github.com/nikogura/gomason) ☆`70`
- Drone plugin for trigger Jenkins jobs. [appleboy/drone-jenkins](https://github.com/appleboy/drone-jenkins) ☆`43`

<a id="devops--build--containers"></a>
**Containers**

- Container ecosystem components [moby/moby](https://github.com/moby/moby) ☆`72,388`
- The Cloud Native Application Proxy [traefik/traefik](https://github.com/traefik/traefik) ☆`66,067`
- The lazier way to manage everything docker [jesseduffield/lazydocker](https://github.com/jesseduffield/lazydocker) ☆`53,604`
- Container runtimes on macOS (and Linux) with minimal setup [abiosoft/colima](https://github.com/abiosoft/colima) ☆`31,975`
- Container registry with access control and scanning [goharbor/harbor](https://github.com/goharbor/harbor) ☆`30,096`
- Linux virtual machines, with a focus on running containers [lima-vm/lima](https://github.com/lima-vm/lima) ☆`22,592`
- An open and reliable container runtime [containerd/containerd](https://github.com/containerd/containerd) ☆`21,570`
- Reports resource use of running containers [google/cadvisor](https://github.com/google/cadvisor) ☆`19,574`
- Runs containers from an OCI bundle [opencontainers/runc](https://github.com/opencontainers/runc) ☆`13,606`
- Stores and serves OCI container images [distribution/distribution](https://github.com/distribution/distribution) ☆`10,716`
- Build and deploy Go applications [ko-build/ko](https://github.com/ko-build/ko) ☆`8,601`
- Automate Docker container image updates [nicholas-fedor/watchtower](https://github.com/nicholas-fedor/watchtower) ☆`4,954`
- Reverse-engineering tool for docker environments [s0rg/decompose](https://github.com/s0rg/decompose) ☆`144`
- Docker for Go with MinGW toolchain [x1unix/docker-go-mingw](https://github.com/x1unix/docker-go-mingw) ☆`56`

<a id="devops--build--devops-utilities"></a>
**DevOps Utilities**

- Dashboards for metrics, logs, and traces [grafana/grafana](https://github.com/grafana/grafana) ☆`78,557`
- Self-hosted Git service [go-gitea/gitea](https://github.com/go-gitea/gitea) ☆`59,559`
- Finds vulnerabilities and secrets in images and repos [aquasecurity/trivy](https://github.com/aquasecurity/trivy) ☆`40,081`
- Like Prometheus, but for logs. [grafana/loki](https://github.com/grafana/loki) ☆`29,573`
- Collects metrics, logs, and events [influxdata/telegraf](https://github.com/influxdata/telegraf) ☆`17,944`
- Developer-oriented status page with alerting [TwiN/gatus](https://github.com/TwiN/gatus) ☆`13,067`
- OpenTelemetry Collector [open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector) ☆`7,849`
- Open device management [fleetdm/fleet](https://github.com/fleetdm/fleet) ☆`7,329`
- Making it easy to write shell-like scripts in Go [bitfield/script](https://github.com/bitfield/script) ☆`7,051`
- Stores distributed traces [grafana/tempo](https://github.com/grafana/tempo) ☆`5,611`
- Fullstack Workspace for Humans & Machines [taubyte/tau](https://github.com/taubyte/tau) ☆`5,183`
- Service health monitoring tool [megaease/easeprobe](https://github.com/megaease/easeprobe) ☆`2,298`
- Clone entire GitHub orgs [gabrie30/ghorg](https://github.com/gabrie30/ghorg) ☆`2,175`
- Modern Job Scheduler [ajvb/kala](https://github.com/ajvb/kala) ☆`2,157`
- Local CLI Copilot, powered by Ollama. [yusufcanb/tlm](https://github.com/yusufcanb/tlm) ☆`1,488`
- Automation engine with YAML config [ovh/utask](https://github.com/ovh/utask) ☆`1,415`
- A simple and powerful SSH keys manager [TimothyYe/skm](https://github.com/TimothyYe/skm) ☆`1,091`
- Command Line Interface for Scaleway [scaleway/scaleway-cli](https://github.com/scaleway/scaleway-cli) ☆`1,034`
- A simple and flexible health check library for Go. [alexliesenfeld/health](https://github.com/alexliesenfeld/health) ☆`834`
- Dev to cloud web apps made easy [kool-dev/kool](https://github.com/kool-dev/kool) ☆`725`
- Go version manager without root [kevincobain2000/gobrew](https://github.com/kevincobain2000/gobrew) ☆`431`
- Simple SSH protocol implementation [appleboy/easyssh-proxy](https://github.com/appleboy/easyssh-proxy) ☆`348`
- A CLI tool for Kafka [xitonix/trubka](https://github.com/xitonix/trubka) ☆`337`
- A simple, remotely configurable monitoring service. [thevxn/dish](https://github.com/thevxn/dish) ☆`279`
- Lightweight API gateway and proxy [jkaninda/goma-gateway](https://github.com/jkaninda/goma-gateway) ☆`187`
- Profile Terraform runs [datarootsio/tf-profile](https://github.com/datarootsio/tf-profile) ☆`162`
- Readiness probes for Kubernetes application [kazhuravlev/healthcheck](https://github.com/kazhuravlev/healthcheck) ☆`26`

<a id="devops--build--infrastructure"></a>
**Infrastructure**

- Pulumi - Infrastructure as Code in any programming language [pulumi/pulumi](https://github.com/pulumi/pulumi) ☆`25,993`
- Access gateway for servers, Kubernetes, and databases [gravitational/teleport](https://github.com/gravitational/teleport) ☆`21,179`
- Build machine images from config [hashicorp/packer](https://github.com/hashicorp/packer) ☆`15,846`
- Pomerium is an identity and context-aware access proxy. [pomerium/pomerium](https://github.com/pomerium/pomerium) ☆`5,133`
- Parallel S3 and local filesystem execution tool. [peak/s5cmd](https://github.com/peak/s5cmd) ☆`4,251`
- Aptly - Debian repository management tool [aptly-dev/aptly](https://github.com/aptly-dev/aptly) ☆`2,894`
- Declarative platform orchestrator [KusionStack/kusion](https://github.com/KusionStack/kusion) ☆`1,322`
- S3 reverse proxy with auth [oxyno-zeta/s3-proxy](https://github.com/oxyno-zeta/s3-proxy) ☆`499`

<a id="devops--build--kubernetes"></a>
**Kubernetes**

- Production-Grade Container Scheduling and Management [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) ☆`129,011`
- Connect, secure, control, and observe services. [istio/istio](https://github.com/istio/istio) ☆`38,569`
- Kubernetes CLI To Manage Your Clusters In Style! [derailed/k9s](https://github.com/derailed/k9s) ☆`35,252`
- Lightweight Kubernetes [k3s-io/k3s](https://github.com/k3s-io/k3s) ☆`34,728`
- Run Kubernetes locally [kubernetes/minikube](https://github.com/kubernetes/minikube) ☆`32,297`
- The Kubernetes Package Manager [helm/helm](https://github.com/helm/helm) ☆`30,634`
- EBPF-based Networking, Security, and Observability [cilium/cilium](https://github.com/cilium/cilium) ☆`25,968`
- Declarative Continuous Deployment for Kubernetes [argoproj/argo-cd](https://github.com/argoproj/argo-cd) ☆`24,778`
- Installs and upgrades Kubernetes clusters [kubernetes/kops](https://github.com/kubernetes/kops) ☆`16,721`
- Easy and Repeatable Kubernetes Development [GoogleContainerTools/skaffold](https://github.com/GoogleContainerTools/skaffold) ☆`15,926`
- Kubernetes IN Docker - local clusters for testing Kubernetes [kubernetes-sigs/kind](https://github.com/kubernetes-sigs/kind) ☆`15,680`
- Customization of kubernetes YAML configurations [kubernetes-sigs/kustomize](https://github.com/kubernetes-sigs/kustomize) ☆`12,228`
- API traffic analyzer for Kubernetes [kubeshark/kubeshark](https://github.com/kubeshark/kubeshark) ☆`12,164`
- Service mesh for Kubernetes [linkerd/linkerd2](https://github.com/linkerd/linkerd2) ☆`11,564`
- Network fabric for containers [flannel-io/flannel](https://github.com/flannel-io/flannel) ☆`9,577`
- EBPF Kubernetes monitoring tool [getanteon/anteon](https://github.com/getanteon/anteon) ☆`8,510`
- The Modern Application Platform. [kubevela/kubevela](https://github.com/kubevela/kubevela) ☆`7,934`
- Container metrics for Kubernetes autoscaling [kubernetes-sigs/metrics-server](https://github.com/kubernetes-sigs/metrics-server) ☆`6,805`
- Little helper to run CNCF's k3s in Docker [k3d-io/k3d](https://github.com/k3d-io/k3d) ☆`6,637`
- Go microservice template for Kubernetes [stefanprodan/podinfo](https://github.com/stefanprodan/podinfo) ☆`6,056`
- ⎈ Multi pod and container log tailing for Kubernetes [stern/stern](https://github.com/stern/stern) ☆`4,937`
- Kubernetes operator for databases [apecloud/kubeblocks](https://github.com/apecloud/kubeblocks) ☆`3,177`
- Connect to Kubernetes cluster network [kubenetworks/kubevpn](https://github.com/kubenetworks/kubevpn) ☆`1,370`
- Watches Kubernetes and reports what broke, why, and what to do [abahmed/kwatch](https://github.com/abahmed/kwatch) ☆`1,026`

<a id="devops--build--load-testing"></a>
**Load Testing**

- A modern load testing tool, using Go and JavaScript [grafana/k6](https://github.com/grafana/k6) ☆`32,503`
- HTTP load testing tool and library. It's over 9000! [tsenart/vegeta](https://github.com/tsenart/vegeta) ☆`25,263`
- Fast cross-platform HTTP benchmarking tool written in Go [codesenberg/bombardier](https://github.com/codesenberg/bombardier) ☆`6,860`
- Modern cross-platform HTTP load-testing tool written in Go [rogerwelin/cassowary](https://github.com/rogerwelin/cassowary) ☆`811`
## Email

- An email and SMTP testing tool with API for developers [axllent/mailpit](https://github.com/axllent/mailpit) ☆`11,146`
- Composable all-in-one mail server. [foxcpp/maddy](https://github.com/foxcpp/maddy) ☆`6,145`
- Modern secure mail server [mjl-/mox](https://github.com/mjl-/mox) ☆`5,992`
- Clean HTML email generator [matcornic/hermes](https://github.com/matcornic/hermes) ☆`3,049`
- Email verification without sending emails [AfterShip/email-verifier](https://github.com/AfterShip/email-verifier) ☆`1,668`
- Easy to use, yet comprehensive library for sending mails with Go [wneessen/go-mail](https://github.com/wneessen/go-mail) ☆`1,519`
- The Official Twilio SendGrid Golang API Library [sendgrid/sendgrid-go](https://github.com/sendgrid/sendgrid-go) ☆`1,063`
- Go library for the Mailgun API. [mailgun/mailgun-go](https://github.com/mailgun/mailgun-go) ☆`743`
- Simple mail sending with TLS/SSL [xhit/go-simple-mail](https://github.com/xhit/go-simple-mail) ☆`699`
- Internet Message Format library [emersion/go-message](https://github.com/emersion/go-message) ☆`461`
- Inline CSS for HTML mail [vanng822/go-premailer](https://github.com/vanng822/go-premailer) ☆`209`
- DKIM package for golang [toorop/go-dkim](https://github.com/toorop/go-dkim) ☆`99`
- Normalize email addresses [dimuska139/go-email-normalizer](https://github.com/dimuska139/go-email-normalizer) ☆`79`
- A library that makes it easier to send email via SMTP. [valord577/mailx](https://github.com/valord577/mailx) ☆`23`
## Finance & Blockchain


<a id="finance--blockchain--blockchain"></a>
**Blockchain**

- Go implementation of the Ethereum protocol [ethereum/go-ethereum](https://github.com/ethereum/go-ethereum) ☆`51,504`
- Permissioned distributed ledger [hyperledger/fabric](https://github.com/hyperledger/fabric) ☆`16,794`
- IPFS daemon with CLI, HTTP gateway, and RPC [ipfs/kubo](https://github.com/ipfs/kubo) ☆`17,199`
- Lightning Network Daemon [lightningnetwork/lnd](https://github.com/lightningnetwork/lnd) ☆`8,226`
- Framework for customizable interoperable blockchains [cosmos/cosmos-sdk](https://github.com/cosmos/cosmos-sdk) ☆`7,091`
- Go SDK library and RPC client for the Solana Blockchain [solana-foundation/solana-go](https://github.com/solana-foundation/solana-go) ☆`1,586`
- Interpreted Go virtual machine [gnolang/gno](https://github.com/gnolang/gno) ☆`1,096`
- Byzantine fault-tolerant consensus [cometbft/cometbft](https://github.com/cometbft/cometbft) ☆`943`
- Go Implementation of the Polkadot Host [ChainSafe/gossamer](https://github.com/ChainSafe/gossamer) ☆`455`

<a id="finance--blockchain--financial"></a>
**Financial**

- Arbitrary-precision fixed-point decimal numbers in Go [shopspring/decimal](https://github.com/shopspring/decimal) ☆`7,537`
- Terminal stock and crypto tracker [achannarasappa/ticker](https://github.com/achannarasappa/ticker) ☆`6,281`
- Go implementation of Fowler's Money pattern [Rhymond/go-money](https://github.com/Rhymond/go-money) ☆`1,915`
- The modern cryptocurrency trading bot framework written in Go. [c9s/bbgo](https://github.com/c9s/bbgo) ☆`1,682`
- The programmable open source core ledger for fintech [formancehq/ledger](https://github.com/formancehq/ledger) ☆`1,507`
- Currency handling for Go. [bojanz/currency](https://github.com/bojanz/currency) ☆`644`
- ACH file reader, writer, validator [moov-io/ach](https://github.com/moov-io/ach) ☆`575`
- Go Business Language [invopop/gobl](https://github.com/invopop/gobl) ☆`324`
- Correctly rounded decimals for Go [govalues/decimal](https://github.com/govalues/decimal) ☆`251`
- High-precision decimal library [quagmt/udecimal](https://github.com/quagmt/udecimal) ☆`203`
- QR code generator (ASCII & PNG) for SEPA payments [jovandeginste/payme](https://github.com/jovandeginste/payme) ☆`92`
- 128-bit fixed-point decimal with SQL NUMERIC semantics [jokruger/dec128](https://github.com/jokruger/dec128) ☆`55`
- Fixed-Point Decimal Money [nikolaydubina/fpmoney](https://github.com/nikolaydubina/fpmoney) ☆`36`
- Fixed-Point Decimals [nikolaydubina/fpdecimal](https://github.com/nikolaydubina/fpdecimal) ☆`34`
- Correctly rounded monetary amounts and exchange rates for Go [govalues/money](https://github.com/govalues/money) ☆`57`

<a id="finance--blockchain--payment-apis"></a>
**Payment APIs**

- Stripe API library for Go [stripe/stripe-go](https://github.com/stripe/stripe-go) ☆`2,658`
- Golang client for PayPal REST API [plutov/paypal](https://github.com/plutov/paypal) ☆`778`
- Client for YNAB API [brunovenceslau/ynab.go](https://github.com/brunovenceslau/ynab.go) ☆`79`
## GUI & Desktop


<a id="gui--desktop--gui"></a>
**GUI**

- Cross platform GUI toolkit in Go inspired by Material Design [fyne-io/fyne](https://github.com/fyne-io/fyne) ☆`28,902`
- Tiny webview library for Go [webview/webview](https://github.com/webview/webview) ☆`14,360`
- Cross-platform RPA and GUI automation [go-vgo/robotgo](https://github.com/go-vgo/robotgo) ☆`10,917`
- Build progressive web apps with Go and WASM [maxence-charriere/go-app](https://github.com/maxence-charriere/go-app) ☆`8,988`
- Native Mac APIs for Go. Previously known as MacDriver [progrium/darwinkit](https://github.com/progrium/darwinkit) ☆`5,444`
- Powerful GUI framework for Go [cogentcore/core](https://github.com/cogentcore/core) ☆`2,357`
- Go bindings for GTK3 [gotk3/gotk3](https://github.com/gotk3/gotk3) ☆`2,212`
- React-like desktop GUI toolkit for Go [roblillack/spot](https://github.com/roblillack/spot) ☆`1,248`
- Zenity dialogs for Golang, Windows, macOS [ncruces/zenity](https://github.com/ncruces/zenity) ☆`935`
- CEF-based GUI framework [energye/energy](https://github.com/energye/energy) ☆`623`
- Auto generated Go wrapper for Dear ImGui via cimgui [AllenDang/cimgui-go](https://github.com/AllenDang/cimgui-go) ☆`544`
- Unified GUI toolkit for Go [richardwilkes/unison](https://github.com/richardwilkes/unison) ☆`356`

<a id="gui--desktop--windows"></a>
**Windows**

- Direct3D9 wrapper for Go. [gonutz/d3d9](https://github.com/gonutz/d3d9) ☆`165`
## Game Development


<a id="game-development--game-engines"></a>
**Game Engines**

- A dead simple 2D game engine for Go [hajimehoshi/ebiten](https://github.com/hajimehoshi/ebiten) ☆`13,696`
- Game server with clustering support [topfreegames/pitaya](https://github.com/topfreegames/pitaya) ☆`2,860`
- Distributed game server engine [xiaonanln/goworld](https://github.com/xiaonanln/goworld) ☆`2,721`
- Go bindings for raylib [gen2brain/raylib-go](https://github.com/gen2brain/raylib-go) ☆`2,586`
- A pure Go game engine [oakmound/oak](https://github.com/oakmound/oak) ☆`1,669`
- A hand-crafted 2D game library in Go. [gopxl/pixel](https://github.com/gopxl/pixel) ☆`392`
- A performance oriented 2D/3D math package for Go [ungerik/go3d](https://github.com/ungerik/go3d) ☆`345`
- Ark -- Archetype-based Entity Component System (ECS) for Go. [mlange-42/ark](https://github.com/mlange-42/ark) ☆`314`
- 2D grid engine for games [kelindar/tile](https://github.com/kelindar/tile) ☆`227`
- Entity Component System for games [andygeiss/ecs](https://github.com/andygeiss/ecs) ☆`177`
- 2D game prototyping framework [gonutz/prototype](https://github.com/gonutz/prototype) ☆`109`
- RinkWorks fantasy name generator for golang [s0rg/fantasyname](https://github.com/s0rg/fantasyname) ☆`44`
- Generic 2D grid [s0rg/grid](https://github.com/s0rg/grid) ☆`27`

<a id="game-development--opengl"></a>
**OpenGL**

- Go bindings for GLFW 3 [go-gl/glfw](https://github.com/go-gl/glfw) ☆`1,695`
- Go bindings for OpenGL (generated via glow) [go-gl/gl](https://github.com/go-gl/gl) ☆`1,210`
## Geospatial

- Real-time Geospatial and Geofencing [tidwall/tile38](https://github.com/tidwall/tile38) ☆`9,766`
- S2 geometry library in Go [golang/geo](https://github.com/golang/geo) ☆`1,857`
- MBTiles server in Go [consbio/mbtileserver](https://github.com/consbio/mbtileserver) ☆`796`
- OpenStreetMap data library [paulmach/osm](https://github.com/paulmach/osm) ☆`471`
- H3 hexagonal geospatial indexing [uber/h3-go](https://github.com/uber/h3-go) ☆`462`
- GDAL wrapper for Go [airbusgeo/godal](https://github.com/airbusgeo/godal) ☆`184`
- OpenGIS Simple Feature implementation [peterstace/simplefeatures](https://github.com/peterstace/simplefeatures) ☆`177`
## Go Tooling


<a id="go-tooling--compilers"></a>
**Compilers**

- A compiler from Go to JavaScript for running Go code in a browser [gopherjs/gopherjs](https://github.com/gopherjs/gopherjs) ☆`13,208`
- Compile shell scripts to static binaries. [yassinebenaid/bunster](https://github.com/yassinebenaid/bunster) ☆`2,680`
- Import Go libraries in Haxe [go2hx/go2hx](https://github.com/go2hx/go2hx) ☆`156`

<a id="go-tooling--editor-plugins"></a>
**Editor Plugins**

- Go development plugin for Vim [fatih/vim-go](https://github.com/fatih/vim-go) ☆`16,220`
- LiteIDE is a simple, open source, cross-platform Go IDE. [visualfc/liteide](https://github.com/visualfc/liteide) ☆`7,777`
- An autocompletion daemon for the Go programming language [nsf/gocode](https://github.com/nsf/gocode) ☆`4,982`
- Go extension for Visual Studio Code [golang/vscode-go](https://github.com/golang/vscode-go) ☆`4,283`
- Emacs mode for the Go programming language [dominikh/go-mode.el](https://github.com/dominikh/go-mode.el) ☆`1,458`
- Imports sorting and code formatting tool [incu6us/goimports-reviser](https://github.com/incu6us/goimports-reviser) ☆`720`

<a id="go-tooling--generate-tools"></a>
**Generate Tools**

- XSD parser and code generator [xuri/xgen](https://github.com/xuri/xgen) ☆`426`
- Codegen for functional options in go projects [kazhuravlev/options-gen](https://github.com/kazhuravlev/options-gen) ☆`111`
- Go tool to generate documentation for environment variables [g4s8/envdoc](https://github.com/g4s8/envdoc) ☆`101`

<a id="go-tooling--go-tools"></a>
**Go Tools**

- Delve is a debugger for the Go programming language. [go-delve/delve](https://github.com/go-delve/delve) ☆`24,987`
- Swagger 2.0 implementation for go [go-swagger/go-swagger](https://github.com/go-swagger/go-swagger) ☆`10,007`
- Visualize call graph of a Go program using Graphviz [ondrajz/go-callvis](https://github.com/ondrajz/go-callvis) ☆`6,525`
- Analyze compiled Go binary size [Zxilly/go-size-analyzer](https://github.com/Zxilly/go-size-analyzer) ☆`2,198`
- Protect against malicious open source packages [safedep/vet](https://github.com/safedep/vet) ☆`1,126`
- PEG parser generator for Go [pointlander/peg](https://github.com/pointlander/peg) ☆`1,122`
- Go notebook kernel for Jupyter [janpfeifer/gonb](https://github.com/janpfeifer/gonb) ☆`1,055`
- Task runner for local and remote hosts [alajmo/sake](https://github.com/alajmo/sake) ☆`754`
- Parser and scanner generator [goccmack/gocc](https://github.com/goccmack/gocc) ☆`665`
- Performance monitoring library [iyashjayesh/monigo](https://github.com/iyashjayesh/monigo) ☆`413`
- Universal goroutine monitor using pprof and termui [becheran/roumon](https://github.com/becheran/roumon) ☆`237`
- A tool for formatting Go test results as readable documentation [bitfield/gotestdox](https://github.com/bitfield/gotestdox) ☆`205`
- Online Go Debugger & Visualizer [ahmedakef/gotutor](https://github.com/ahmedakef/gotutor) ☆`90`
- A tool that helps you obey semantic versioning rules in your Go module [bobg/modver](https://github.com/bobg/modver) ☆`23`
- Find overspecified function parameters in Go code [bobg/decouple](https://github.com/bobg/decouple) ☆`38`
## Hardware & IoT


<a id="hardware--iot--hardware"></a>
**Hardware**

- Psutil for golang [shirou/gopsutil](https://github.com/shirou/gopsutil) ☆`11,945`
- Arduino command line tool [arduino/arduino-cli](https://github.com/arduino/arduino-cli) ☆`5,112`
- Go HardWare discovery/inspection library [jaypipes/ghw](https://github.com/jaypipes/ghw) ☆`1,878`
- Linux system information library [zcalusic/sysinfo](https://github.com/zcalusic/sysinfo) ☆`582`

<a id="hardware--iot--iot"></a>
**IoT**

- Robotics and IoT framework [hybridgroup/gobot](https://github.com/hybridgroup/gobot) ☆`9,503`
- Lightweight data stream processing engine for IoT edge [lf-edge/ekuiper](https://github.com/lf-edge/ekuiper) ☆`1,757`
- Lightweight rule engine framework [rulego/rulego](https://github.com/rulego/rulego) ☆`1,645`
- Kubernetes-native IoT gateway [Edgenesis/shifu](https://github.com/Edgenesis/shifu) ☆`1,436`
- Software package for automation [e154/smart-home](https://github.com/e154/smart-home) ☆`101`
- Golang client library to Viessmann Vitotrol web service [maxatome/go-vitotrol](https://github.com/maxatome/go-vitotrol) ☆`24`
## Networking


<a id="networking--consensus"></a>
**Consensus**

- Golang implementation of the Raft consensus protocol [hashicorp/raft](https://github.com/hashicorp/raft) ☆`9,187`
- Raft library for maintaining a replicated state machine [etcd-io/raft](https://github.com/etcd-io/raft) ☆`1,166`
- 2PC and 3PC protocols for Go [vadiminshakov/committer](https://github.com/vadiminshakov/committer) ☆`45`

<a id="networking--dns"></a>
**DNS**

- CoreDNS is a DNS server that chains plugins [coredns/coredns](https://github.com/coredns/coredns) ☆`14,492`
- DNS library in Go [miekg/dns](https://github.com/miekg/dns) ☆`8,833`
- DNS ad-blocker for local networks [0xERR0R/blocky](https://github.com/0xERR0R/blocky) ☆`7,304`
- Command-line DNS Client for Humans. Written in Golang [mr-karan/doggo](https://github.com/mr-karan/doggo) ☆`4,577`
- Simple mDNS client/server library in Golang [hashicorp/mdns](https://github.com/hashicorp/mdns) ☆`1,409`
- High-performance recursive DNS [semihalev/sdns](https://github.com/semihalev/sdns) ☆`1,093`
- Passive DNS Capture and Monitoring Toolkit [FenkoHQ/dnsmonster](https://github.com/FenkoHQ/dnsmonster) ☆`365`
- PowerDNS API client for Go (community project) [joeig/go-powerdns](https://github.com/joeig/go-powerdns) ☆`107`

<a id="networking--distributed-utilities"></a>
**Distributed Utilities**

- Ultra-performant API gateway [luraproject/lura](https://github.com/luraproject/lura) ☆`6,810`
- Distributed map/reduce in Go [chrislusf/gleam](https://github.com/chrislusf/gleam) ☆`3,569`
- Simplified distributed locking implementation using Redis [bsm/redislock](https://github.com/bsm/redislock) ☆`1,775`
- A cloud native Kubernetes Global Balancer [k8gb-io/k8gb](https://github.com/k8gb-io/k8gb) ☆`1,361`
- Temporal Go SDK [temporalio/sdk-go](https://github.com/temporalio/sdk-go) ☆`1,009`
- Health checks library for Go [AppsFlyer/go-sundheit](https://github.com/AppsFlyer/go-sundheit) ☆`561`
- Functions as Monolith or Microservices [tarmac-project/tarmac](https://github.com/tarmac-project/tarmac) ☆`345`
- Distributed batch data processing framework [capillariesio/capillaries](https://github.com/capillariesio/capillaries) ☆`74`
- An PDU implementation in Go [pdupub/go-pdu](https://github.com/pdupub/go-pdu) ☆`50`
- Consistent hashing implementation [mbrostami/consistenthash](https://github.com/mbrostami/consistenthash) ☆`35`

<a id="networking--http--proxy"></a>
**HTTP & Proxy**

- Fast HTTP package for Go [valyala/fasthttp](https://github.com/valyala/fasthttp) ☆`23,528`
- An HTTP proxy library for Go [elazarl/goproxy](https://github.com/elazarl/goproxy) ☆`6,784`
- HTTP proxy handler and dialer [wzshiming/httpproxy](https://github.com/wzshiming/httpproxy) ☆`33`

<a id="networking--http-clients"></a>
**HTTP Clients**

- Simple HTTP, REST, and SSE client library for Go [go-resty/resty](https://github.com/go-resty/resty) ☆`11,833`
- Simple Go HTTP client with Black Magic [imroc/req](https://github.com/imroc/req) ☆`4,880`
- An enhanced HTTP client for Go [gojek/heimdall](https://github.com/gojek/heimdall) ☆`2,776`
- Retryable HTTP client in Go [hashicorp/go-retryablehttp](https://github.com/hashicorp/go-retryablehttp) ☆`2,366`
- HTTP client with TLS fingerprint spoofing [bogdanfinn/tls-client](https://github.com/bogdanfinn/tls-client) ☆`1,967`
- A Go HTTP client library for creating and sending API requests [dghubble/sling](https://github.com/dghubble/sling) ☆`1,719`
- HTTP requests for Gophers [gophertools/requests](https://github.com/gophertools/requests) ☆`1,672`
- HTTP client to spoof TLS/JA3 fingerprint [Noooste/azuretls-client](https://github.com/Noooste/azuretls-client) ☆`475`
- Fluent HTTP client for Go [opus-domini/fast-shot](https://github.com/opus-domini/fast-shot) ☆`128`
- OpenTelemetry metrics for HTTP clients [NdoleStudio/go-otelroundtripper](https://github.com/NdoleStudio/go-otelroundtripper) ☆`88`
- Powerful HTTP client for Go [go-zoox/fetch](https://github.com/go-zoox/fetch) ☆`92`
- Axios-inspired HTTP client [rezmoss/axios4go](https://github.com/rezmoss/axios4go) ☆`39`
- Current real-world user-agent faker for HTTP clients [lib4u/fake-useragent](https://github.com/lib4u/fake-useragent) ☆`19`

<a id="networking--servers"></a>
**Servers**

- Multi-platform web server with HTTPS [caddyserver/caddy](https://github.com/caddyserver/caddy) ☆`80,135`
- Distributed key-value store [etcd-io/etcd](https://github.com/etcd-io/etcd) ☆`52,714`
- Full-featured SFTP/FTP/HTTP server [drakkan/sftpgo](https://github.com/drakkan/sftpgo) ☆`12,910`
- Lightweight webhook server [adnanh/webhook](https://github.com/adnanh/webhook) ☆`12,256`
- High-performance PHP application server [roadrunner-server/roadrunner](https://github.com/roadrunner-server/roadrunner) ☆`8,526`
- A Cloud Native traffic orchestration system. (CNCF Project) [easegress-io/easegress](https://github.com/easegress-io/easegress) ☆`5,867`
- Make SSH apps, just like that! [charmbracelet/wish](https://github.com/charmbracelet/wish) ☆`5,626`
- Enterprise-ready, Git native feature management solution [flipt-io/flipt](https://github.com/flipt-io/flipt) ☆`4,961`
- Open platform to collect and prioritize feedback [getfider/fider](https://github.com/getfider/fider) ☆`4,675`
- Web server with Lua and Markdown [xyproto/algernon](https://github.com/xyproto/algernon) ☆`3,030`
- Feature flagging and A/B testing [openflagr/flagr](https://github.com/openflagr/flagr) ☆`2,618`
- Open source feature flag solution [thomaspoignant/go-feature-flag](https://github.com/thomaspoignant/go-feature-flag) ☆`2,160`
- Executing shell commands via HTTP server [msoap/shell2http](https://github.com/msoap/shell2http) ☆`1,519`
- Open source Cloud Run alternative [openrundev/openrun](https://github.com/openrundev/openrun) ☆`1,012`
- The Next-Generation Webhooks Gateway. [webhookx-io/webhookx](https://github.com/webhookx-io/webhookx) ☆`301`
- Prometheus proxy with tenant ID injection [blind-oracle/cortex-tenant](https://github.com/blind-oracle/cortex-tenant) ☆`143`
- Web-Development 41, a static web server with live-reload [baalimago/wd-41](https://github.com/baalimago/wd-41) ☆`153`
- A webhook receiver on steroids. [42atomys/webhooked](https://github.com/42atomys/webhooked) ☆`43`

<a id="networking--network-utilities"></a>
**Network Utilities**

- Load testing and echo server [fortio/fortio](https://github.com/fortio/fortio) ☆`3,743`
- Download files from URLs [hashicorp/go-getter](https://github.com/hashicorp/go-getter) ☆`1,829`
- Dynamic DNS client for multiple providers [TimothyYe/godns](https://github.com/TimothyYe/godns) ☆`1,788`
- Download manager package [cavaliergopher/grab](https://github.com/cavaliergopher/grab) ☆`1,486`
- Cross-platform local peer discovery [schollz/peerdiscovery](https://github.com/schollz/peerdiscovery) ☆`678`
- FTP server library for Go [fclairamb/ftpserverlib](https://github.com/fclairamb/ftpserverlib) ☆`480`
- Personal DDNS client with Digital Ocean Networking DNS as backend. [skibish/ddns](https://github.com/skibish/ddns) ☆`268`
- Merge pcap files [assafmo/joincap](https://github.com/assafmo/joincap) ☆`218`
- Balanced routing table [gaissmai/bart](https://github.com/gaissmai/bart) ☆`179`
- A library for working with IP addresses and networks in Go [c-robinson/iplib](https://github.com/c-robinson/iplib) ☆`153`
- Manage IPTables forwards via CLI [alegrey91/fwdctl](https://github.com/alegrey91/fwdctl) ☆`72`

<a id="networking--p2p--torrent"></a>
**P2P & Torrent**

- Full-featured BitTorrent client package and utilities [anacrolix/torrent](https://github.com/anacrolix/torrent) ☆`6,145`
- P2P-based container image distribution [dragonflyoss/dragonfly](https://github.com/dragonflyoss/dragonfly) ☆`3,377`
- BitTorrent client and library in Go [cenkalti/rain](https://github.com/cenkalti/rain) ☆`1,151`
- DHT for BitTorrent [anacrolix/dht](https://github.com/anacrolix/dht) ☆`363`

<a id="networking--protocols"></a>
**Protocols**

- Pure Go implementation of the WebRTC API [pion/webrtc](https://github.com/pion/webrtc) ☆`16,952`
- A production-ready QUIC implementation in pure Go [quic-go/quic-go](https://github.com/quic-go/quic-go) ☆`11,875`
- Provides packet processing capabilities for Go [google/gopacket](https://github.com/google/gopacket) ☆`6,798`
- BGP implemented in the Go Programming Language [osrg/gobgp](https://github.com/osrg/gobgp) ☆`4,127`
- Fast websocket server and client [lxzan/gws](https://github.com/lxzan/gws) ☆`1,811`
- An SNMP library written in Go [gosnmp/gosnmp](https://github.com/gosnmp/gosnmp) ☆`1,262`
- RTSP client and server library for the Go programming language [bluenviron/gortsplib](https://github.com/bluenviron/gortsplib) ☆`952`
- A go implementation of the STUN client (RFC 3489 and RFC 5389) [ccding/go-stun](https://github.com/ccding/go-stun) ☆`721`
- GNXI Tools - gRPC Network Management/Operations Interface Tools [google/gnxi](https://github.com/google/gnxi) ☆`288`
- PostgreSQL wire protocol for Go [jeroenrinzema/psql-wire](https://github.com/jeroenrinzema/psql-wire) ☆`242`
- Build LDAP services w/ Go [jimlambrt/gldap](https://github.com/jimlambrt/gldap) ☆`122`
- Extensible MQTT for embedded systems [soypat/natiu-mqtt](https://github.com/soypat/natiu-mqtt) ☆`106`

<a id="networking--rpc"></a>
**RPC**

- The Go language implementation of gRPC. HTTP/2 based RPC [grpc/grpc-go](https://github.com/grpc/grpc-go) ☆`23,139`
- Two-way RPC with broadcast support [lesismal/arpc](https://github.com/lesismal/arpc) ☆`1,090`
- A simple go implementation of json rpc 2.0 client over http [ybbus/jsonrpc](https://github.com/ybbus/jsonrpc) ☆`372`
- The jsonrpc package helps implement of JSON-RPC 2.0 [osamingo/jsonrpc](https://github.com/osamingo/jsonrpc) ☆`193`

<a id="networking--ssh--sftp"></a>
**SSH & SFTP**

- Easy SSH servers in Golang [gliderlabs/ssh](https://github.com/gliderlabs/ssh) ☆`4,201`
- SFTP support for the go.crypto/ssh package [pkg/sftp](https://github.com/pkg/sftp) ☆`1,672`
- Windows remote command library [masterzen/winrm](https://github.com/masterzen/winrm) ☆`483`

<a id="networking--tcpudp-frameworks"></a>
**TCP/UDP Frameworks**

- High-performance event-loop network [panjf2000/gnet](https://github.com/panjf2000/gnet) ☆`11,281`
- Reliable UDP library for Go, with error correction [xtaci/kcp-go](https://github.com/xtaci/kcp-go) ☆`4,557`
- High-performance I/O framework [cloudwego/netpoll](https://github.com/cloudwego/netpoll) ☆`4,619`
- High-performance network library [lesismal/nbio](https://github.com/lesismal/nbio) ☆`2,756`
- High-performance, minimalist async-io (proactor) networking for Golang. [xtaci/gaio](https://github.com/xtaci/gaio) ☆`916`
- Simple I/O event notification library wirtten in Golang [cheng-zhongliang/event](https://github.com/cheng-zhongliang/event) ☆`119`
- High performance net library for game server [fish-tennis/gnet](https://github.com/fish-tennis/gnet) ☆`27`

<a id="networking--vpn--tunneling"></a>
**VPN & Tunneling**

- Reverse proxy for a server behind NAT [fatedier/frp](https://github.com/fatedier/frp) ☆`111,129`
- Self-hosted control server for Tailscale [juanfont/headscale](https://github.com/juanfont/headscale) ☆`46,676`
- The easiest, most secure way to use WireGuard and 2FA. [tailscale/tailscale](https://github.com/tailscale/tailscale) ☆`40,510`
- Mesh network across machines you control [netbirdio/netbird](https://github.com/netbirdio/netbird) ☆`31,639`
- Overlay network for hosts you control [slackhq/nebula](https://github.com/slackhq/nebula) ☆`18,607`
- Cloudflare Tunnel client [cloudflare/cloudflared](https://github.com/cloudflare/cloudflared) ☆`17,006`
- TUN to SOCKS proxy [xjasonlyu/tun2socks](https://github.com/xjasonlyu/tun2socks) ☆`5,611`
- Secure TCP/UDP tunneling with TLS [NodePassProject/nodepass](https://github.com/NodePassProject/nodepass) ☆`300`
## Queues & Pub/Sub


<a id="queues--pubsub--brokers"></a>
**Brokers**

- High-performance NATS message server [nats-io/nats-server](https://github.com/nats-io/nats-server) ☆`21,399`
- High-performance pub/sub broker [emitter-io/emitter](https://github.com/emitter-io/emitter) ☆`4,010`
- Embeddable MQTT v5 broker [mochi-mqtt/server](https://github.com/mochi-mqtt/server) ☆`1,973`

<a id="queues--pubsub--clients--libraries"></a>
**Clients & Libraries**

- Simple, reliable, and efficient distributed task queue in Go [hibiken/asynq](https://github.com/hibiken/asynq) ☆`13,866`
- Sarama is a Go library for Apache Kafka. [IBM/sarama](https://github.com/IBM/sarama) ☆`12,525`
- Scalable real-time messaging server [centrifugal/centrifugo](https://github.com/centrifugal/centrifugo) ☆`11,083`
- Building event-driven applications the easy way in Go. [ThreeDotsLabs/watermill](https://github.com/ThreeDotsLabs/watermill) ☆`9,985`
- A push notification server written in Go (Golang). [appleboy/gorush](https://github.com/appleboy/gorush) ☆`8,806`
- Async task queue with message passing [RichardKnop/machinery](https://github.com/RichardKnop/machinery) ☆`7,980`
- Golang client for NATS, the cloud native messaging system. [nats-io/nats.go](https://github.com/nats-io/nats.go) ☆`6,830`
- Server-Sent Events hub [dunglas/mercure](https://github.com/dunglas/mercure) ☆`5,373`
- Confluent's Apache Kafka Golang client [confluentinc/confluent-kafka-go](https://github.com/confluentinc/confluent-kafka-go) ☆`5,177`
- Minimalist websocket framework for Go [olahol/melody](https://github.com/olahol/melody) ☆`4,077`
- Apple Push Notification Service [sideshow/apns2](https://github.com/sideshow/apns2) ☆`3,189`
- Kafka stream processing library [lovoo/goka](https://github.com/lovoo/goka) ☆`2,552`
- An AMQP 0-9-1 Go client maintained by the RabbitMQ team [rabbitmq/amqp091-go](https://github.com/rabbitmq/amqp091-go) ☆`2,046`
- Fast pattern-matching library [timbray/quamina](https://github.com/timbray/quamina) ☆`511`
- A simple pubsub package for go. [cskr/pubsub](https://github.com/cskr/pubsub) ☆`453`
- RabbitMQ wire tap and swiss army knife [jandelgado/rabtap](https://github.com/jandelgado/rabtap) ☆`289`
- Mediator pattern for CQRS [mehdihadeli/Go-MediatR](https://github.com/mehdihadeli/Go-MediatR) ☆`283`
- Zero-dep message queue library [goptics/varmq](https://github.com/goptics/varmq) ☆`210`
- Transactional outbox pattern [oagudo/outbox](https://github.com/oagudo/outbox) ☆`140`
- RESTful async task queue server [hyperonym/ratus](https://github.com/hyperonym/ratus) ☆`127`
- High-performance Go event bus with a decision layer [Protocol-Lattice/GoEventBus](https://github.com/Protocol-Lattice/GoEventBus) ☆`75`
- RES Service protocol library for Go [jirenius/go-res](https://github.com/jirenius/go-res) ☆`70`
- High-performance rule matching [SchwarzDigits/hypermatch](https://github.com/SchwarzDigits/hypermatch) ☆`41`
## Science

- Numeric libraries for Go [gonum/gonum](https://github.com/gonum/gonum) ☆`8,470`
- Plotting and visualization [gonum/plot](https://github.com/gonum/plot) ☆`2,972`
- 2D geometry types and utilities [paulmach/orb](https://github.com/paulmach/orb) ☆`1,145`
- Digital Signal Processing for Go [madelynnblue/go-dsp](https://github.com/madelynnblue/go-dsp) ☆`912`
- Synthetic biology library for Go [bebop/poly](https://github.com/bebop/poly) ☆`740`
- TextRank summarization and keyphrase extraction [DavidBelicza/TextRank](https://github.com/DavidBelicza/TextRank) ☆`225`
- Generic graph algorithms library [hmdsefi/gograph](https://github.com/hmdsefi/gograph) ☆`151`
- Generate hexadecimal Pi digits [claygod/PiHex](https://github.com/claygod/PiHex) ☆`20`
## Scripting


<a id="scripting--embeddable-languages"></a>
**Embeddable Languages**

- The modern PHP app server [php/frankenphp](https://github.com/php/frankenphp) ☆`11,579`
- Expression evaluation for Go [expr-lang/expr](https://github.com/expr-lang/expr) ☆`8,099`
- ECMAScript engine in pure Go [dop251/goja](https://github.com/dop251/goja) ☆`7,221`
- Lua VM and compiler in Go [yuin/gopher-lua](https://github.com/yuin/gopher-lua) ☆`7,015`
- Fast script language for Go [d5/tengo](https://github.com/d5/tengo) ☆`3,849`
- Lua VM in Go [Shopify/go-lua](https://github.com/Shopify/go-lua) ☆`3,469`
- Common Expression Language for Go [cel-expr/cel-go](https://github.com/cel-expr/cel-go) ☆`3,173`
- Starlark config language in Go [google/starlark-go](https://github.com/google/starlark-go) ☆`2,807`
- Polyglot programming runtime [metacall/core](https://github.com/metacall/core) ☆`1,837`
- The Wa Programming Language [wa-lang/wa](https://github.com/wa-lang/wa) ☆`1,772`
- Scriptable interpreter in Go [mattn/anko](https://github.com/mattn/anko) ☆`1,588`
- Expression evaluation in Go [PaesslerAG/gval](https://github.com/PaesslerAG/gval) ☆`820`
- Prolog scripting engine for Go [ichiban/prolog](https://github.com/ichiban/prolog) ☆`742`
- Lua C API bindings for Go [aarzilli/golua](https://github.com/aarzilli/golua) ☆`701`
- Starlark wrapper with batteries [1set/starlet](https://github.com/1set/starlet) ☆`51`

<a id="scripting--code-generators"></a>
**Code Generators**

- Generate Go code from OpenAPI 3 specs [oapi-codegen/oapi-codegen](https://github.com/oapi-codegen/oapi-codegen) ☆`8,694`
- Code generator for Go [dave/jennifer](https://github.com/dave/jennifer) ☆`3,642`
- Generate interface decorators [hexdigest/gowrap](https://github.com/hexdigest/gowrap) ☆`1,343`
- Enum generator for Go [abice/go-enum](https://github.com/abice/go-enum) ☆`963`
- Generate type-safe converters [jmattheis/goverter](https://github.com/jmattheis/goverter) ☆`891`
- Code generation tools for Go [rjeczalik/interfaces](https://github.com/rjeczalik/interfaces) ☆`431`
- Copy values between types [switchupcb/copygen](https://github.com/switchupcb/copygen) ☆`406`
- Type-to-type copy code generator [reedom/convergen](https://github.com/reedom/convergen) ☆`51`
## Security


<a id="security--certificates"></a>
**Certificates**

- Let's Encrypt/ACME client and library written in Go [go-acme/lego](https://github.com/go-acme/lego) ☆`10,081`
- Private certificate authority and ACME server [smallstep/certificates](https://github.com/smallstep/certificates) ☆`9,143`
- Automatic HTTPS certificate management [caddyserver/certmagic](https://github.com/caddyserver/certmagic) ☆`5,627`
- Apache htpasswd Parser for Go. [tg123/go-htpasswd](https://github.com/tg123/go-htpasswd) ☆`50`
- SSL certificate abstraction [adrianosela/sslmgr](https://github.com/adrianosela/sslmgr) ☆`33`

<a id="security--cryptography"></a>
**Cryptography**

- Simple encryption tool [FiloSottile/age](https://github.com/FiloSottile/age) ☆`24,843`
- Zanzibar-inspired permissions DB [authzed/spicedb](https://github.com/authzed/spicedb) ☆`7,268`
- Encrypted overlay filesystem written in Go [rfjakob/gocryptfs](https://github.com/rfjakob/gocryptfs) ☆`4,827`
- Software sandbox for storage of sensitive information in memory. [awnumar/memguard](https://github.com/awnumar/memguard) ☆`2,773`
- Cryptographic framework for data protection [cossacklabs/themis](https://github.com/cossacklabs/themis) ☆`1,985`
- A simple, semantic and developer-friendly crypto package for golang [dromara/dongle](https://github.com/dromara/dongle) ☆`1,104`
- Fast and secure initramfs generator [anatol/booster](https://github.com/anatol/booster) ☆`695`
- Pure Go implementation of the NaCL set of API's [kevinburke/nacl](https://github.com/kevinburke/nacl) ☆`552`
- Encrypt/decrypt using ssh keys [ssh-vault/ssh-vault](https://github.com/ssh-vault/ssh-vault) ☆`512`
- Secure decentralized networking [number571/go-peer](https://github.com/number571/go-peer) ☆`326`
- Extended Vault API and CLI [lingrino/vaku](https://github.com/lingrino/vaku) ☆`161`
- Pure Golang library to manage LUKS partitions [anatol/luks.go](https://github.com/anatol/luks.go) ☆`100`
- Unified password hashing [zitadel/passwap](https://github.com/zitadel/passwap) ☆`79`
- Argon2 password hashing [andskur/argon2-hashing](https://github.com/andskur/argon2-hashing) ☆`25`

<a id="security--waf--protection"></a>
**WAF & Protection**

- Cameradar hacks its way into RTSP videosurveillance cameras [Ullaakut/cameradar](https://github.com/Ullaakut/cameradar) ☆`5,421`
- ModSecurity-compatible WAF in Go [corazawaf/coraza](https://github.com/corazawaf/coraza) ☆`4,094`
- Captcha of base64 image string [mojocn/base64Captcha](https://github.com/mojocn/base64Captcha) ☆`2,363`
- HTTP middleware for Go that facilitates some quick security wins. [unrolled/secure](https://github.com/unrolled/secure) ☆`2,361`
- AI-powered honeypot framework [beelzebub-labs/beelzebub](https://github.com/beelzebub-labs/beelzebub) ☆`2,287`
- Secure vault for PII/PHI/KYC records [securitybunker/databunker](https://github.com/securitybunker/databunker) ☆`1,502`
- Database security proxy [cossacklabs/acra](https://github.com/cossacklabs/acra) ☆`1,504`
- Go bindings for YARA [hillu/go-yara](https://github.com/hillu/go-yara) ☆`390`
- Easy captcha library [steambap/captcha](https://github.com/steambap/captcha) ☆`163`

<a id="security--zero-trust"></a>
**Zero Trust**

- Code signing and transparency for containers and binaries [sigstore/cosign](https://github.com/sigstore/cosign) ☆`6,511`
- Zero trust networking platform [openziti/ziti](https://github.com/openziti/ziti) ☆`4,531`
- The SPIFFE Runtime Environment [spiffe/spire](https://github.com/spiffe/spire) ☆`2,656`
- SPIFFE plus Vault for secretless authentication [philips-labs/spiffe-vault](https://github.com/philips-labs/spiffe-vault) ☆`101`
## Testing & Quality


<a id="testing--quality--benchmarks"></a>
**Benchmarks**

- Web framework benchmarks [smallnest/go-web-framework-benchmark](https://github.com/smallnest/go-web-framework-benchmark) ☆`2,129`
- Serialization benchmarks for Go [alecthomas/go_serialization_benchmarks](https://github.com/alecthomas/go_serialization_benchmarks) ☆`1,624`
- Go(lang) benchmarks - (measure the speed of golang) [SimonWaldherr/golang-benchmarks](https://github.com/SimonWaldherr/golang-benchmarks) ☆`144`

<a id="testing--quality--code-analysis"></a>
**Code Analysis**

- Fast linters runner for Go [golangci/golangci-lint](https://github.com/golangci/golangci-lint) ☆`19,577`
- Fast code counter and stats [boyter/scc](https://github.com/boyter/scc) ☆`8,929`
- Fast, extensible Go linter [revive-lint/revive](https://github.com/revive-lint/revive) ☆`5,576`
- Errcheck checks that you checked errors. [kisielk/errcheck](https://github.com/kisielk/errcheck) ☆`2,536`
- The most opinionated Go source code linter for code audit. [go-critic/go-critic](https://github.com/go-critic/go-critic) ☆`2,084`
- Fast OpenAPI linter [daveshanley/vacuum](https://github.com/daveshanley/vacuum) ☆`1,163`
- Remove unnecessary type conversions [mdempsky/unconvert](https://github.com/mdempsky/unconvert) ☆`391`
- Check errors are wrapped [tomarrell/wrapcheck](https://github.com/tomarrell/wrapcheck) ☆`375`
- Code clone detection tool [mibk/dupl](https://github.com/mibk/dupl) ☆`373`
- Show status of Go repositories [shurcooL/gostatus](https://github.com/shurcooL/gostatus) ☆`246`
- Linter for testify usage [Antonboom/testifylint](https://github.com/Antonboom/testifylint) ☆`174`
- Detect nested contexts in loops [Crocmagnon/fatcontext](https://github.com/Crocmagnon/fatcontext) ☆`83`
- Parallelized Gherkin formatter [antham/ghokin](https://github.com/antham/ghokin) ☆`59`
- Go msort - linter that sorts methods [borovikovd/gomsort](https://github.com/borovikovd/gomsort) ☆`26`
- Linter for stdlib variables usage [sashamelentyev/usestdlibvars](https://github.com/sashamelentyev/usestdlibvars) ☆`48`

<a id="testing--quality--mock"></a>
**Mock**

- Mock code autogenerator for Go [vektra/mockery](https://github.com/vektra/mockery) ☆`7,187`
- SQL mock driver for testing [DATA-DOG/go-sqlmock](https://github.com/DATA-DOG/go-sqlmock) ☆`6,574`
- Random fake data generator written in go [brianvoe/gofakeit](https://github.com/brianvoe/gofakeit) ☆`5,411`
- GoMock is a mocking framework for the Go programming language. [uber-go/mock](https://github.com/uber-go/mock) ☆`3,435`
- API simulation and virtualization [SpectoLabs/hoverfly](https://github.com/SpectoLabs/hoverfly) ☆`2,533`
- Interface mocking via go generate [matryer/moq](https://github.com/matryer/moq) ☆`2,208`
- HTTP mocking for Go [jarcoal/httpmock](https://github.com/jarcoal/httpmock) ☆`2,078`
- Generate type-safe test doubles [maxbrunsfeld/counterfeiter](https://github.com/maxbrunsfeld/counterfeiter) ☆`1,148`
- Powerful mock generator [gojuno/minimock](https://github.com/gojuno/minimock) ☆`753`
- Transaction-isolated SQL driver [DATA-DOG/go-txdb](https://github.com/DATA-DOG/go-txdb) ☆`749`
- Pgx mock driver for testing [pashagolub/pgxmock](https://github.com/pashagolub/pgxmock) ☆`600`
- All-in-one Go testing library [xhd2015/xgo](https://github.com/xhd2015/xgo) ☆`431`
- Record and replay HTTP interactions [seborama/govcr](https://github.com/seborama/govcr) ☆`200`
- SMTP mock server for testing [mocktools/go-smtp-mock](https://github.com/mocktools/go-smtp-mock) ☆`170`
- Go wrapper for LocalStack [elgohr/go-localstack](https://github.com/elgohr/go-localstack) ☆`89`

<a id="testing--quality--performance"></a>
**Performance**

- Distributed tracing platform [jaegertracing/jaeger](https://github.com/jaegertracing/jaeger) ☆`23,498`
- Kubernetes-native observability [pixie-io/pixie](https://github.com/pixie-io/pixie) ☆`6,566`
- Visualize Go runtime metrics [arl/statsviz](https://github.com/arl/statsviz) ☆`3,649`
- Add trace spans to Go functions [nikolaydubina/go-instrument](https://github.com/nikolaydubina/go-instrument) ☆`303`
- Manual memory management for Go [joetifa2003/mm-go](https://github.com/joetifa2003/mm-go) ☆`196`

<a id="testing--quality--browser-automation"></a>
**Browser Automation**

- Chrome DevTools Protocol driver [chromedp/chromedp](https://github.com/chromedp/chromedp) ☆`13,402`
- Chrome DevTools driver for scraping [go-rod/rod](https://github.com/go-rod/rod) ☆`7,164`
- Web screenshot utility with Chrome [sensepost/gowitness](https://github.com/sensepost/gowitness) ☆`4,582`
- Browser automation for Chromium, Firefox, WebKit [mxschmitt/playwright-go](https://github.com/mxschmitt/playwright-go) ☆`3,555`
- Chrome DevTools Protocol bindings [mafredri/cdp](https://github.com/mafredri/cdp) ☆`794`

<a id="testing--quality--testing-frameworks"></a>
**Testing Frameworks**

- Assertions and mocks for testing [stretchr/testify](https://github.com/stretchr/testify) ☆`26,264`
- API testing with auto mocks [keploy/keploy](https://github.com/keploy/keploy) ☆`20,172`
- TCP proxy for chaos testing [Shopify/toxiproxy](https://github.com/Shopify/toxiproxy) ☆`12,581`
- Docker containers for integration tests [testcontainers/testcontainers-go](https://github.com/testcontainers/testcontainers-go) ☆`5,061`
- Package for comparing Go values in tests [google/go-cmp](https://github.com/google/go-cmp) ☆`4,686`
- Cucumber for golang [cucumber/godog](https://github.com/cucumber/godog) ☆`2,694`
- End-to-end HTTP and REST API testing for Go. [gavv/httpexpect](https://github.com/gavv/httpexpect) ☆`2,724`
- Test with ephemeral Docker containers [orlangure/gnomock](https://github.com/orlangure/gnomock) ☆`1,486`
- Record and replay HTTP for tests [dnaeon/go-vcr](https://github.com/dnaeon/go-vcr) ☆`1,401`
- Embedded PostgreSQL for testing [fergusstrange/embedded-postgres](https://github.com/fergusstrange/embedded-postgres) ☆`1,265`
- Rails-like test fixtures for Go [go-testfixtures/testfixtures](https://github.com/go-testfixtures/testfixtures) ☆`1,240`
- API testing for HTTP and gRPC [chapar-rest/chapar](https://github.com/chapar-rest/chapar) ☆`764`
- Testing utilities for Go [gotestyourself/gotest.tools](https://github.com/gotestyourself/gotest.tools) ☆`577`
- Flexible deep comparison in tests [maxatome/go-testdeep](https://github.com/maxatome/go-testdeep) ☆`465`
- Testing API Handler written in Golang. [appleboy/gofight](https://github.com/appleboy/gofight) ☆`445`
- End to end functional test and automation framework [viant/endly](https://github.com/viant/endly) ☆`268`
- An enjoyable golang test framework. [ysmood/got](https://github.com/ysmood/got) ☆`265`
- JSON assertion library for tests [kinbiko/jsonassert](https://github.com/kinbiko/jsonassert) ☆`145`
- The Go test helper for minimalists [earthboundkid/be](https://github.com/earthboundkid/be) ☆`134`
- GoCrest - Hamcrest-like matchers for Go [corbym/gocrest](https://github.com/corbym/gocrest) ☆`107`
- Behaviour Driven Development tests generator for Golang [hedhyw/gherkingen](https://github.com/hedhyw/gherkingen) ☆`99`
- Generate test certificates on the fly [madflojo/testcerts](https://github.com/madflojo/testcerts) ☆`84`
- Datastore Testibility [viant/dsunit](https://github.com/viant/dsunit) ☆`47`
- A Go library help testing your RESTful API application [go-restit/restit](https://github.com/go-restit/restit) ☆`54`
- Pytest-inspired fixture caching for Go tests [rekby/fixenv](https://github.com/rekby/fixenv) ☆`35`
- Docker wrapper for testing [abecodes/dft](https://github.com/abecodes/dft) ☆`19`

<a id="testing--quality--testing-utilities"></a>
**Testing Utilities**

- Failpoint implementation for Go [pingcap/failpoint](https://github.com/pingcap/failpoint) ☆`899`

<a id="testing--quality--validation"></a>
**Validation**

- Struct and field validation for Go [go-playground/validator](https://github.com/go-playground/validator) ☆`20,248`
- Zod-inspired schema validation [Oudwins/zog](https://github.com/Oudwins/zog) ☆`1,224`
- Struct and data validation [gookit/validate](https://github.com/gookit/validate) ☆`1,167`
- Struct validation using tags [twharmon/govalid](https://github.com/twharmon/govalid) ☆`121`
- Check digit algorithms [osamingo/checkdigit](https://github.com/osamingo/checkdigit) ☆`114`
- Request validation package [marrow16/valix](https://github.com/marrow16/valix) ☆`32`
## Text & NLP


<a id="text--nlp--formatters"></a>
**Formatters**

- Human-friendly unit formatting [dustin/go-humanize](https://github.com/dustin/go-humanize) ☆`4,861`
- SQL data wrangler [neilotoole/sq](https://github.com/neilotoole/sq) ☆`2,581`
- Address handling for Go [bojanz/address](https://github.com/bojanz/address) ☆`86`

<a id="text--nlp--markup-languages"></a>
**Markup Languages**

- Markdown parser for Go [yuin/goldmark](https://github.com/yuin/goldmark) ☆`5,127`
- TOML parser with reflection [BurntSushi/toml](https://github.com/BurntSushi/toml) ☆`5,039`
- Convert HTML to Markdown [JohannesKaufmann/html-to-markdown](https://github.com/JohannesKaufmann/html-to-markdown) ☆`3,854`
- TOML library for Go [pelletier/go-toml](https://github.com/pelletier/go-toml) ☆`2,010`
- XPath for HTML queries [antchfx/htmlquery](https://github.com/antchfx/htmlquery) ☆`784`
- Universal format converter [mmalcek/bafi](https://github.com/mmalcek/bafi) ☆`118`

<a id="text--nlp--miscellaneous"></a>
**Miscellaneous**

- URL-friendly slugify [gosimple/slug](https://github.com/gosimple/slug) ☆`1,338`
- Rune width for terminals [mattn/go-runewidth](https://github.com/mattn/go-runewidth) ☆`731`
- Flexible regex constructor [hedhyw/rex](https://github.com/hedhyw/rex) ☆`213`
- Swear filter for Go [JoshuaDoes/gofuckyourself](https://github.com/JoshuaDoes/gofuckyourself) ☆`72`

<a id="text--nlp--morphological-analyzers"></a>
**Morphological Analyzers**

- Japanese morphological analyzer [ikawaha/kagome](https://github.com/ikawaha/kagome) ☆`990`
- Rapid Keyword Extraction in Go [afjoseph/RAKE.Go](https://github.com/afjoseph/RAKE.Go) ☆`124`
- VADER sentiment analysis [jonreiter/govader](https://github.com/jonreiter/govader) ☆`55`

<a id="text--nlp--parsersencodersdecoders"></a>
**Parsers/Encoders/Decoders**

- Shell parser and formatter [mvdan/sh](https://github.com/mvdan/sh) ☆`9,258`
- Parse RSS, Atom, JSON feeds [mmcdole/gofeed](https://github.com/mmcdole/gofeed) ☆`2,891`
- Encode structs to URL query strings [google/go-querystring](https://github.com/google/go-querystring) ☆`2,146`
- Natural language date parser [olebedev/when](https://github.com/olebedev/when) ☆`1,468`
- NMEA sentence parser [adrianmo/go-nmea](https://github.com/adrianmo/go-nmea) ☆`268`
- Dump any Go variable [yassinebenaid/godump](https://github.com/yassinebenaid/godump) ☆`224`
- EditorConfig core in Go [editorconfig/editorconfig-core-go](https://github.com/editorconfig/editorconfig-core-go) ☆`160`
- Tokenizer/lexer for Go [bzick/tokenizer](https://github.com/bzick/tokenizer) ☆`143`
- VCard parser and formatter [emersion/go-vcard](https://github.com/emersion/go-vcard) ☆`129`

<a id="text--nlp--scrapers"></a>
**Scrapers**

- Web scraping framework for Go [gocolly/colly](https://github.com/gocolly/colly) ☆`25,611`
- JQuery-like HTML manipulation [PuerkitoBio/goquery](https://github.com/PuerkitoBio/goquery) ☆`15,000`
- Extract URLs from text [mvdan/xurls](https://github.com/mvdan/xurls) ☆`1,264`
- The unix-way web crawler [s0rg/crawley](https://github.com/s0rg/crawley) ☆`341`

<a id="text--nlp--text-analysis"></a>
**Text Analysis**

- Text/numeric/geo/vector indexing library [blevesearch/bleve](https://github.com/blevesearch/bleve) ☆`11,264`
- Trie for extremely fast prefix search [derekparker/trie](https://github.com/derekparker/trie) ☆`797`
- Go implementation to calculate Levenshtein Distance. [agnivade/levenshtein](https://github.com/agnivade/levenshtein) ☆`483`
- Adaptive Radix Trees implemented in Go [plar/go-adaptive-radix-tree](https://github.com/plar/go-adaptive-radix-tree) ☆`413`
- Multi-String Pattern Matching Algorithm Using TrieNode [BlackRabbitt/mspm](https://github.com/BlackRabbitt/mspm) ☆`31`

<a id="text--nlp--tokenizers"></a>
**Tokenizers**

- Multilingual text segmentation [go-ego/gse](https://github.com/go-ego/gse) ☆`2,852`

<a id="text--nlp--translation"></a>
**Translation**

- Translate Go programs [nicksnyder/go-i18n](https://github.com/nicksnyder/go-i18n) ☆`3,556`
- GNU gettext for Go [leonelquinteros/gotext](https://github.com/leonelquinteros/gotext) ☆`515`
- Gettext-based translation library [vorlif/spreak](https://github.com/vorlif/spreak) ☆`95`
- Cyrillic to Latin transliteration [mehanizm/iuliia-go](https://github.com/mehanizm/iuliia-go) ☆`56`
## Third-party APIs


<a id="third-party-apis--cloud-provider-apis"></a>
**Cloud Provider APIs**

- Google Cloud Client Libraries for Go. [googleapis/google-cloud-go](https://github.com/googleapis/google-cloud-go) ☆`4,559`
- Auto-generated Google APIs for Go. [googleapis/google-api-go-client](https://github.com/googleapis/google-api-go-client) ☆`4,499`
- AWS SDK for the Go programming language. [aws/aws-sdk-go-v2](https://github.com/aws/aws-sdk-go-v2) ☆`3,696`
- High-performance object storage [minio/minio-go](https://github.com/minio/minio-go) ☆`3,024`
- Simple AWS S3 library using REST [rhnvrm/simples3](https://github.com/rhnvrm/simples3) ☆`217`
- Go app + library to fetch what's new from AWS [circa10a/go-aws-news](https://github.com/circa10a/go-aws-news) ☆`19`
- AWS Encryption SDK for Go [chainifynet/aws-encryption-sdk-go](https://github.com/chainifynet/aws-encryption-sdk-go) ☆`23`

<a id="third-party-apis--other-apis"></a>
**Other APIs**

- Go library to access geocoding and reverse geocoding APIs [codingsince1985/geo-golang](https://github.com/codingsince1985/geo-golang) ☆`552`
- Wrapper for TMDb API [cyruzin/golang-tmdb](https://github.com/cyruzin/golang-tmdb) ☆`170`
- Go wrapper for the Pushover API [gregdel/pushover](https://github.com/gregdel/pushover) ☆`157`
- Embedded OpenAPI documentation [mvrilo/go-redoc](https://github.com/mvrilo/go-redoc) ☆`94`
- Simple Asterisk Manager Interface (AMI) library fo golang [staskobzar/goami2](https://github.com/staskobzar/goami2) ☆`22`
- Official golang wrapper for Sv443's jokeapi. [Icelain/jokeapi](https://github.com/Icelain/jokeapi) ☆`27`

<a id="third-party-apis--productivity-apis"></a>
**Productivity APIs**

- The golang fuzzy-find cli jira interface [mk-5/fjira](https://github.com/mk-5/fjira) ☆`273`
- Trello API wrapper for Go [adlio/trello](https://github.com/adlio/trello) ☆`228`
- Atlassian Cloud API client [ctreminiom/go-atlassian](https://github.com/ctreminiom/go-atlassian) ☆`218`
- SharePoint SDK for Go [koltyakov/gosip](https://github.com/koltyakov/gosip) ☆`171`
- Database on top of Google Sheets [FreeLeh/GoFreeDB](https://github.com/FreeLeh/GoFreeDB) ☆`91`
- Simple golang airtable API wrapper [mehanizm/airtable](https://github.com/mehanizm/airtable) ☆`85`
- Salesforce REST API client [k-capehart/go-salesforce](https://github.com/k-capehart/go-salesforce) ☆`56`
## Utilities


<a id="utilities--build--release"></a>
**Build & Release**

- Release engineering simplified [goreleaser/goreleaser](https://github.com/goreleaser/goreleaser) ☆`16,198`
- Automated changelog tool [miniscruff/changie](https://github.com/miniscruff/changie) ☆`929`
- Remove old AWS Lambda versions [karl-cardenas-coding/go-lambda-cleanup](https://github.com/karl-cardenas-coding/go-lambda-cleanup) ☆`98`

<a id="utilities--cli-tools"></a>
**CLI Tools**

- The world’s fastest framework for building websites. [gohugoio/hugo](https://github.com/gohugoio/hugo) ☆`90,663`
- Command-line fuzzy finder [junegunn/fzf](https://github.com/junegunn/fzf) ☆`84,994`
- Simple terminal UI for git commands [jesseduffield/lazygit](https://github.com/jesseduffield/lazygit) ☆`84,395`
- Explore Docker image layers [wagoodman/dive](https://github.com/wagoodman/dive) ☆`54,800`
- GitHub’s official command line tool [cli/cli](https://github.com/cli/cli) ☆`47,597`
- A tool for glamorous shell scripts [charmbracelet/gum](https://github.com/charmbracelet/gum) ☆`24,847`
- The personal information dashboard for your terminal [wtfutil/wtf](https://github.com/wtfutil/wtf) ☆`17,159`
- Universal SQL CLI [xo/usql](https://github.com/xo/usql) ☆`10,194`
- Terminal session manager [joshmedeski/sesh](https://github.com/joshmedeski/sesh) ☆`2,949`
- Instant terminal sharing [owenthereal/upterm](https://github.com/owenthereal/upterm) ☆`1,364`
- Binary editor in Go [itchyny/bed](https://github.com/itchyny/bed) ☆`1,346`
- CLI for managing repositories [alajmo/mani](https://github.com/alajmo/mani) ☆`803`
- Control mouse/keyboard remotely [Unrud/remote-touchpad](https://github.com/Unrud/remote-touchpad) ☆`700`
- Fast disk usage analyzer [chenquan/diskusage](https://github.com/chenquan/diskusage) ☆`310`
- Generate Wi-Fi QR codes [reugn/wifiqr](https://github.com/reugn/wifiqr) ☆`288`
- Interactive JSON log viewer [hedhyw/json-log-viewer](https://github.com/hedhyw/json-log-viewer) ☆`244`
- Git contributions graph generator [hrtsegv/gitcs](https://github.com/hrtsegv/gitcs) ☆`137`
- Check yopmail from CLI [antham/yogo](https://github.com/antham/yogo) ☆`48`

<a id="utilities--data-conversion"></a>
**Data Conversion**

- Lodash-style utilities for Go [samber/lo](https://github.com/samber/lo) ☆`21,455`
- Comprehensive util library [duke-git/lancet](https://github.com/duke-git/lancet) ☆`5,303`
- Merge Go structs and maps [darccio/mergo](https://github.com/darccio/mergo) ☆`3,109`
- Pretty-printer for Go structs [goforj/godump](https://github.com/goforj/godump) ☆`1,764`
- Data filtering and conversion [gookit/filter](https://github.com/gookit/filter) ☆`151`
- High-performance generic functions [tiendc/gofn](https://github.com/tiendc/gofn) ☆`54`
- Create optional field pointers [xorcare/pointer](https://github.com/xorcare/pointer) ☆`48`

<a id="utilities--database-extensions"></a>
**Database Extensions**

- Scan database rows to structs [georgysavva/scany](https://github.com/georgysavva/scany) ☆`1,525`

<a id="utilities--date-and-time"></a>
**Date and Time**

- Developer-friendly time package [dromara/carbon](https://github.com/dromara/carbon) ☆`5,230`
- Persian calendar for Go [yaa110/go-persian-calendar](https://github.com/yaa110/go-persian-calendar) ☆`244`
- Better DateTimes for Go [bykof/gostradamus](https://github.com/bykof/gostradamus) ☆`208`
- Fast ISO8601 date parser [relvacode/iso8601](https://github.com/relvacode/iso8601) ☆`170`
- Date handling package [rickb777/date](https://github.com/rickb777/date) ☆`142`

<a id="utilities--dependency-injection"></a>
**Dependency Injection**

- DI-based application framework [uber-go/fx](https://github.com/uber-go/fx) ☆`7,739`
- Reflection-based DI toolkit [uber-go/dig](https://github.com/uber-go/dig) ☆`4,512`
- Simple DI for Go [goioc/di](https://github.com/goioc/di) ☆`378`
- DI framework for Go [i-love-flamingo/dingo](https://github.com/i-love-flamingo/dingo) ☆`189`
- DI with aspect-oriented support [go-kod/kod](https://github.com/go-kod/kod) ☆`201`
- Simple DI container [NVIDIA/gontainer](https://github.com/NVIDIA/gontainer) ☆`157`
- DI with service lifetimes [junioryono/godi](https://github.com/junioryono/godi) ☆`78`
- Reflection-based DI package [matzefriedrich/parsley](https://github.com/matzefriedrich/parsley) ☆`37`
- Type-safe DI for Go [muir/nject](https://github.com/muir/nject) ☆`33`
- DI and IoC package [logrange/linker](https://github.com/logrange/linker) ☆`35`
- Advanced DI solution [firasdarwish/ore](https://github.com/firasdarwish/ore) ☆`28`

<a id="utilities--error-handling"></a>
**Error Handling**

- Represent multiple errors as one [hashicorp/go-multierror](https://github.com/hashicorp/go-multierror) ☆`2,598`
- Error library with portability [cockroachdb/errors](https://github.com/cockroachdb/errors) ☆`2,486`
- Errors with readable stack traces [rotisserie/eris](https://github.com/rotisserie/eris) ☆`1,793`
- Errors with stack trace [ztrue/tracerr](https://github.com/ztrue/tracerr) ☆`1,126`
- Structured error handling [samber/oops](https://github.com/samber/oops) ☆`999`
- Composable error wrapping [Southclaws/fault](https://github.com/Southclaws/fault) ☆`306`

<a id="utilities--file-handling"></a>
**File Handling**

- Easily and securely send things from one computer to another [schollz/croc](https://github.com/schollz/croc) ☆`41,129`
- Excel XLSX library for Go [qax-os/excelize](https://github.com/qax-os/excelize) ☆`21,171`
- PDF processor in Go [pdfcpu/pdfcpu](https://github.com/pdfcpu/pdfcpu) ☆`8,936`
- Filesystem abstraction for Go [spf13/afero](https://github.com/spf13/afero) ☆`6,731`
- Fast disk usage analyzer [dundee/gdu](https://github.com/dundee/gdu) ☆`6,258`
- Office document library [unidoc/unioffice](https://github.com/unidoc/unioffice) ☆`4,950`
- Temporary file upload system [root-gg/plik](https://github.com/root-gg/plik) ☆`1,861`
- HTML to PDF wrapper [SebastiaanKlippert/go-wkhtmltopdf](https://github.com/SebastiaanKlippert/go-wkhtmltopdf) ☆`1,180`
- Pure golang package for reading and writing xz-compressed files [ulikunitz/xz](https://github.com/ulikunitz/xz) ☆`564`
- Create and extract archives [mholt/archives](https://github.com/mholt/archives) ☆`457`
- Abstract file storage [viant/afs](https://github.com/viant/afs) ☆`418`
- Virtual file system for Go [C2FO/vfs](https://github.com/C2FO/vfs) ☆`371`
- Decompression library bindings [gen2brain/go-unarr](https://github.com/gen2brain/go-unarr) ☆`311`
- Go library for reading and writing Microsoft Docx [gomutex/godocx](https://github.com/gomutex/godocx) ☆`276`
- Fast directory traversal [charlievieth/fastwalk](https://github.com/charlievieth/fastwalk) ☆`147`
- CSV reading with tags [artonge/go-csv-tag](https://github.com/artonge/go-csv-tag) ☆`130`
- Parquet file library [parsyl/parquet](https://github.com/parsyl/parquet) ☆`127`
- Multipart form handling [adelowo/gulter](https://github.com/adelowo/gulter) ☆`73`
- Excel binding to struct written in Go.(Only supports Go1.18+) [go-the-way/exl](https://github.com/go-the-way/exl) ☆`33`

<a id="utilities--forms"></a>
**Forms**

- CSRF protection middleware [justinas/nosurf](https://github.com/justinas/nosurf) ☆`1,758`
- CSRF prevention middleware [gorilla/csrf](https://github.com/gorilla/csrf) ☆`1,212`
- URL values to structs [go-playground/form](https://github.com/go-playground/form) ☆`940`
- HTTP request to struct binding [ggicci/httpin](https://github.com/ggicci/httpin) ☆`391`
- Encode structs to query params [sonh/qs](https://github.com/sonh/qs) ☆`82`
- Input validation with struct tags [cinar/checker](https://github.com/cinar/checker) ☆`58`

<a id="utilities--functional"></a>
**Functional**

- Monads and FP for Go [samber/mo](https://github.com/samber/mo) ☆`3,441`
- Iterator library for Go [BooleanCat/go-functional](https://github.com/BooleanCat/go-functional) ☆`536`
- Functional helpers for Go [rjNemo/underscore](https://github.com/rjNemo/underscore) ☆`118`

<a id="utilities--general"></a>
**General**

- Web archiving tool with IM interface [wabarc/wayback](https://github.com/wabarc/wayback) ☆`2,266`
- MIME type detection by magic numbers [gabriel-vasile/mimetype](https://github.com/gabriel-vasile/mimetype) ☆`2,032`
- Go library for creating finite state machines [qmuntal/stateless](https://github.com/qmuntal/stateless) ☆`1,401`
- A fake clock for golang [jonboulle/clockwork](https://github.com/jonboulle/clockwork) ☆`729`
- Validate 18 config formats with JSON Schema and XSD [Boeing/config-file-validator](https://github.com/Boeing/config-file-validator) ☆`519`
- DRY (don't repeat yourself) package for Go [ungerik/go-dry](https://github.com/ungerik/go-dry) ☆`488`
- Load environment variables from `.env` or `io.Reader` in Go. [subosito/gotenv](https://github.com/subosito/gotenv) ☆`310`
- Toolbox - go utility library [viant/toolbox](https://github.com/viant/toolbox) ☆`230`
- Expression evaluation in golang [maja42/goval](https://github.com/maja42/goval) ☆`176`
- Fast Concurrent / Parallel Sorting in Go [jfcg/sorty](https://github.com/jfcg/sorty) ☆`146`
- A simple package to execute shell commands on linux, windows and osx [commander-cli/cmd](https://github.com/commander-cli/cmd) ☆`161`
- Cookies, but with structs, for happiness. [syntaqx/cookie](https://github.com/syntaqx/cookie) ☆`114`
- Fast deep-copy library for Go [tiendc/go-deepcopy](https://github.com/tiendc/go-deepcopy) ☆`129`
- All you need when you are working with countries in Go. [pioz/countries](https://github.com/pioz/countries) ☆`101`
- Scan file lines backward [icza/backscanner](https://github.com/icza/backscanner) ☆`70`
- Go library for PHP community with convenient functions [arthurkushman/pgo](https://github.com/arthurkushman/pgo) ☆`88`
- Golang source code parsing, usage like reflect package [wzshiming/gotype](https://github.com/wzshiming/gotype) ☆`65`
- A zero-allocation debouncer [floatdrop/debounce](https://github.com/floatdrop/debounce) ☆`37`
- FreeDesktop.org (xdg) Specs implemented in Go [rkoesters/xdg](https://github.com/rkoesters/xdg) ☆`50`
- Collection of useful functions. Complete simple tasks faster! [kazhuravlev/just](https://github.com/kazhuravlev/just) ☆`38`
- Provide Go Statistics Handler, Struct, Measure Method [osamingo/gosh](https://github.com/osamingo/gosh) ☆`37`
- OpenAPI3 types for Go [mikekonan/go-types](https://github.com/mikekonan/go-types) ☆`24`
- Graceful termination primitives [skovtunenko/graterm](https://github.com/skovtunenko/graterm) ☆`30`

<a id="utilities--logging"></a>
**Logging**

- Structured, pluggable logging for Go. [sirupsen/logrus](https://github.com/sirupsen/logrus) ☆`25,787`
- Fast structured logging [uber-go/zap](https://github.com/uber-go/zap) ☆`24,714`
- Zero allocation JSON logger [rs/zerolog](https://github.com/rs/zerolog) ☆`12,536`
- Leveled execution logs [golang/glog](https://github.com/golang/glog) ☆`3,595`
- Colored pretty printer for Go [k0kubun/pp](https://github.com/k0kubun/pp) ☆`2,055`
- TUI for journald, Docker, K8s logs [Lifailon/lazyjournal](https://github.com/Lifailon/lazyjournal) ☆`1,463`
- Colorized slog handler [lmittmann/tint](https://github.com/lmittmann/tint) ☆`1,377`
- Official Sentry SDK for Go [getsentry/sentry-go](https://github.com/getsentry/sentry-go) ☆`1,110`
- Fastest structured logging [phuslu/log](https://github.com/phuslu/log) ☆`881`
- Workflow design for slog handlers [samber/slog-multi](https://github.com/samber/slog-multi) ☆`646`
- Configurable logging library [gookit/slog](https://github.com/gookit/slog) ☆`556`
- Pretty-print HTTP requests [henvic/httpretty](https://github.com/henvic/httpretty) ☆`457`
- Logging utilities for Go [hashicorp/logutils](https://github.com/hashicorp/logutils) ☆`372`
- SQL database logger [simukti/sqldb-logger](https://github.com/simukti/sqldb-logger) ☆`379`
- Slog attribute formatting [samber/slog-formatter](https://github.com/samber/slog-formatter) ☆`230`
- Log rolling library [DeRuina/timberjack](https://github.com/DeRuina/timberjack) ☆`175`
- Zap logger with context [yuseferi/zax](https://github.com/yuseferi/zax) ☆`39`
- Tiny debug logging tool [clok/kemba](https://github.com/clok/kemba) ☆`18`

<a id="utilities--networking-utils"></a>
**Networking Utils**

- Manage apps on different ports [cristianoliveira/ergo](https://github.com/cristianoliveira/ergo) ☆`651`
- Parallel HTTP download [htcat/htcat](https://github.com/htcat/htcat) ☆`557`
- Persistent SSH tunnels [ferama/rospo](https://github.com/ferama/rospo) ☆`378`

<a id="utilities--project-layout"></a>
**Project Layout**

- Standard Go project layout [golang-standards/project-layout](https://github.com/golang-standards/project-layout) ☆`56,757`
- Spin up Go projects with popular frameworks [Melkeydev/go-blueprint](https://github.com/Melkeydev/go-blueprint) ☆`8,985`
- K8s service starter kit [ardanlabs/service](https://github.com/ardanlabs/service) ☆`4,140`
- Generate full-stack web projects [Shpota/goxygen](https://github.com/Shpota/goxygen) ☆`3,583`
- Full-stack web development starter kit [mikestefanello/pagoda](https://github.com/mikestefanello/pagoda) ☆`2,965`
- CLI for building Go apps [go-nunu/nunu](https://github.com/go-nunu/nunu) ☆`2,612`
- Opinionated web app structure [naughtygopher/goapp](https://github.com/naughtygopher/goapp) ☆`1,075`
- Go project template [lacion/cookiecutter-golang](https://github.com/lacion/cookiecutter-golang) ☆`735`
- Production-ready RESTful API template [allaboutapps/go-starter](https://github.com/allaboutapps/go-starter) ☆`625`
- Go app GitHub template [golang-templates/seed](https://github.com/golang-templates/seed) ☆`564`
- Modular todo backend as a product microservice example [Fs02/go-todo-backend](https://github.com/Fs02/go-todo-backend) ☆`339`
- Minimal HTTP server template [raeperd/kickstart.go](https://github.com/raeperd/kickstart.go) ☆`112`
- Go project structure guide [wangyoucao577/go-project-layout](https://github.com/wangyoucao577/go-project-layout) ☆`26`

<a id="utilities--resilience--retry"></a>
**Resilience & Retry**

- Simple retry mechanism [avast/retry-go](https://github.com/avast/retry-go) ☆`2,961`
- Resiliency patterns for golang [eapache/go-resiliency](https://github.com/eapache/go-resiliency) ☆`2,370`
- Fault tolerance patterns [failsafe-go/failsafe-go](https://github.com/failsafe-go/failsafe-go) ☆`2,270`
- Hystrix-like circuit breaker [cep21/circuit](https://github.com/cep21/circuit) ☆`815`
- Distributed rate limiters [mennanov/limiters](https://github.com/mennanov/limiters) ☆`654`
- Advanced retry mechanism [kamilsk/retry](https://github.com/kamilsk/retry) ☆`344`
- High-performance rate limiter [webriots/rate](https://github.com/webriots/rate) ☆`172`

<a id="utilities--strings"></a>
**Strings**

- String functions from other langs [huandu/xstrings](https://github.com/huandu/xstrings) ☆`1,414`
- CLI string operations [abhimanyu003/sttr](https://github.com/abhimanyu003/sttr) ☆`1,349`
- String case conversions [gobeam/stringy](https://github.com/gobeam/stringy) ☆`249`
- String utilities for Go [ozgio/strutil](https://github.com/ozgio/strutil) ☆`206`

<a id="utilities--system--process"></a>
**System & Process**

- EBPF library for Go [cilium/ebpf](https://github.com/cilium/ebpf) ☆`8,056`
- Crash your app in style [maruel/panicparse](https://github.com/maruel/panicparse) ☆`3,704`
- Cross-platform supervisor [immortal/immortal](https://github.com/immortal/immortal) ☆`844`
- Delve is a debugger for the Go programming language. [derekparker/delve](https://github.com/derekparker/delve) ☆`660`
- Transpile C to Go [gotranspile/cxgo](https://github.com/gotranspile/cxgo) ☆`400`

<a id="utilities--uuid"></a>
**UUID**

- ULID implementation [oklog/ulid](https://github.com/oklog/ulid) ☆`5,051`
- UUID library for Go [gofrs/uuid](https://github.com/gofrs/uuid) ☆`1,814`
- Sonyflake-based ID generator [osamingo/indigo](https://github.com/osamingo/indigo) ☆`111`
- Fast cryptographically safe Guid generator for Go [sdrapkin/guid](https://github.com/sdrapkin/guid) ☆`75`
- Fast, dependable universally unique ids [twharmon/gouid](https://github.com/twharmon/gouid) ☆`25`
## Version Control & Packages


<a id="version-control--packages--git-apis"></a>
**Git APIs**

- Go library for accessing the GitHub v3 API [google/go-github](https://github.com/google/go-github) ☆`11,355`
- GitHub GraphQL API v4 client [shurcooL/githubv4](https://github.com/shurcooL/githubv4) ☆`1,205`
- Access GitHub trending repositories [andygrunwald/go-trending](https://github.com/andygrunwald/go-trending) ☆`146`
- Go client/library for Gerrit Code Review [andygrunwald/go-gerrit](https://github.com/andygrunwald/go-gerrit) ☆`106`

<a id="version-control--packages--package-management"></a>
**Package Management**

- SBOM generator for containers [anchore/syft](https://github.com/anchore/syft) ☆`10,041`
- A Go module datastore and proxy [gomods/athens](https://github.com/gomods/athens) ☆`4,835`
- Update, export, and migrate binaries from $GOBIN [nao1215/gup](https://github.com/nao1215/gup) ☆`635`
- An independent package manager for compiled binaries. [marwanhawari/stew](https://github.com/marwanhawari/stew) ☆`365`
- TUI for Go dependency updates [chaindead/modup](https://github.com/chaindead/modup) ☆`65`

<a id="version-control--packages--version-control"></a>
**Version Control**

- Pure Go Git implementation [go-git/go-git](https://github.com/go-git/go-git) ☆`7,874`
- Changelog generator from Git [antham/chyle](https://github.com/antham/chyle) ☆`165`
- Per-repo shared Git hooks [gabyx/Githooks](https://github.com/gabyx/Githooks) ☆`134`
- Enforce git message commit consistency [antham/gommit](https://github.com/antham/gommit) ☆`115`
- Manipulate and inspect VCS repositories in Go [sourcegraph/go-vcs](https://github.com/sourcegraph/go-vcs) ☆`82`
- Universal VCS client library [jfrog/froggit-go](https://github.com/jfrog/froggit-go) ☆`54`
- Useful set of tools which helps to manage git tags [kazhuravlev/git-tools](https://github.com/kazhuravlev/git-tools) ☆`33`
## Web Development


<a id="web-development--microservices"></a>
**Microservices**

- Microservices framework with CLI tools [zeromicro/go-zero](https://github.com/zeromicro/go-zero) ☆`33,459`
- Your ultimate Go microservices framework for the cloud-native era. [go-kratos/kratos](https://github.com/go-kratos/kratos) ☆`26,050`
- A framework for agents, tools and services [micro/go-micro](https://github.com/micro/go-micro) ☆`23,074`
- Feature-rich RPC framework [smallnest/rpcx](https://github.com/smallnest/rpcx) ☆`8,314`
- High-performance Go RPC framework [cloudwego/kitex](https://github.com/cloudwego/kitex) ☆`8,079`
- Code generation framework for Go [go-dev-frame/sponge](https://github.com/go-dev-frame/sponge) ☆`2,863`
- A Go framework for the API or Microservice [go-eagle/eagle](https://github.com/go-eagle/eagle) ☆`2,419`
- A pluggable, high-performance RPC framework written in golang [trpc-group/trpc-go](https://github.com/trpc-group/trpc-go) ☆`1,231`
- OpenAPI 3 and gRPC microservices framework [unionj-cloud/go-doudou](https://github.com/unionj-cloud/go-doudou) ☆`1,171`
- A Go distributed systems development framework [gmsec/micro](https://github.com/gmsec/micro) ☆`27`

<a id="web-development--middlewares"></a>
**Middlewares**

- Idiomatic HTTP Middleware for Golang [urfave/negroni](https://github.com/urfave/negroni) ☆`7,526`
- Go minifiers for web formats [tdewolff/minify](https://github.com/tdewolff/minify) ☆`4,163`
- Go net/http configurable handler to handle CORS requests [rs/cors](https://github.com/rs/cors) ☆`2,902`
- Simple middleware to rate-limit HTTP requests. [didip/tollbooth](https://github.com/didip/tollbooth) ☆`2,848`
- Render JSON, XML, HTML, binary [unrolled/render](https://github.com/unrolled/render) ☆`2,000`
- Go fault injection library [lingrino/go-fault](https://github.com/lingrino/go-fault) ☆`556`
- Perhaps the best CORS middleware library for Go [jub0bs/cors](https://github.com/jub0bs/cors) ☆`228`
- Middlewares for Echo framework [faabiosr/echo-middleware](https://github.com/faabiosr/echo-middleware) ☆`16`

<a id="web-development--routers"></a>
**Routers**

- Lightweight idiomatic HTTP router [go-chi/chi](https://github.com/go-chi/chi) ☆`23,352`
- A lightning fast HTTP router [gowww/router](https://github.com/gowww/router) ☆`185`
- Bxog is a simple and fast HTTP router for Go (HTTP request multiplexer). [claygod/Bxog](https://github.com/claygod/Bxog) ☆`104`
- A golang http router based on trie tree. [bmf-san/goblin](https://github.com/bmf-san/goblin) ☆`82`
- Simple HTTP router for Go [ngamux/ngamux](https://github.com/ngamux/ngamux) ☆`71`
- Golang http router with elegance, speed, and flexibility [muir/nchi](https://github.com/muir/nchi) ☆`19`

<a id="web-development--template-engines"></a>
**Template Engines**

- A language for writing HTML user interfaces in Go. [a-h/templ](https://github.com/a-h/templ) ☆`10,624`
- Fast template engine for Go [valyala/quicktemplate](https://github.com/valyala/quicktemplate) ☆`3,326`
- Create PDFs with Bootstrap grid [johnfercher/maroto](https://github.com/johnfercher/maroto) ☆`2,789`
- Jet template engine [CloudyKit/jet](https://github.com/CloudyKit/jet) ☆`1,410`
- A Liquid template engine in Go [osteele/liquid](https://github.com/osteele/liquid) ☆`362`
- Template functions for Go [go-sprout/sprout](https://github.com/go-sprout/sprout) ☆`233`
- Template engine with Go code output [goradd/got](https://github.com/goradd/got) ☆`38`

<a id="web-development--web-frameworks"></a>
**Web Frameworks**

- High-performance HTTP framework [gin-gonic/gin](https://github.com/gin-gonic/gin) ☆`89,774`
- Express inspired web framework written in Go [gofiber/fiber](https://github.com/gofiber/fiber) ☆`40,476`
- High-performance web framework [beego/beego](https://github.com/beego/beego) ☆`32,484`
- High performance, minimalist Go web framework [labstack/echo](https://github.com/labstack/echo) ☆`32,959`
- Microservice framework for Go [gofr-dev/gofr](https://github.com/gofr-dev/gofr) ☆`20,762`
- Powerful full-stack framework [gogf/gf](https://github.com/gogf/gf) ☆`13,328`
- High-performance HTTP framework [cloudwego/hertz](https://github.com/cloudwego/hertz) ☆`7,414`
- Design-first API framework [goadesign/goa](https://github.com/goadesign/goa) ☆`6,123`
- Go Implementation For Apache Dubbo . [apache/dubbo-go](https://github.com/apache/dubbo-go) ☆`4,991`
- The full-featured Golang Development Framework skeleton [goravel/goravel](https://github.com/goravel/goravel) ☆`4,985`
- Huma REST/HTTP API Framework for Golang with OpenAPI 3.1 [danielgtaylor/huma](https://github.com/danielgtaylor/huma) ☆`4,597`
- Modern Confluence alternative [documize/community](https://github.com/documize/community) ☆`2,421`
- UI components for Templ [axadrn/shadcn-templ](https://github.com/axadrn/shadcn-templ) ☆`1,816`
- Web framework with OpenAPI 3 [go-fuego/fuego](https://github.com/go-fuego/fuego) ☆`1,782`
- The enterprise REST API framework [go-goyave/goyave](https://github.com/go-goyave/goyave) ☆`1,787`
- Micro web framework on fasthttp [savsgio/atreugo](https://github.com/savsgio/atreugo) ☆`1,302`
- Modular framework for Go apps [ankorstore/yokai](https://github.com/ankorstore/yokai) ☆`838`
- Workflow-as-code orchestration [indeedeng/iwf](https://github.com/indeedeng/iwf) ☆`666`
- Flexible Go web framework [i-love-flamingo/flamingo-commerce](https://github.com/i-love-flamingo/flamingo-commerce) ☆`596`
- Flexible Go web framework [i-love-flamingo/flamingo](https://github.com/i-love-flamingo/flamingo) ☆`562`
- All-in-One Backend as a Service with Headless CMS Power [fastschema/fastschema](https://github.com/fastschema/fastschema) ☆`576`
- The web framework for Golang [uadmin/uadmin](https://github.com/uadmin/uadmin) ☆`357`
- Gin auto binding, grpc and annotated route [xxjwxc/ginrpc](https://github.com/xxjwxc/ginrpc) ☆`303`
- High-performance CLI and web apps [hidevopsio/hiboot](https://github.com/hidevopsio/hiboot) ☆`179`
- Cloud-native microservice framework [beatlabs/patron](https://github.com/beatlabs/patron) ☆`127`
- Lightweight DI framework [gone-io/gone](https://github.com/gone-io/gone) ☆`130`
- Simple microservice framework [claygod/microservice](https://github.com/claygod/microservice) ☆`123`
- Simple and fast web framework [gookit/rux](https://github.com/gookit/rux) ☆`101`
- Web framework on html/template [yaitoo/xun](https://github.com/yaitoo/xun) ☆`93`
- A very simple CSS parser, written in Go [napsy/go-css](https://github.com/napsy/go-css) ☆`95`
- API framework written in Golang. [abemedia/go-don](https://github.com/abemedia/go-don) ☆`59`
- Laravel inspired web framework written in Go [JiveGroup/gFly](https://github.com/JiveGroup/gFly) ☆`50`
- API Framework supporting REST and RPC. [clubpay/ronykit](https://github.com/clubpay/ronykit) ☆`38`
- GRPC + HTTP/2 production framework [SaiNageswarS/go-api-boot](https://github.com/SaiNageswarS/go-api-boot) ☆`35`

<a id="web-development--webassembly"></a>
**WebAssembly**

- Go compiler for microcontrollers [tinygo-org/tinygo](https://github.com/tinygo-org/tinygo) ☆`18,202`
- Run WASM tests inside your browser [agnivade/wasmbrowsertest](https://github.com/agnivade/wasmbrowsertest) ☆`213`
- Extism Go SDK - easily run WebAssembly modules in your Go applications [extism/go-sdk](https://github.com/extism/go-sdk) ☆`187`
## Workflow & Scheduling


<a id="workflow--scheduling--job-scheduler"></a>
**Job Scheduler**

- Background tasks, AI agents, and durable workflows [hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet) ☆`8,401`
- Easy and fluent Go cron scheduling [go-co-op/gocron](https://github.com/go-co-op/gocron) ☆`7,204`
- Minimalist and zero-dependency scheduling library for Go [reugn/go-quartz](https://github.com/reugn/go-quartz) ☆`2,017`
- Lightweight cron expression parser [adhocore/gronx](https://github.com/adhocore/gronx) ☆`515`
- Simple but powerful DAG scheduler and dashboard [fieldryand/goflow](https://github.com/fieldryand/goflow) ☆`484`
- In-process task scheduler [madflojo/tasks](https://github.com/madflojo/tasks) ☆`335`
- Cheek: a pico-sized declarative job scheduler [bart6114/cheek](https://github.com/bart6114/cheek) ☆`202`
- Golang job scheduler [deepaksinghvi/cdule](https://github.com/deepaksinghvi/cdule) ☆`61`
- Task dependencies, timeouts, and cron expressions [pardnchiu/go-scheduler](https://github.com/pardnchiu/go-scheduler) ☆`37`
- A job scheduler for Go with the ability to fast-forward time. [romshark/sched](https://github.com/romshark/sched) ☆`30`

<a id="workflow--scheduling--workflow-frameworks"></a>
**Workflow Frameworks**

- Temporal service [temporalio/temporal](https://github.com/temporalio/temporal) ☆`24,943`
- Workflow Engine for Kubernetes [argoproj/argo-workflows](https://github.com/argoproj/argo-workflows) ☆`17,146`
- Fancy stream processing made operationally mundane [redpanda-data/connect](https://github.com/redpanda-data/connect) ☆`8,824`
- Workflow engine with Web UI [dagucloud/dagu](https://github.com/dagucloud/dagu) ☆`4,783`
- ETL streaming parser for Go [jf-tech/omniparser](https://github.com/jf-tech/omniparser) ☆`1,084`
- Task-parallel programming library [noneback/go-taskflow](https://github.com/noneback/go-taskflow) ☆`645`
- Cadence workflow client for Go [cadence-workflow/cadence-go-client](https://github.com/cadence-workflow/cadence-go-client) ☆`381`
- Type-safe workflow orchestration [luno/workflow](https://github.com/luno/workflow) ☆`265`


---

## 🏆 Top 100 by Stars

> The most starred projects in this list, sorted by GitHub stars.

1. Runs open models on your machine, or through its cloud [ollama/ollama](https://github.com/ollama/ollama) ☆`189,542`
1. Production-Grade Container Scheduling and Management [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) ☆`129,011`
1. Reverse proxy for a server behind NAT [fatedier/frp](https://github.com/fatedier/frp) ☆`111,129`
1. Open Source Continuous File Synchronization [syncthing/syncthing](https://github.com/syncthing/syncthing) ☆`91,546`
1. The world’s fastest framework for building websites. [gohugoio/hugo](https://github.com/gohugoio/hugo) ☆`90,663`
1. High-performance HTTP framework [gin-gonic/gin](https://github.com/gin-gonic/gin) ☆`89,774`
1. Command-line fuzzy finder [junegunn/fzf](https://github.com/junegunn/fzf) ☆`84,994`
1. Simple terminal UI for git commands [jesseduffield/lazygit](https://github.com/jesseduffield/lazygit) ☆`84,395`
1. Multi-platform web server with HTTPS [caddyserver/caddy](https://github.com/caddyserver/caddy) ☆`80,135`
1. Dashboards for metrics, logs, and traces [grafana/grafana](https://github.com/grafana/grafana) ☆`78,557`
1. Run your GitHub Actions locally [nektos/act](https://github.com/nektos/act) ☆`72,902`
1. Container ecosystem components [moby/moby](https://github.com/moby/moby) ☆`72,388`
1. The Prometheus monitoring system and time series database. [prometheus/prometheus](https://github.com/prometheus/prometheus) ☆`68,292`
1. The Cloud Native Application Proxy [traefik/traefik](https://github.com/traefik/traefik) ☆`66,067`
1. Syncs files with cloud storage [rclone/rclone](https://github.com/rclone/rclone) ☆`61,608`
1. Self-hosted Git service [go-gitea/gitea](https://github.com/go-gitea/gitea) ☆`59,559`
1. Standard Go project layout [golang-standards/project-layout](https://github.com/golang-standards/project-layout) ☆`56,757`
1. Explore Docker image layers [wagoodman/dive](https://github.com/wagoodman/dive) ☆`54,800`
1. The lazier way to manage everything docker [jesseduffield/lazydocker](https://github.com/jesseduffield/lazydocker) ☆`53,604`
1. Distributed key-value store [etcd-io/etcd](https://github.com/etcd-io/etcd) ☆`52,714`
1. Go implementation of the Ethereum protocol [ethereum/go-ethereum](https://github.com/ethereum/go-ethereum) ☆`51,504`
1. Runs open models for chat, images, and speech on your machines [mudler/LocalAI](https://github.com/mudler/LocalAI) ☆`50,765`
1. GitHub’s official command line tool [cli/cli](https://github.com/cli/cli) ☆`47,597`
1. Cloud-native vector database [milvus-io/milvus](https://github.com/milvus-io/milvus) ☆`46,830`
1. Self-hosted control server for Tailscale [juanfont/headscale](https://github.com/juanfont/headscale) ☆`46,676`
1. A powerful little TUI framework [charmbracelet/bubbletea](https://github.com/charmbracelet/bubbletea) ☆`46,101`
1. A Commander for modern Go CLI interactions [spf13/cobra](https://github.com/spf13/cobra) ☆`44,996`
1. Easily and securely send things from one computer to another [schollz/croc](https://github.com/schollz/croc) ☆`41,129`
1. Cloud-native distributed SQL DB [pingcap/tidb](https://github.com/pingcap/tidb) ☆`40,815`
1. The easiest, most secure way to use WireGuard and 2FA. [tailscale/tailscale](https://github.com/tailscale/tailscale) ☆`40,510`
1. Express inspired web framework written in Go [gofiber/fiber](https://github.com/gofiber/fiber) ☆`40,476`
1. Finds vulnerabilities and secrets in images and repos [aquasecurity/trivy](https://github.com/aquasecurity/trivy) ☆`40,081`
1. The fantastic ORM library for Golang, aims to be developer friendly [go-gorm/gorm](https://github.com/go-gorm/gorm) ☆`40,019`
1. End-to-end developer platform [harness/harness](https://github.com/harness/harness) ☆`39,049`
1. Connect, secure, control, and observe services. [istio/istio](https://github.com/istio/istio) ☆`38,569`
1. Fast, secure backup program [restic/restic](https://github.com/restic/restic) ☆`37,830`
1. Fast distributed storage for blobs [seaweedfs/seaweedfs](https://github.com/seaweedfs/seaweedfs) ☆`36,481`
1. Kubernetes CLI To Manage Your Clusters In Style! [derailed/k9s](https://github.com/derailed/k9s) ☆`35,252`
1. Lightweight Kubernetes [k3s-io/k3s](https://github.com/k3s-io/k3s) ☆`34,728`
1. Microservices framework with CLI tools [zeromicro/go-zero](https://github.com/zeromicro/go-zero) ☆`33,459`
1. High performance, minimalist Go web framework [labstack/echo](https://github.com/labstack/echo) ☆`32,959`
1. Cloud native distributed SQL database [cockroachdb/cockroach](https://github.com/cockroachdb/cockroach) ☆`32,673`
1. A modern load testing tool, using Go and JavaScript [grafana/k6](https://github.com/grafana/k6) ☆`32,503`
1. High-performance web framework [beego/beego](https://github.com/beego/beego) ☆`32,484`
1. Run Kubernetes locally [kubernetes/minikube](https://github.com/kubernetes/minikube) ☆`32,297`
1. Container runtimes on macOS (and Linux) with minimal setup [abiosoft/colima](https://github.com/abiosoft/colima) ☆`31,975`
1. Scalable datastore for metrics, events, and real-time analytics [influxdata/influxdb](https://github.com/influxdata/influxdb) ☆`31,853`
1. Mesh network across machines you control [netbirdio/netbird](https://github.com/netbirdio/netbird) ☆`31,639`
1. Go configuration with fangs [spf13/viper](https://github.com/spf13/viper) ☆`30,646`
1. The Kubernetes Package Manager [helm/helm](https://github.com/helm/helm) ☆`30,634`
1. Container registry with access control and scanning [goharbor/harbor](https://github.com/goharbor/harbor) ☆`30,096`
1. Like Prometheus, but for logs. [grafana/loki](https://github.com/grafana/loki) ☆`29,573`
1. Cross platform GUI toolkit in Go inspired by Material Design [fyne-io/fyne](https://github.com/fyne-io/fyne) ☆`28,902`
1. Assertions and mocks for testing [stretchr/testify](https://github.com/stretchr/testify) ☆`26,264`
1. Your ultimate Go microservices framework for the cloud-native era. [go-kratos/kratos](https://github.com/go-kratos/kratos) ☆`26,050`
1. Pulumi - Infrastructure as Code in any programming language [pulumi/pulumi](https://github.com/pulumi/pulumi) ☆`25,993`
1. EBPF-based Networking, Security, and Observability [cilium/cilium](https://github.com/cilium/cilium) ☆`25,968`
1. Structured, pluggable logging for Go. [sirupsen/logrus](https://github.com/sirupsen/logrus) ☆`25,787`
1. Web scraping framework for Go [gocolly/colly](https://github.com/gocolly/colly) ☆`25,611`
1. HTTP load testing tool and library. It's over 9000! [tsenart/vegeta](https://github.com/tsenart/vegeta) ☆`25,263`
1. Dolt – Git for Data [dolthub/dolt](https://github.com/dolthub/dolt) ☆`25,075`
1. Delve is a debugger for the Go programming language. [go-delve/delve](https://github.com/go-delve/delve) ☆`24,987`
1. Temporal service [temporalio/temporal](https://github.com/temporalio/temporal) ☆`24,943`
1. A tool for glamorous shell scripts [charmbracelet/gum](https://github.com/charmbracelet/gum) ☆`24,847`
1. Simple encryption tool [FiloSottile/age](https://github.com/FiloSottile/age) ☆`24,843`
1. Declarative Continuous Deployment for Kubernetes [argoproj/argo-cd](https://github.com/argoproj/argo-cd) ☆`24,778`
1. Fast structured logging [uber-go/zap](https://github.com/uber-go/zap) ☆`24,714`
1. Fast CLI framework for Go [urfave/cli](https://github.com/urfave/cli) ☆`24,334`
1. Live reload for Go apps [air-verse/air](https://github.com/air-verse/air) ☆`24,167`
1. Fast HTTP package for Go [valyala/fasthttp](https://github.com/valyala/fasthttp) ☆`23,528`
1. Distributed tracing platform [jaegertracing/jaeger](https://github.com/jaegertracing/jaeger) ☆`23,498`
1. Lightweight idiomatic HTTP router [go-chi/chi](https://github.com/go-chi/chi) ☆`23,352`
1. The Go language implementation of gRPC. HTTP/2 based RPC [grpc/grpc-go](https://github.com/grpc/grpc-go) ☆`23,139`
1. A framework for agents, tools and services [micro/go-micro](https://github.com/micro/go-micro) ☆`23,074`
1. Linux virtual machines, with a focus on running containers [lima-vm/lima](https://github.com/lima-vm/lima) ☆`22,592`
1. Redis Go client [redis/go-redis](https://github.com/redis/go-redis) ☆`22,296`
1. High-performance graph database for real-time use cases [dgraph-io/dgraph](https://github.com/dgraph-io/dgraph) ☆`21,854`
1. An open and reliable container runtime [containerd/containerd](https://github.com/containerd/containerd) ☆`21,570`
1. Lodash-style utilities for Go [samber/lo](https://github.com/samber/lo) ☆`21,455`
1. Database clustering for MySQL [vitessio/vitess](https://github.com/vitessio/vitess) ☆`21,448`
1. High-performance NATS message server [nats-io/nats-server](https://github.com/nats-io/nats-server) ☆`21,399`
1. Access gateway for servers, Kubernetes, and databases [gravitational/teleport](https://github.com/gravitational/teleport) ☆`21,179`
1. Excel XLSX library for Go [qax-os/excelize](https://github.com/qax-os/excelize) ☆`21,171`
1. Microservice framework for Go [gofr-dev/gofr](https://github.com/gofr-dev/gofr) ☆`20,762`
1. Terminal JSON viewer & processor [antonmedv/fx](https://github.com/antonmedv/fx) ☆`20,731`
1. Authorization library for Go [apache/casbin](https://github.com/apache/casbin) ☆`20,536`
1. Struct and field validation for Go [go-playground/validator](https://github.com/go-playground/validator) ☆`20,248`
1. API testing with auto mocks [keploy/keploy](https://github.com/keploy/keploy) ☆`20,172`
1. Fast linters runner for Go [golangci/golangci-lint](https://github.com/golangci/golangci-lint) ☆`19,577`
1. Reports resource use of running containers [google/cadvisor](https://github.com/google/cadvisor) ☆`19,574`
1. Database migrations. CLI and Golang library. [golang-migrate/migrate](https://github.com/golang-migrate/migrate) ☆`19,232`
1. Generate type-safe code from SQL [sqlc-dev/sqlc](https://github.com/sqlc-dev/sqlc) ☆`18,632`
1. Overlay network for hosts you control [slackhq/nebula](https://github.com/slackhq/nebula) ☆`18,607`
1. Fast time series database and monitoring [VictoriaMetrics/VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) ☆`18,393`
1. Go compiler for microcontrollers [tinygo-org/tinygo](https://github.com/tinygo-org/tinygo) ☆`18,202`
1. Lightweight distributed SQLite [rqlite/rqlite](https://github.com/rqlite/rqlite) ☆`17,998`
1. Collects metrics, logs, and events [influxdata/telegraf](https://github.com/influxdata/telegraf) ☆`17,944`
1. Serves OAuth 2.0 and OpenID Connect, and uses your login app [ory/hydra](https://github.com/ory/hydra) ☆`17,707`
1. An entity framework for Go [ent/ent](https://github.com/ent/ent) ☆`17,248`
1. IPFS daemon with CLI, HTTP gateway, and RPC [ipfs/kubo](https://github.com/ipfs/kubo) ☆`17,199`


---

## 🌱 2 rising

> Updated in the last two months, and still under the star threshold. Newest first.

1. Filesystem mocks for Go tests, with errors and latency [balinomad/go-mockfs](https://github.com/balinomad/go-mockfs) ☆`9`
1. Fast IPv4/IPv6 set operations with arbitrary masks [yanet-platform/xnetip](https://github.com/yanet-platform/xnetip) ☆`1`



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