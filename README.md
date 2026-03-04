# 🔑 Secrets Detector

An **ML-powered secret detection tool** that goes beyond simple regex scanning. It uses a Random Forest classifier trained on entropy, character distribution, and variable name features to distinguish genuine secrets from false positives — catching both high-entropy secrets like API keys *and* low-entropy secrets like hardcoded passwords that pure entropy scanners miss.

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org)
[![Docker](https://img.shields.io/badge/docker-ready-2496ED)](https://hub.docker.com)
[![pre-commit](https://img.shields.io/badge/pre--commit-hook-FAB040)](https://pre-commit.com)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

---

## Why ML Over Pure Regex?

Most secrets scanners (truffleHog, detect-secrets, gitleaks) rely on regex patterns or entropy thresholds. Both approaches have well-known weaknesses:

| Approach | Misses | False Positives |
|---|---|---|
| Regex only | Novel secret formats, generic variable names | Minimal |
| Entropy only | Low-entropy secrets (`password123`, `admin`) | UUIDs, hashes, checksums, base64 images |
| **This tool** | Minimal — combines both signals + key name context | Significantly reduced |

The classifier uses 26 features extracted from every candidate value, including Shannon entropy, character set distribution, string length, known pattern matches, and — critically — the **variable name** containing the value. `password = "abc123"` scores very differently from `checksum = "abc123"` even though the values are identical.

---

## Features

- **ML classifier** — Random Forest trained on 6,000 labeled samples (secrets vs. benign high-entropy strings)
- **26-dimensional feature vector** — entropy, character ratios, key name risk score, pattern match flags
- **Git history scanning** — walks all commits and diffs, deduplicates findings across history
- **Pre-commit hook** — blocks commits containing secrets before they reach the repository
- **Three output formats** — terminal, JSON, HTML report with confidence filtering
- **Inline suppression** — annotate false positives with `# secrets-ignore`
- **Retrainable** — add your own training samples and retrain the model

---

## Quick Start

### Docker (zero dependencies)

```bash
docker build -t secrets-detector .

# Scan a project
docker run --rm -v $(pwd):/src secrets-detector scan /src

# HTML report
docker run --rm \
  -v $(pwd):/src \
  -v $(pwd)/reports:/reports \
  secrets-detector scan /src --format html --output /reports/report.html

# Scan git history
docker run --rm -v $(pwd):/src secrets-detector history /src --max-commits 200
```

### Local

```bash
git clone https://github.com/yourusername/secrets-detector
cd secrets-detector
pip install -r requirements.txt

# Scan files
python main.py scan ./myproject

# Scan git history
python main.py history ./myrepo --max-commits 500

# HTML report
python main.py scan . --format html --output report.html
```

---

## Pre-commit Hook

### Using the pre-commit framework (recommended)

Add to your project's `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/yourusername/secrets-detector
    rev: v1.0.0
    hooks:
      - id: secrets-detector
```

Then install:
```bash
pip install pre-commit
pre-commit install
```

### Manual installation

```bash
cp /path/to/secrets-detector/hooks/pre-commit .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

When a secret is detected, the commit is blocked:

```
=================================================================
🚨  SECRETS DETECTOR — COMMIT BLOCKED
=================================================================

2 potential secret(s) detected in staged files:

  [95%] api_key
        File:    config/settings.py:14
        Value:   sk-p*********************************************1vwx
        Pattern: openai_key

  [87%] database_url
        File:    .env.local:3
        Value:   post**********************************************ppdb
        Pattern: db_connection
```

---

## ML Model

### Feature Vector (26 dimensions)

| Feature | Description |
|---|---|
| `shannon_entropy` | Randomness of the value — high entropy = more likely a secret |
| `log_length` | Log-scaled string length |
| `repetition_ratio` | Unique chars / total length — low = repetitive = less likely secret |
| `longest_run_normalized` | Longest consecutive repeated char — long runs suggest non-random data |
| `hex_ratio` | Proportion of hexadecimal characters |
| `base64_ratio` | Proportion of base64-safe characters |
| `uppercase/lowercase/digit/special ratios` | Character class distribution |
| `key_name_risk` | Score based on variable name — `password` scores 1.0, `version` scores 0.0 |
| `pattern_*` (16 features) | Binary flags for each known secret format (AWS, GitHub, JWT, etc.) |

### Training Data

The model is trained on synthetically generated samples:

**Secrets (label=1):** AWS keys, GitHub PATs, JWT tokens, OpenAI keys, Slack tokens, database URLs, generic API keys, private key headers, hardcoded passwords

**Benign (label=0):** UUIDs, MD5/SHA-256 hashes, version strings, base64 image data, color hex codes, package integrity hashes, lorem ipsum text

### Retraining

```bash
# Retrain with default settings (3000 samples per class)
python main.py train

# More samples for better accuracy
python main.py train --samples 10000
```

To add your own training samples, edit `secrets_detector/trainer.py` and add generators to `SECRET_GENERATORS` or `BENIGN_GENERATORS`.

---

## Suppressing False Positives

Annotate the line with `# secrets-ignore`:

```python
TEST_API_KEY = "test-key-not-real-abc123def456"  # secrets-ignore
```

---

## CI/CD Integration

```yaml
# GitHub Actions
- name: Secrets scan
  run: |
    docker run --rm -v ${{ github.workspace }}:/src \
      secrets-detector scan /src \
      --format json \
      --output /tmp/secrets-report.json \
      --fail-on HIGH
```

Exit codes: `0` = clean, `1` = secrets found above threshold, `2` = error.

---

## Architecture

```
secrets-detector/
├── main.py                          # CLI entrypoint (scan / history / train)
├── secrets_detector/
│   ├── features.py                  # 26-dimensional feature extraction
│   ├── trainer.py                   # Dataset generation + Random Forest training
│   ├── scanner.py                   # File scanner + git history walker
│   └── formatters.py                # Terminal, JSON, HTML output
├── model/
│   └── classifier.pkl               # Trained Random Forest pipeline
├── hooks/
│   └── pre-commit                   # Git pre-commit hook script
├── tests/
│   └── sample_secrets.py            # Test file with known secrets + benign values
├── .pre-commit-hooks.yaml           # pre-commit framework definition
└── Dockerfile
```

**Key design decisions:**

- **Random Forest over deep learning** — interpretable, fast to train, no GPU required, ships as a ~1MB pickle file. Feature importances tell you exactly why something was flagged.
- **Synthetic training data** — avoids the legal and ethical issues of training on real leaked secrets from public repositories.
- **Key name as a feature** — the most impactful single feature (importance: 0.28). `checksum = "d8e8fca2..."` and `password = "d8e8fca2..."` are the same value but very different risk levels.
- **Staged content in pre-commit** — the hook scans the *staged* version of files (via `git show :<filepath>`), not the working tree, ensuring accuracy even if files have unsaved changes.

---

## License

MIT
# secrets-detector
