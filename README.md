# Skills Tutorial

A collection of skills for AI coding assistants like Claude Code, teaching them how to use various CLI tools and workflows.

## 📁 Repository Structure

```
skills-tutorial/
├── .github/          # GitHub configuration
├── skills/           # Skills directory
│   ├── skill-creator # Utility for creating new skills
│   └── video-editing/
│       └── SKILL.md  # Video editing skill using video-cli
└── README.md         # This file
```

## 🎯 What are Skills?

Skills are structured documentation files that teach AI coding assistants how to use specific tools, frameworks, or workflows. Each skill is a `SKILL.md` file containing:

- **YAML frontmatter**: Name and description
- **When to use**: Scenarios where the skill applies
- **Instructions**: Step-by-step guidance
- **Examples**: Practical usage examples
- **Tips & Best Practices**: Common patterns and troubleshooting

## 📚 Available Skills

### Video Editing (`skills/video-editing`)

Teaches how to use the `video-cli` command-line tool for quick video editing operations.

**Capabilities:**

- Convert videos to GIFs
- Trim, resize, and crop videos
- Change video playback speed
- Extract frames from videos
- Tile multiple videos together
- Convert image sequences to videos
- Video format conversions

**Installation:** `uv tool install video-cli`

**Repository:** [wkentaro/video-cli](https://github.com/wkentaro/video-cli)

[View Full Documentation →](skills/video-editing/SKILL.md)

## 🚀 How to Use Skills

### For AI Assistants

When a user requests functionality covered by a skill:

1. Read the relevant `SKILL.md` file
2. Follow the instructions provided
3. Check for tool installation
4. Execute commands as documented
5. Handle errors using the troubleshooting guide

### For Developers

To use these skills with your AI coding assistant:

1. Clone this repository
2. Reference skills using the `@skills/` prefix (if supported)
3. Or manually provide the skill content to your AI assistant

## ✨ Creating New Skills

Use the `skills/skill-creator` utility or follow this template:

```markdown
---
name: skill-name
description: Brief description of what this skill does
---

# Skill Name

Brief introduction to the skill.

## When to use

Describe scenarios where this skill should be used.

## Installation

Installation instructions if applicable.

## Instructions

1. Step-by-step instructions
2. Include code examples
3. Cover common use cases

## Tips

- Best practices
- Common pitfalls to avoid
- Performance considerations

## Error Handling

Common errors and how to resolve them.
```

## 🤝 Contributing

Contributions are welcome! To add a new skill:

1. Fork this repository
2. Create a new directory under `skills/`
3. Add your `SKILL.md` file following the template
4. Update this README with your skill information
5. Submit a pull request

## 📝 License

This repository is open source and available for educational purposes.

## 🔗 Resources

- [video-cli GitHub Repository](https://github.com/wkentaro/video-cli)
- [uv - Python Package Installer](https://github.com/astral-sh/uv)

---

**Note:** This is a tutorial repository for teaching AI assistants how to use various CLI tools through structured skill documentation.
