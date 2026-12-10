# FileHero

**Created by [Ολυμπία Πατσούρα (Olympia Patsoura)](https://github.com/olympiapatsoura)**

IEEE Student Branch University of Ioannina | Arta × Epirus XR Center  
SOLO Foundations — SP-09 · Completed 2026

## Overview

FileHero is a lightweight Python tool that automatically organizes files into folders based on their extensions. It includes a test-file generator so users can try it without using personal files.

## Features

- Automatic sorting of documents, images and spreadsheets.
- Duplicate filename handling to avoid overwriting existing files.
- Timestamped activity logs and CSV reports.
- Test-file generation for a controlled test environment.

## Getting started

Requires Python 3; no external packages are required.

From the repository root:

```bash
python file_generator.py
python filehero.py
```

**Important:** The main script moves files when dry-run mode is disabled. Start with the generated test files, not personal or production files. The target directory is configured in the script.

## Source and documentation

- [Main script](filehero.py)
- [Test-file generator](file_generator.py)
- [Original project documentation](docs/original-readme.md)

## Credits

**Project author and developer:** Olympia Patsoura (Ολυμπία Πατσούρα) — [@olympiapatsoura](https://github.com/olympiapatsoura).

Developed as part of the IEEE Student Branch UOI | Arta × Epirus XR Center project program. The delivery was imported into this repository by the program administrators; Git commit authorship reflects that import, not authorship of the project.

## Publication

This is the public source snapshot published with the creator's consent. The private development history is not included. No open-source license is asserted.
