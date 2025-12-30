# Gitoscope

**Gitoscope** is a lightweight CLI tool that scans multiple Git repositories grouped by organizations or profiles, and reports their status in a structured, color-coded table.

It's built for developers who manage a large set of projects and need quick insights into what needs syncing, committing, or pushing.

## 🚀 Features

* 📁 Profile-based and subprofile-based Git repo management (`~/Workspaces/work/inc1/org1/...`)
* 🔎 Detects repository status: `clean`, `dirty`, `ahead`, `behind`, `diverged`, `not_init`
* 🎯 Filter results by status (`--filter dirty`)
* 📊 Summary report of global states
* ⚙️ Configurable via a `~/.config/gitoscope/config.json` file
* 🧪 Validates configuration before running
* 📐 Aligned column output with colored statuses

## 🛠️ Usage

```bash
./gitoscope.sh <ORG> [--profile <name>] [--subprofile <name>] [--filter <status>]
```

### Examples

* List status for all repos in `org1` under profile `personal`:

```bash
./gitoscope.sh org1 --profile personal
```

* Scan `org2` inside `work/inc1` and only show `dirty` repos:

```bash
./gitoscope.sh org2 --profile work --subprofile inc1 --filter dirty
```

## ⚙️ Configuration

📂 Directory Structure Example

```text
Workspaces/
├── personal
│   ├── org1
│   └── org2
└── work
    ├── inc1
    │   ├── org1
    │   └── org2
    └── inc2
        ├── org1
        └── org2
```

Create a JSON file at `~/.config/gitoscope/config.json`:

```json
{
  "personal": {
    "BASE_PATH": "~/Workspaces/personal",
    "ORG_EXCLUDE_REGEX": "^others$"
  },
  "work": {
    "BASE_PATH": "~/Workspaces/work",
    "ORG_EXCLUDE_REGEX": "^misc$",
    "subprofiles": {
      "inc1": {
        "ORG_EXCLUDE_REGEX": "^archive$"
      },
      "inc2": {}
    }
  }
}
```

## ✅ Output Example

```text
Repository         | Status
==================|=======
my-repo-1          | clean
my-repo-2          | dirty
my-repo-3          | ahead

Summary:
  diverged   : 0
  ahead      : 1
  behind     : 0
  dirty      : 1
  not_init   : 0
  clean      : 1
  total      : 3
```
