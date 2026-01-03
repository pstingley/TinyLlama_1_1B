# TinyLlama_1_1B

**Author:** Patrick Stingley

---

## Overview

This repository contains a utility script for rapidly turning your current local folder into a new GitHub repository. It handles initializing git, creating the repo on GitHub via the GitHub CLI, managing large files, and auto-generating a professional README using OpenAI's models. The intended audience is developers who want a streamlined, automated way to publish new code projects to GitHub with minimal manual steps.

---

## What This Does

- **Automates GitHub repo creation:** Converts a local directory into a git repo, then creates and links it to a corresponding GitHub repository using the GitHub CLI.
- **Handles large files:** Scans for files above configurable size thresholds, auto-ignores files larger than 100MB, and warns about files over 50MB.
- **Auto-generates README:** Uses OpenAI's GPT-4.1 model to create a professional `README.md` summarizing the project and its files.
- **Manages dependencies:** Checks for the `openai` package and installs it if missing.
- **Ensures GitHub CLI setup:** Verifies that `gh` is installed and authenticated.

---

## Simple Explanation

You place `create_github_repo.py` in the root of your project folder. Running the script:

1. Checks/installs the OpenAI Python package.
2. Ensures GitHub CLI is installed and you're logged in.
3. Scans your folder for big files and warns/ignores as necessary.
4. Asks you for a GitHub repository name and visibility (public/private).
5. Initializes the local git repo if needed.
6. Commits all contents and creates a new GitHub repo (or links to one if it already exists).
7. Pushes everything and generates a high-quality `README.md` for you.

---

## Usage Idea

This tool is ideal for developers who:

- Frequently start new projects and want to quickly put them on GitHub.
- Value automation and minimizing manual repo setup.
- Want an AI-generated, detailed README for their codebase.
- Need to avoid accidentally pushing large files to GitHub.

---

## File Summary

### `create_github_repo.py`
- **Main Features:**
  - Scans for large files in your directory: warns about files >= 50MB, auto-ignores files >= 100MB by updating `.gitignore`.
  - Checks/installs the OpenAI `openai` Python package for README generation.
  - Ensures the GitHub CLI (`gh`) is installed and authenticated.
  - Prompts for a repository name and whether it should be public or private.
  - Initializes a git repository, adds and commits all files, creates a main branch if needed.
  - Uses OpenAI GPT-4.1 to generate a professional `README.md` based on the project and code found.
  - Checks if the remote GitHub repository exists. If yes, links to it; if not, creates it and sets it as origin.
  - Pushes code to the `main` branch on GitHub.

---

## How to Use

1. **Ensure you have the [GitHub CLI](https://cli.github.com/) installed and authenticated.**

2. **Place `create_github_repo.py` in your project's root directory.**

3. **Open a terminal, navigate to your project folder, and run:**
   ```bash
   python create_github_repo.py
   ```
   
4. **Follow the prompts** for repository name and privacy.

5. **Wait for the script to:**
    - Scan for large files,
    - Generate a `README.md` with OpenAI,
    - Initialize git,
    - Commit and push to a new or existing GitHub repository.

---

## Dependencies

- [GitHub CLI](https://cli.github.com/) (`gh`) — required for repository creation and authentication.
- [OpenAI Python package](https://pypi.org/project/openai/) — will be checked/installed automatically if missing.

---

## Notes

- Make sure you have an OpenAI API key configured (usually via `OPENAI_API_KEY` environment variable) for the README generation to work.
- The script is tailored for use with GitHub and assumes you have permissions to create repositories under your authenticated account.
- Designed for use by the author but can be customized for other usernames or organizations by editing the default GitHub address.

---

## License

[Specify your license here, if any.]

---

## Included Files

- **create_github_repo.py:**  
  The complete automation script as described above.

---

For any questions or suggestions, please contact the author.