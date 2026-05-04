# asmarthub-onecli-skills

Cursor agent skills for replaying **Home Assistant** and **Amazon Bedrock** integrations on [onecli/onecli](https://github.com/onecli/onecli).

## Layout

This repository mirrors the `.cursor` subtree used in a OneCLI checkout:

```text
.cursor/skills/asmarthub/
├── README.md
├── home-assistant-onecli/
└── bedrock-onecli/
```

## Use in a project

From your OneCLI (or fork) repo root:

```bash
# Option A — copy only Asmarthub skills (keeps other .cursor content)
mkdir -p .cursor/skills
cp -R /path/to/asmarthub-onecli-skills/.cursor/skills/asmarthub .cursor/skills/

# Option B — merge entire .cursor from this repo (overwrites same paths)
cp -R /path/to/asmarthub-onecli-skills/.cursor/* .cursor/
```

Then open [`.cursor/skills/asmarthub/README.md`](.cursor/skills/asmarthub/README.md) for the **replay on a clean upstream** checklist.

## License

Match the license of the OneCLI project you apply these skills to, unless you choose a separate license for this repository.
