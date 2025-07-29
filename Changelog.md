# Changelog

All notable changes to CityMart Services are documented here.

🔖 **View all releases on GitHub:**  
https://github.com/davevancauwenberghe/CityMart-Services/releases

---

## [1.0.3] – 2025‑07‑29  
- **Help embed revamp**: categorized sections (Roblox Links, Support, Misc) and added Bot thumbnail.  
- **Global “lamp” trigger**: fires even without a bot mention (“We don’t talk about the lamp…”).  
- **Support buttons**: “Go to Support” button added to support embeds (mention & slash).  
- **Ping command public**: `/ping` now replies publicly with a fun Pong embed showing latency. 

## [1.0.2] – 2025‑07‑29  
- **Slash commands** introduced:  
  - `/keywords` → shows the help embed ephemerally  
  - `/support`  → support embed + button  
  - `/ping`     → bot latency (initially ephemeral)  

## [1.0.1] – 2025‑07‑28  
- **Docker & Fly.io**: CI/CD integration and `deploy-commands.js` for auto‑registering commands.  

## [1.0.0] – 2025‑07‑27  
- **Initial release** with mention‑based keywords:  
  - `community`, `experience`, `support`, `lorebook`  
- **Embed support** for each keyword (title, description, URL, timestamp).  
- **Deployment scaffolding**: Dockerfile, `fly.toml`, and basic Fly secrets setup.