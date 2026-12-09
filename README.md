# GCAT Agent Skills

Reusable, well-documented skills for DeepSeek Harness agents working on GCAT projects.

## 📚 Available Skills

### API Integration & Planning
- **[api-research-and-planning](./skills/api-research-and-planning/)** - Comprehensive workflow for researching, analyzing, and planning API integrations

### Research & Web Search
- **[omniroute-search](./skills/omniroute-search/)** - Live web search through the GCAT OmniRoute API (`POST https://api.gcat.ir/v1/search`), with citable sources and a key read from `OMNIROUTE_API_KEY`

## 🚀 Quick Start

Each skill is organized in its own directory with:
- `SKILL.md` - Complete skill definition
- `examples/` - Real-world examples
- `checklist.md` - Implementation checklist

## 📖 How to Use

### For Agents (DeepSeek Harness)
Reference the skill in your prompt:
```
"Use the api-research-and-planning skill to integrate [API_NAME]"
```

### For Team Members
1. Browse the `skills/` directory
2. Read the `SKILL.md` file
3. Follow the documented workflow
4. Check `examples/` for reference implementations

## 🛠️ Contributing New Skills

1. Create a new directory in `skills/`
2. Follow the template structure:
   ```
   skills/my-skill/
   ├── SKILL.md           (main documentation)
   ├── checklist.md       (step-by-step guide)
   ├── examples/
   │   └── example-1.md   (real usage)
   └── templates/         (boilerplate files)
   ```
3. Submit a PR for review
4. Skills are reviewed by GCAT leadership before merge

## 📋 Skill Template

See `templates/SKILL-TEMPLATE.md` for the standard structure.

---

**Last Updated:** 2026-12-09  
**Maintainers:** G-CAT-Devs Team
