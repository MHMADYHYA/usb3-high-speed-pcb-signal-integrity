# USB 3.0 High-Speed PCB Signal Integrity Design

## Overview

High-speed PCB design study for a USB 3.0 SuperSpeed differential channel operating at 5 Gbps, including impedance, vias, S-parameters, TDR, and eye-diagram validation.

## Technical Highlights

- 90 ohm differential-pair target.
- Via and anti-pad geometry modeling.
- CST 3D channel simulation.
- Insertion-loss and return-loss evaluation.
- TDR and eye-diagram review.

## Tech Stack

PCB Design, Signal Integrity, USB 3.0, CST Studio, S-parameters, TDR

## Results

- Simulated line impedance about 89.995 ohm.
- Insertion loss at 2.5 GHz about -2.35 dB.
- Return loss at 2.5 GHz about -34.01 dB.
- TDR mostly around 89.9 to 91.4 ohm, with a small via-region dip near 88.5 ohm.
- Eye remained open against the project mask.

## How to Run or Review

- Review CST-derived screenshots in `assets/images`.
- Use the README and summary for the public design narrative.

## Repository Notes

- This repository is prepared as a clean public GitHub portfolio version.
- Original course reports that contain student IDs or private details are not committed.
- The committed material focuses on source code, safe visuals, result screenshots, and a technical summary.


## Visuals

![usb3_original_3d_channel_overview](assets/images/usb3_original_3d_channel_overview.png)

![usb3_original_3d_via_channel](assets/images/usb3_original_3d_via_channel.png)

![usb3_original_3d_via_only](assets/images/usb3_original_3d_via_only.png)

![usb3_original_anti_pad_top_view](assets/images/usb3_original_anti_pad_top_view.png)

![usb3_original_channel_layout_overview](assets/images/usb3_original_channel_layout_overview.png)

![usb3_original_eye_diagram](assets/images/usb3_original_eye_diagram.png)

## Full Project Package

This repository now includes the complete public project package:

- `docs/full_report_redacted.md` - full technical report text with private identifiers removed.
- `assets/full_report_media/` or `assets/full_report_pages/` - report figures/pages where available.
- Project source/configuration folders where the original project included runnable code or design files.

Original raw report archives are not committed because they can contain private student metadata in covers, headers, or document properties.

## Public File Coverage

See `docs/public_file_coverage.md` for the complete list of public-safe project files included and the raw/private material intentionally excluded.
