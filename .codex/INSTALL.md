# Installing Superpowers for Codex

Enable $project_name skills in Codex via native skill discovery. Just clone and symlink.

## Prerequisites

- Git

## Installation

1. **Clone the $project_name repository:**
   ```bash
   git clone https://github.com/obra/$project_name.git ~/.codex/$project_name
   ```

2. **Create the skills symlink:**
   ```bash
   mkdir -p ~/.agents/skills
   ln -s ~/.codex/$project_name/skills ~/.agents/skills/$project_name
   ```

   **Windows (PowerShell):**
   ```powershell
   New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.agents\skills"
   cmd /c mklink /J "$env:USERPROFILE\.agents\skills\$project_name" "$env:USERPROFILE\.codex\$project_name\skills"
   ```

3. **Restart Codex** (quit and relaunch the CLI) to discover the skills.

## Migrating from old bootstrap

If you installed $project_name before native skill discovery, you need to:

1. **Update the repo:**
   ```bash
   cd ~/.codex/$project_name && git pull
   ```

2. **Create the skills symlink** (step 2 above) — this is the new discovery mechanism.

3. **Remove the old bootstrap block** from `~/.codex/AGENTS.md` — any block referencing `$project_name-codex bootstrap` is no longer needed.

4. **Restart Codex.**

## Verify

```bash
ls -la ~/.agents/skills/$project_name
```

You should see a symlink (or junction on Windows) pointing to your $project_name skills directory.

## Updating

```bash
cd ~/.codex/$project_name && git pull
```

Skills update instantly through the symlink.

## Uninstalling

```bash
rm ~/.agents/skills/$project_name
```

Optionally delete the clone: `rm -rf ~/.codex/$project_name`.
