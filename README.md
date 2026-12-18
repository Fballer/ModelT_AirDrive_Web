# Porta MT: AirHub — GitHub Pages Mirror

Clean public mirror of the Porta MT: AirHub browser manager and its user manuals:

- AirHub Manager: https://fballer.github.io/ModelT_AirHub_Web/airhub.html
- User Manual (Model 100/102): https://fballer.github.io/ModelT_AirHub_Web/AirHub_User_Manual.pdf
- User Manual (Model 200): https://fballer.github.io/ModelT_AirHub_Web/AirHub_Model_200_User_Manual.pdf
- Quick Start Guide Word source (Model 100/102): https://fballer.github.io/ModelT_AirHub_Web/AirHub_Model_100_102_Quick_Start_Guide.docx
- Quick Start Guide Word source (Model 200): https://fballer.github.io/ModelT_AirHub_Web/AirHub_Model_200_Quick_Start_Guide.docx
- Landing page: https://fballer.github.io/ModelT_AirHub_Web/

Official AirHub pages on PortaCoCo:

- https://www.portacoco.com/airhub.html
- Buy MT:AirHub: https://www.portacoco.com/airhub_info.html
- AirHub firmware updates: https://www.portacoco.com/airhub_ota.html

## Self-hosting download

Download **[airhub_self_hosted.zip](airhub_self_hosted.zip)** for the complete
AirHub-only package to run on your own web server or localhost. See the
`README.txt` inside the ZIP.

| File inside the ZIP | What it is |
|---|---|
| `airhub.html` | AirHub Web Bluetooth manager (including the built-in Help tab) |
| `m100-basic.js` | Model 100/200 BASIC convert helper |
| `tandy_dvi_bezel_full.png` | AirDVI CRT bezel artwork |
| `AirHub_User_Manual.pdf` | Illustrated User Manual for Model 100/102 |
| `AirHub_Model_200_User_Manual.pdf` | Illustrated User Manual for Model 200 |
| `Start-Mac-Linux.command` | Local launcher for macOS / Linux |
| `Start-Windows.bat` | Local launcher for Windows |
| `README.txt` | Package notes and official links |

The ZIP launches `airhub.html` directly; there is no manager picker page.

## Files in this repository

| File | What it is |
|---|---|
| `airhub.html` | AirHub Web Bluetooth manager |
| `AirHub_User_Manual.pdf` | Illustrated User Manual for Model 100/102 (PDF) |
| `AirHub_Model_200_User_Manual.pdf` | Illustrated User Manual for Model 200 (PDF) |
| `AirHub_Model_100_102_Quick_Start_Guide.docx` | Editable Word source for the Model 100/102 guide |
| `AirHub_Model_200_Quick_Start_Guide.docx` | Editable Word source for the Model 200 guide |
| `m100-basic.js` | Model 100/200 BASIC convert helper |
| `tandy_dvi_bezel_full.png` | AirDVI CRT bezel artwork |
| `airhub_self_hosted.zip` | Downloadable AirHub-only self-hosting package |
| `index.html` | Landing page for the AirHub mirror |

## What this repository does not host

This repository does **not** host firmware files, installers, firmware update
pages, `airhub_info.html`, or the retired AirDrive web page. Those buttons and
links on `airhub.html` are hardcoded to open the official pages and downloads
on `https://www.portacoco.com/`. That keeps old firmware builds from floating
around on third-party sites.

## Publishing

This repository is a generated mirror of the private PortaCoCo website source
repository. It is updated by running `scripts/publish_public_mirror.py` from
that private repository after a website change.
