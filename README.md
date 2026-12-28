# Faceless YouTube Creator

An open-source AI skill for planning and producing original faceless YouTube videos and Shorts—from niche research and ideas to scripts, scene plans, visual prompts, thumbnails, and publishing assets.

**Free to use.** Designed to work with AI assistants and agent workflows that support the Agent Skills format.

## What it can do

- Research channel niches, audiences, and video opportunities
- Generate differentiated video ideas and viewer-focused hooks
- Write natural long-form scripts and Shorts
- Build scene-by-scene storyboards and image/video prompts
- Create voiceover direction, sound cues, and editing notes
- Develop accurate title and thumbnail concepts
- Prepare descriptions, chapters, hashtags, and publishing plans
- Repurpose long-form videos into vertical Shorts
- Review content for originality, factual accuracy, and production readiness

## Install

This repository follows the Agent Skills format. For tools that support skills, install or add this repository using that tool's documented skill-installation workflow.

For a manual setup, download or clone the repository and make `SKILL.md` available to your assistant as a skill/instruction file:

```bash
git clone https://github.com/ryannamdar/faceless-youtube-creator.git
```

Installation commands differ between clients. Follow the current documentation for your AI tool rather than assuming one command works everywhere.

## Quick start prompts

Try asking your assistant:

- "Suggest 10 original video ideas for a faceless channel about practical science."
- "Create a 7-minute documentary-style script about how deep-sea cables work. Verify factual claims and cite sources."
- "Turn this script into a scene-by-scene production plan with image prompts for 16:9."
- "Create a complete YouTube Shorts package from this topic, in English, for beginners."
- "Build a realistic 4-week publishing calendar for a new channel with a limited production budget."

## Repository structure

```text
.
├── SKILL.md
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
├── examples/
│   ├── video-script.md
│   ├── image-prompts.md
│   └── youtube-seo.md
└── workflows/
    ├── long-form-video.md
    ├── youtube-shorts.md
    └── channel-strategy.md
```

## Principles

1. **Viewer value first:** solve a real problem, answer a real question, or tell a worthwhile story.
2. **Originality:** research competitors for context, never to copy their work.
3. **Accuracy:** verify claims, cite sources, and disclose uncertainty.
4. **Practical production:** deliver assets that can actually be produced.
5. **Sustainable growth:** no promises of virality, views, or income.

## Important

This skill does not guarantee views, subscribers, monetization, or earnings. You are responsible for reviewing generated content, verifying factual claims, securing rights to assets, and following current YouTube policies—including any applicable synthetic-media disclosure requirements.

## Support the project

This project is free and open source. If it is useful, voluntary support is appreciated.

- **Support email:** namdarryan49@gmail.com
- **Ethereum Mainnet:** `0x32874724cf8456aD37002a09b83f48591EDEAF31`
  - ETH and compatible tokens such as USDT (ERC-20) or USDC (ERC-20).
- **Polygon PoS:** `0x32874724cf8456aD37002a09b83f48591EDEAF31`
  - POL and compatible tokens such as USDT or USDC on Polygon.

**Network safety:** Select the exact network shown above when sending tokens. The same address format is used on Ethereum and Polygon, but they are separate networks. Sending on the wrong network can result in lost funds. Never send funds to an address copied from an unofficial source. No private keys or recovery phrases are ever requested.

## License

MIT. See [LICENSE](LICENSE).

## Automated checks

GitHub Actions checks the skill metadata, required documentation files, and relative README links on relevant pushes and pull requests.
