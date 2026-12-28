<p align="center"><img src="franya_avatar.png" width="220" alt="Franya"></p>

<p align="center"><a href="README.md">Українська</a> · <b>English</b></p>

# Franya: a sarcastic Ukrainian voice pack for robot vacuums

She cleans, sighs theatrically, chuckles and comments on your lifestyle. A low female voice, 198 phrases **in Ukrainian**, no swearing, plenty of attitude.

> "Franya is off to clean. You just lie there. That couch won't dent itself."
>
> "Water tank removed. You undress me and then you don't even call."
>
> "Artificial intelligence enabled. I never did find the natural kind in this house."

**[Listen to a sample](franya_demo.ogg)** · [All phrases (Ukrainian)](frazy.txt) · [Download the pack](franya.tar.gz)

## Supported models

Made for the **Xiaomi Robot Vacuum S10+** (`dreame.vacuum.r2211o`).

The format is the same as in other `dreame.vacuum.*` voice packs, so it may work on those models too, but this has not been tested. It does not fit `roborock.*`, `xiaomi.vacuum.*` or `ijai.*` models.

## Pack details

| Field | Value |
|---|---|
| URL | `https://raw.githubusercontent.com/mobile-part/franya-voice/main/franya.tar.gz` |
| Language code | `UK` |
| MD5 | `06a5aecb29d35633fedb689db010cf49` |
| Size | `12035976` |

## Installation

Put the vacuum on its dock and make sure it is connected to Wi-Fi. You only need **one** of these methods.

### Method 1. Home Assistant, Dreame Vacuum integration

1. Install [Dreame Vacuum](https://github.com/Tasshack/dreame-vacuum) through HACS and add your vacuum.
2. Open **Developer tools → Actions** and switch to **YAML mode**.
3. Paste this, replacing `vacuum.your_robot` with your own entity:

```yaml
action: dreame_vacuum.vacuum_install_voice_pack
target:
  entity_id: vacuum.your_robot
data:
  lang_id: UK
  url: https://raw.githubusercontent.com/mobile-part/franya-voice/main/franya.tar.gz
  md5: 06a5aecb29d35633fedb689db010cf49
  size: 12035976
```

4. Click **Perform action**.

### Method 2. Home Assistant, Xiaomi Miot integration

Same place, different code:

```yaml
action: xiaomi_miot.set_miot_property
data:
  entity_id: vacuum.your_robot
  siid: 7
  piid: 4
  value: '{"id":"UK","url":"https://raw.githubusercontent.com/mobile-part/franya-voice/main/franya.tar.gz","md5":"06a5aecb29d35633fedb689db010cf49","size":12035976}'
```

### Method 3. A computer, no Home Assistant

You need [Python](https://www.python.org/downloads/), the vacuum's IP address and its token. You can get the token with [Xiaomi Cloud Tokens Extractor](https://github.com/PiotrMachowski/Xiaomi-cloud-tokens-extractor).

1. Download [install.py](install.py).
2. In a terminal, in the folder with the file, run:

```
pip install python-miio
python install.py
```

3. The script's messages are in Ukrainian. It asks for two things: first the IP address, then the token (hidden while you type). It then sends the command and prints the vacuum's reply.

**Keep the token private:** anyone on your network who has it can control the vacuum.

### Method 4. Valetudo

Open the vacuum's web interface: **Robot Settings → Misc Settings → Voice packs**. Enter the URL, language code, MD5 (the Hash field) and size from the table above, then click **Set Voice Pack**.

## Check that it works

Wait a few minutes and start a cleaning. You should hear "Франя йде прибирати…"

## Troubleshooting

- **Still the old voice.** Wait a few more minutes, put the vacuum on its dock and repeat the installation.
- **No sound.** Check the volume in the Xiaomi Home app.
- **The pack does not download.** The MD5 and size must match the table exactly.

## Restoring the stock voice

Choose any voice language in the Xiaomi Home app.

## Please note

- This is an unofficial project, not affiliated with Xiaomi or Dreame. Install at your own risk.
- The voice is AI-generated (Gemini).
- The author wrote the phrases about himself. If you are not an electronics technician who also fixes cars, just feel sorry for him.
