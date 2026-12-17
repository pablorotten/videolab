# videolab ideas

A living list of future ideas, experiments, and things worth exploring

Legend: ⭐ popular — worth trying first · 💩 not recommended · ✅ tested · 🤖 has MCP (agent control) · 🆓 free · 🔓 open source · ⚠️ free for personal use — paid licence needed for professional/company use · 💰 paid · 🟡 freemium (free tier + paid) · ❔ unverified

Sorted within each section: free / open source → freemium → paid, with starred items first in each group.

## Video editors

| Tool | Cost / Source | MCP | Tested | Description |
|---|---|---|---|---|
| **⭐ FableCut** | 🆓 🔓 | 🤖 | ✅ | Free, open-source local video editor with working MCP tools; browser UI at localhost:7777. Currently used for the Instagram Reel. |
| **⭐ Kinocut (ex mcp-video)** | 🆓 🔓 | 🤖 | — | Open-source, guardrailed FFmpeg MCP server (~87 tools: trim, concat, subtitles, audio). |
| **Kdenlive** | 🆓 🔓 | 🤖 | — | Free open-source NLE; community MCP server exists (`kdenlive-mcp-server`). |
| **💩 OpenCut** | 🆓 🔓 | — | — | Open-source CapCut alternative (web/desktop/mobile); MCP/API announced as coming soon. |
| **Shotcut** | 🆓 🔓 | — | — | Free open-source NLE without MCP. |
| **OpenShot** | 🆓 🔓 | — | — | Free open-source NLE without MCP. |
| **Olive** | 🆓 🔓 | — | — | Free open-source NLE, early-stage. |
| **LosslessCut** | 🆓 🔓 | — | — | Instant stream-copy trimming; good for rough cuts. |
| **Blender VSE** | 🆓 🔓 | — | — | Free 3D app with a capable, Python-scriptable video sequence editor. |
| **DaVinci Resolve (free)** | 🆓 | — | ✅ | Professional NLE; MCP control is Studio-only, community bridges failed on this build. Installed. |
| **CapCut** | 🟡 | — | — | Commercial mobile/desktop editor; current €20/month subscription to replace. |
| **SmoothCapture** | 🟡 | 🤖 | — | Screen capture app with built-in MCP editing by description. |
| **Descript** | 🟡 | 🤖 | — | Transcript-first editor with hosted MCP (import, transcribe, captions, reframe); from ~$16/mo. |
| **invideo** | 🟡 | 🤖 | — | Cloud timeline editor with remote MCP server and generation models. |
| **Kapwing** | 🟡 | 🤖 | — | Browser video editor with an MCP connector. |
| **JSON2Video** | 🟡 | 🤖 | — | JSON-to-video cloud API with hosted MCP; 600 watermarked free credits. |
| **OpusClip** | 🟡 | 🤖 | — | Hosted MCP (29 tools) that turns long video into captioned shorts. |
| **Reap** | 🟡 | 🤖 | — | Hosted MCP for clipping, captions, dubbing and translation. |
| **⭐ ChatCut Desktop** | 💰 | 🤖 | ✅ | Commercial AI video editor with a local MCP server (82 tools); requires sign-in. Installed, not yet tested end-to-end. |
| **DaVinci Resolve Studio** | 💰 | 🤖 | — | Paid one-time upgrade with native MCP support. |
| **Adobe Premiere Pro** | 💰 | 🤖 | — | Pro NLE; community MCP bridges add timeline/keyframe control. Subscription. |
| **Jumper** | 💰 | 🤖 | — | AI assistant for Premiere/Resolve with a local MCP server to search footage and build sequences. |
| **Shotstack** | 💰 | 🤖 | — | Cloud video renderer (MCP) that turns an agent's JSON timeline into an MP4. |
| **Creatomate** | 💰 | 🤖 | — | Template-based cloud video rendering API with MCP. |
| **Plainly** | 💰 | 🤖 | — | Cloud renderer for After Effects templates via API with MCP. |
| **VideoEdit MCP** | 💰 | 🤖 | — | Frame-precise agent video editing with a visual surface; 7-day free trial. |
| **BlitzReels** | 💰 | 🤖 | — | OAuth MCP video editing platform (~265 tools for clips, captions, timeline, export). |
| **Video Jungle MCP** | ❔ | 🤖 | — | MCP server for footage search and analysis. |

## Code-driven motion graphics

