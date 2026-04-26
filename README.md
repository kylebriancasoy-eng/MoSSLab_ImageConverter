# MoSSLab Image Converter

Windows-ready Image Converter module for the **Administrative Tool Launcher**, developed by **Motiong Schools Systems Lab (MoSSLab)**.

## Overview

This repository contains the packaged **Image Converter** module intended for integration with the **Administrative Tool Launcher**. The module is designed for batch image conversion workflows with support for history logging, reproduction tools, responsive family-theme UI, Help and Terms workflows, and launcher-ready deployment.

## Main Features

- Batch image conversion
- History logging per batch
- Batch reproduction support
- Validation for invalid conversions
- Responsive UI from half-window up to full or maximized mode
- Settings board for workflow preferences
- Help board with guided module instructions
- Terms & Conditions first-launch agreement
- Windows-ready packaged build for launcher integration

## Package Type

This repository is intended to store the **Windows packaged module build**.

Current package structure typically includes:

- `ImageConverter.exe`
- `_internal/`

These files must stay together in the same extracted folder for the module to run correctly.

## Runtime Requirement

This packaged build is intended to run **without requiring Python to be installed** on the target computer.

## How to Use

1. Download or clone the repository contents.
2. Keep `ImageConverter.exe` and the `_internal` folder together.
3. Launch `ImageConverter.exe`.
4. For launcher integration, point the Administrative Tool Launcher to this module package or release source as required by the launcher workflow.

## Important Notes

- Do not move the `.exe` away from the `_internal` folder.
- Do not delete files inside `_internal`.
- This repository is for module distribution and launcher integration.
- Some releases may also include documentation, assets, configuration files, and update notes.

## Versioning

This module uses semantic versioning in the format:

`v0.0.0`

Current development remains in the **Alpha stage**.

## Developer

**Motiong Schools Systems Lab (MoSSLab)**

## Intended Use

This module is intended for lawful and authorized productivity use, especially for school, office, administrative, documentation, and related image conversion workflows.

## Integration Note

This repository is prepared primarily for use with the **Administrative Tool Launcher**. Future updates may continue refining compatibility, packaging, deployment structure, and module-update workflows.
