# Facebook Background Post Skill

Runbooks for finding investment-related news, turning it into a Facebook background text post, and publishing it with supporting comments.

## What This Contains

- [`AGENTS.md`](AGENTS.md) - index for the full workflow.
- [`agents-news.md`](agents-news.md) - research and drafting workflow using sub-agents.
- [`facebook-textpost.md`](facebook-textpost.md) - Facebook posting workflow with mandatory background checks.

## Install Locally

Clone the repository into the local Codex skills folder:

```bash
mkdir -p ~/.codex/skills
git clone git@github.com:MrLudy-BxB/facebook-backgroundpost-skill.git ~/.codex/skills/facebook-backgroundpost-skill
```

If this machine uses account-specific GitHub SSH aliases, clone with the alias that has access to the repo:

```bash
git clone git@<github-ssh-alias>:MrLudy-BxB/facebook-backgroundpost-skill.git ~/.codex/skills/facebook-backgroundpost-skill
```

Then verify the files are present:

```bash
ls ~/.codex/skills/facebook-backgroundpost-skill
```

Expected files:

```text
AGENTS.md
agents-news.md
facebook-textpost.md
README.md
```

## Update An Existing Local Copy

```bash
cd ~/.codex/skills/facebook-backgroundpost-skill
git pull
```

## Use The Skill

For a full news-to-Facebook workflow:

1. Read [`AGENTS.md`](AGENTS.md).
2. Use [`agents-news.md`](agents-news.md) to find and shape the news.
3. Use [`facebook-textpost.md`](facebook-textpost.md) to publish the post and comments.

## Core Rule

Every Facebook text post should use a relevant background by default. Plain text is allowed only when the user explicitly asks for no background.

The agent must:

- Pick a relevant background.
- Match the background tone to the news topic.
- Avoid cute, meme-like, celebratory, or unrelated backgrounds for serious investment posts.
- Use the most neutral professional background when no exact match is available.
- Confirm the hook stays readable on the selected background.
- Verify the background is visible before publishing.
- Verify the background is visible after publishing.
- Retry with a shorter hook if Facebook removes the background.
- Stop and report the blocker instead of accepting a plain text post when background is required.

## SSH Notes For Multi-Account Machines

Use SSH remotes, not HTTPS, when cloning or pushing from a machine with multiple GitHub accounts.

Check the configured aliases:

```bash
cat ~/.ssh/config
ssh -T git@github-shanti
ssh -T git@github-englishnirin
ssh -T git@github-stockporto
```

If the repo remote points to the wrong account, update it from inside the local repo:

```bash
git remote -v
git remote set-url origin git@<github-ssh-alias>:MrLudy-BxB/facebook-backgroundpost-skill.git
git remote -v
```

Replace `<github-ssh-alias>` with the alias that has access to `MrLudy-BxB/facebook-backgroundpost-skill`.
