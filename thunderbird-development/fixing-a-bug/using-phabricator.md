---
description: How to use Mozilla's Phabricator for code review.
---

# Using Phabricator for Code Review

Phabricator is Mozilla's code review tool. While Bugzilla is used for bug tracking, Phabricator handles code review for patches.

## Getting Started

### MozPhab

MozPhab is the CLI tool that bridges Git/Mercurial with Phabricator. Install it:

```bash
pip install MozPhab
```

Or via pipx:

```bash
pipx install MozPhab
```

Ensure `~/.local/bin` is in your PATH:

```bash
pipx ensurepath
```

## Workflow

### 1. Create a Commit

```bash
git add .
git commit -m "fix: implement feature X (bug 12345)"
```

### 2. Create a Differential Revision

```bash
git push --moz-phab
```

This will:
- Push your commit to a try commit
- Create a Differential Revision on Phabricator
- Return the DXXX revision number

### 3. Set Reviewers

On the Phabricator page for your differential, set reviewers:
- Select at least one reviewer from the Thunderbird team
- Add yourself as the author

### 4. Handle Review Comments

After review, address any feedback:

```bash
# Make changes
git add .
git commit --amend  # Amend the commit

# Push updated patch
git push --moz-phab
```

### 5. Land the Patch

Once reviewed and approved:

```bash
git push --moz-phab-land
```

This will commit your patch to the comm-central repository.

## Tips

- Write clear, descriptive commit messages
- Include references to the bug number in your commit message
- Respond promptly to review comments
- Use `--moz-phab-dry-run` to preview what would happen

## Resources

- [MozPhab Documentation](https://firefox-source-docs.mozilla.org/landing/landing-phabricator.html)
- [Phabricator User Guide](https://secure.phabricator.com/book/phabricator/)
- [Thunderbird Development Matrix Room](https://chat.mozilla.org/#/room/#maildev:mozilla.org)
