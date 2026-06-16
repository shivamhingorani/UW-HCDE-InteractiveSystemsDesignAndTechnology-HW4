# Homework 4 — Object-Oriented Slack Visualization

**Course:** HCDE 310: Interactive Systems Design and Technology  
**Institution:** University of Washington  
**Term:** Autumn 2020

---

## Overview

An introduction to object-oriented design and inheritance in Python, applied to real Slack data. The assignment is split into building blocks (class definitions) and tasks (application code that uses them), producing three standalone HTML pages that visualize the course channel's users, images, and reaction counts.

### `hw4_buildingblocks.py` — Classes and Inheritance

Three classes that parse raw Slack JSON dictionaries into Python objects:

**`User`** — Wraps a Slack user dictionary. Stores `userid`, `username`, `realname` (optional), and `avatar` (32 × 32 image URL). `__str__` returns `"Real Name @username"` when a real name is present, falling back to `"@username"`.

**`Post`** — Wraps a Slack message dictionary. Stores `timestamp`, `userid`, `reply_count`, `reply_users`, `reactions` (list), and `text`. `shortText()` returns the message text truncated to 160 characters with an ellipsis. `__str__` produces a compact summary line including author, timestamp, and reply stats.

**`FilePost(Post)`** — Subclass for messages that contain file attachments. Adds `filetype`, `thumbnail` (360 px URL, optional), and `permalink` from the first entry in `files`. `isImage()` returns `True` for `jpg`, `gif`, and `png` filetypes. Overrides `__str__` to append an `Attachment: <filetype>` line.

### `hw4_tasks.py` — Four Applied Tasks

Uses the building blocks to process `slack-users.json` and `slack-general.json` and write three HTML output files:

**Task 1 — User Directory.** Loads all users from `slack-users.json` into a `{userid: User}` dictionary, then writes `slack-avatars.html`: an HTML table displaying each user's 32 × 32 avatar next to their string representation.

**Task 2 — Image Gallery.** Loads `slack-general.json` and builds a list of `Post` and `FilePost` objects (checking for a `files` key to choose the subclass). Writes `slack-images.html`: a styled page listing only messages that have a thumbnail, with the truncated message text, filetype label, and links to the thumbnail and Slack permalink.

**Task 3 — Reaction Counts (printed).** Iterates the posts list to build a `{userid: {reaction_name: count}}` dictionary tracking reactions *received* per user. Prints each user's string representation followed by their reaction counts.

**Task 4 — Reactions HTML.** Writes `slack-avatars-reactions.html`: a table that, for each user who received at least one reaction, shows their avatar and name in a header row followed by one row per reaction with its name and count.

### HTML Output (screenshots)

| File | Contents |
|---|---|
| `slack-avatars.png` | Screenshot of the user directory page |
| `slack-images.png` | Screenshot of the image gallery page |
| `slack-reactions.png` | Screenshot of the reactions table page |

---

## Repository Structure

```
HW4/
├── README.md                     ← you are here
├── hw4-post1.json                ← test fixture: post with replies
├── hw4-post2.json                ← test fixture: post without replies
├── hw4-post3.json                ← test fixture: post with reactions
├── hw4-post4.json                ← test fixture: file attachment post
├── hw4-post5.json                ← test fixture: file attachment with thumbnail
├── hw4-post6.json                ← test fixture: image post
├── hw4-post7.json                ← test fixture: post with multiple reactions
├── hw4-post8.json                ← test fixture: post with reply_users list
├── slack-avatars.png             ← screenshot of slack-avatars.html output
├── slack-general.json            ← full course Slack #general feed
├── slack-images.png              ← screenshot of slack-images.html output
├── slack-reactions.png           ← screenshot of slack-avatars-reactions.html output
├── slack-users.json              ← Slack user directory
└── src/                          ← private submodule (source code)
```

> **A note on academic integrity:** Source code is kept private to protect the integrity of UW's HCDE 310 course. If you are a recruiter or collaborator and would like to review the code, please reach out directly.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Runtime |
| `json` (stdlib) | Parsing Slack user and channel JSON feeds |
| Classes + inheritance | `User`, `Post`, `FilePost` — encapsulating Slack data objects |
| `getattr()` | Safe access to subclass-only attributes in shared loops |
| HTML / CSS | Output format for all three visualizations |
