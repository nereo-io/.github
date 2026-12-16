<p align="center">
  <a href="https://www.nereo.io/?utm_source=github&amp;utm_medium=banner&amp;utm_campaign=org_profile">
    <img src="./assets/nereo-org-banner.webp" alt="Nereo AI — Create Images, Video &amp; Audio in Browser or Any AI Agent" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://www.nereo.io/?utm_source=github&utm_medium=readme&utm_campaign=org_profile"><img alt="Launch Nereo Studio" src="https://img.shields.io/badge/Launch_Nereo_Studio-111111?style=for-the-badge&logo=sparkles&logoColor=white"></a>
  <a href="https://www.nereo.io/plugin?utm_source=github&utm_medium=readme&utm_campaign=org_profile"><img alt="Nereo MCP & Plugin" src="https://img.shields.io/badge/Nereo_MCP_%26_Plugin-4F46E5?style=for-the-badge"></a>
  <a href="https://api.nereo.io/?utm_source=github&utm_medium=readme&utm_campaign=org_profile"><img alt="Developer API" src="https://img.shields.io/badge/Nereo_API-0EA5E9?style=for-the-badge"></a>
  <a href="https://status.nereo.io/"><img alt="System Status" src="https://img.shields.io/badge/Status-Live-10B981?style=for-the-badge"></a>
</p>

<p align="center">
  <strong>Nereo AI is the creative studio, OAuth MCP server, and developer API for shipping production images, videos, and audio.</strong>
</p>

---

## Featured Models on Nereo

| Category | Models (Click to Try Online) |
| :--- | :--- |
| **Image** | [![Nano Banana 3](https://img.shields.io/badge/Nano_Banana_3-F59E0B?style=flat-square)](https://www.nereo.io/nano-banana-3?utm_source=github&utm_medium=readme&utm_campaign=org_profile) [![Midjourney V9](https://img.shields.io/badge/Midjourney_V9-0EA5E9?style=flat-square)](https://www.nereo.io/midjourney-v9?utm_source=github&utm_medium=readme&utm_campaign=org_profile) [![GPT Image 2](https://img.shields.io/badge/GPT_Image_2-111827?style=flat-square)](https://www.nereo.io/gpt-image-2?utm_source=github&utm_medium=readme&utm_campaign=org_profile) [![FLUX 3](https://img.shields.io/badge/FLUX_3-6366F1?style=flat-square)](https://www.nereo.io/flux-3?utm_source=github&utm_medium=readme&utm_campaign=org_profile) [![Seedream 5.5](https://img.shields.io/badge/Seedream_5.5-10B981?style=flat-square)](https://www.nereo.io/seedream-5-5?utm_source=github&utm_medium=readme&utm_campaign=org_profile) |
| **Video** | [![Seedance 2.5](https://img.shields.io/badge/Seedance_2.5-7C3AED?style=flat-square)](https://www.nereo.io/seedance-2-5?utm_source=github&utm_medium=readme&utm_campaign=org_profile) [![Kling 3.0](https://img.shields.io/badge/Kling_3.0-EC4899?style=flat-square)](https://www.nereo.io/kling-3-0?utm_source=github&utm_medium=readme&utm_campaign=org_profile) [![Veo 3.1](https://img.shields.io/badge/Veo_3.1-4285F4?style=flat-square)](https://www.nereo.io/veo-3-1?utm_source=github&utm_medium=readme&utm_campaign=org_profile) [![Image to Video](https://img.shields.io/badge/Image_to_Video-0F172A?style=flat-square)](https://www.nereo.io/image-to-video?utm_source=github&utm_medium=readme&utm_campaign=org_profile) [![Video Effects](https://img.shields.io/badge/Video_Effects-EA580C?style=flat-square)](https://www.nereo.io/video-effects?utm_source=github&utm_medium=readme&utm_campaign=org_profile) |
| **Tools & API** | [![All AI Models](https://img.shields.io/badge/All_AI_Models-334155?style=flat-square)](https://www.nereo.io/ai-models?utm_source=github&utm_medium=readme&utm_campaign=org_profile) [![AI Video MCP](https://img.shields.io/badge/AI_Video_MCP-4F46E5?style=flat-square)](https://www.nereo.io/ai-video-mcp?utm_source=github&utm_medium=readme&utm_campaign=org_profile) [![Pay-Per-Use API](https://img.shields.io/badge/api.nereo.io-0284C7?style=flat-square)](https://api.nereo.io/?utm_source=github&utm_medium=readme&utm_campaign=org_profile) |

---

## Connect Nereo MCP in 10 Seconds (OAuth — No API Key Needed)

Generate images, videos, music, speech, upscales, and assemble multi-shot videos with **0-credit Canvas rendering** straight from **Claude Code, Codex, Claude, ChatGPT, or Cursor**:

```bash
# Claude Code
claude mcp add --transport http nereo https://www.nereo.io/mcp

# Codex (Plugin + MCP + Live Skills)
codex plugin marketplace add nereo-io/marketplace --ref main
codex plugin add nereo@nereo
```

Or connect any Streamable HTTP MCP client to `https://www.nereo.io/mcp` and sign in via browser OAuth. Full setup guides: [nereo.io/plugin](https://www.nereo.io/plugin?utm_source=github&utm_medium=readme&utm_campaign=org_profile)

---

## Open-Source Repositories

| Repository | What's inside | Quick Install / Entry |
| :--- | :--- | :--- |
| [**`nereo-io/awesome-midjourney-v9-prompts`**](https://github.com/nereo-io/awesome-midjourney-v9-prompts) | 60 curated Midjourney V9 prompts, `--thinking` recipes, 6 motion GIF showcases & 3 Agent Skills (11 languages) | `npx skills add nereo-io/awesome-midjourney-v9-prompts --skill '*' -g -y` |
| [**`nereo-io/awesome-nano-banana-3-prompts`**](https://github.com/nereo-io/awesome-nano-banana-3-prompts) | 64 curated Nano Banana 3 prompts, 8K editorial, RGBA layers, Live2D showcases & 4 Agent Skills (11 languages) | `npx skills add nereo-io/awesome-nano-banana-3-prompts --skill '*' -g -y` |
| [**`nereo-io/marketplace`**](https://github.com/nereo-io/marketplace) | Official Nereo MCP & Codex plugin — images, videos, audio, upscales, voice change & 0-credit Canvas composition | `codex plugin marketplace add nereo-io/marketplace --ref main` |
| [**`nereo-io/seedance2-plugin`**](https://github.com/nereo-io/seedance2-plugin) | Seedance 2.5 & 2.0 MCP server and plugin for Claude Code, Claude, ChatGPT, Codex & Cursor | `claude mcp add --transport http seedance2 https://www.seedance2.net/mcp` |