| Tool | Cost / Source | MCP | Tested | Description |
|---|---|---|---|---|
| **⭐ Remotion** | 🆓 ⚠️ | — | ✅ | React-components-to-video framework; what the promo was built with. Free for individuals and companies ≤3 people (unlimited commercial use); paid company licence above that. Source-available, not open source. |
| **⭐ HyperFrames (HeyGen)** | 🆓 🔓 | — | — | Open-source (Apache 2.0) HTML/CSS/GSAP-to-video framework built for AI agents. |
| **⭐ Manim** | 🆓 🔓 | — | — | MIT Python engine for math and technical explainer animations. |
| **Motion Canvas** | 🆓 🔓 | — | — | MIT TypeScript library and editor for explanatory vector animation. |
| **Revideo** | 🆓 🔓 | — | — | MIT programmatic TypeScript video framework (Motion Canvas fork). |
| **MoviePy** | 🆓 🔓 | — | — | Python scripting library for video editing and composition. |
| **Editly** | 🆓 🔓 | — | — | MIT JSON-spec-on-FFmpeg video assembly. |
| **Remocn** | 🆓 🔓 | 🤖 | — | MIT component library plus MCP server on top of Remotion. |

## Classic motion design

| Tool | Cost / Source | MCP | Tested | Description |
|---|---|---|---|---|
| **⭐ Rive** | 🟡 | — | — | Interactive vector animation for web and apps. |
| **Cavalry** | 🟡 | — | — | 2D motion design tool with a free tier. |
| **Lottie / LottieFiles** | 🟡 | — | — | Play After Effects animations in code. |
| **Jitter** | 🟡 | — | — | Fast browser-based motion design. |
| **Spline** | 🟡 | — | — | Browser 3D design and animation. |
| **Canva** | 🟡 | — | — | Template-based animated social videos and graphics. |
| **Figma** | 🟡 | 🤖 | — | Design tool with animation plugins for quick motion assets; has an official MCP server. |
| **⭐ Adobe After Effects** | 💰 | — | — | Industry-standard motion graphics editor; subscription. |
| **Apple Motion** | 💰 | — | — | Mac-only motion graphics; one-time purchase. |

## Screen & app-demo recording

| Tool | Cost / Source | MCP | Tested | Description |
|---|---|---|---|---|
| **⭐ Cap** | 🆓 🔓 ⚠️ | — | — | Open-source Loom alternative for Mac/Windows/Linux; free personal use. |
| **⭐ OBS Studio** | 🆓 🔓 | — | — | Free open-source screen recorder/streamer for full scene control. |
| **⭐ Playwright** | 🆓 🔓 | 🤖 | — | Browser automation with built-in `recordVideo` for scripted UI walkthroughs; official MCP server. |
| **Recordly** | 🆓 🔓 | — | — | Screen Studio-style recorder generating zooms from cursor movement. |
| **OpenScreen** | 🆓 🔓 | — | — | Free/open-source Screen Studio alternative. |
| **ShareX** | 🆓 🔓 | — | — | Free Windows capture utility for clips and GIFs. |
| **ScreenToGif** | 🆓 🔓 | — | — | Free Windows screen/GIF recorder. |
| **Supademo** | 🟡 | — | — | 4K screen recorder, auto-zoom on clicks, captions; also interactive demos. |
| **Loom** | 🟡 | — | — | Fast async screen+webcam links; free tier 5 min/720p. |
| **Zight** | 🟡 | 🤖 | — | Free-tier screen capture (720p, 5-min clips); MCP server. |
| **⭐ Screen Studio** | 💰 | — | — | Polished Mac-only demo recorder with auto-zoom and smooth cursor. |
| **Tella** | 💰 | — | — | Windows/Mac polished demo recorder with auto-zoom; 7-day trial, no free plan. |
| **Canvid** | 💰 | — | — | Windows Screen Studio alternative with automatic zooms. |
| **CursorClip** | 💰 | — | — | Mac Screen Studio alternative; $79 one-time. |
| **FocuSee** | 💰 | — | — | Screen Studio alternative for Windows. |
| **Camtasia** | 💰 | — | — | Full recorder and editor with SmartFocus auto-zoom; subscription. |
| **Supercut** | 💰 | 🤖 | — | Mac/Windows recorder with MCP so agents can read recordings. |

## Interactive product demos

| Tool | Cost / Source | MCP | Tested | Description |
|---|---|---|---|---|
| **Arcade** | 🟡 | — | — | Interactive product tours and demos. |
| **⭐ Storylane** | 💰 | — | — | Interactive product-demo builder. |
| **Navattic** | 💰 | — | — | Interactive click-through demo builder. |
| **Reprise** | 💰 | — | — | Interactive product demo builder. |
| **Walnut** | 💰 | — | — | Interactive demo and sales/product tour platform. |
| **Demostack** | 💰 | — | — | Interactive product demo platform. |

## Terminal recording

| Tool | Cost / Source | MCP | Tested | Description |
|---|---|---|---|---|
| **⭐ Charm VHS** | 🆓 🔓 | — | — | Scriptable terminal-to-GIF/MP4 recorder (ideal for CLI demos). |
| **asciinema + agg** | 🆓 🔓 | — | — | Record terminal sessions and convert to GIF/video. |
