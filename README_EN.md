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

## Installing from a computer (Windows)

✅ The pack itself works on the Xiaomi Robot Vacuum S10+ (firmware 4.3.9_1406), and this method was used on it to install [The Pirate Crew](https://github.com/mobile-part/piraty-voice).

The computer downloads the pack and hands it to the vacuum over your home network. There is nothing to install, and it takes a few minutes.

### 1. Find the vacuum's IP and token

1. Download [token_extractor.exe](token_extractor.exe) and run it. This is [Xiaomi Cloud Tokens Extractor](https://github.com/PiotrMachowski/Xiaomi-cloud-tokens-extractor) by Piotr Machowski; the latest version is always [on the author's page](https://github.com/PiotrMachowski/Xiaomi-cloud-tokens-extractor/releases/latest).
2. Choose `q` (QR code login) and scan the code with the phone that has Xiaomi Home. Or choose `p` to log in with a password.
3. Enter your region's server, usually `de` for Europe.
4. Find the vacuum (`dreame.vacuum...`) in the list and copy its **IP** and **TOKEN**.

**Keep the token private:** anyone on your network who has it can control the vacuum.

### 2. Prepare the vacuum

Restart it, put it on the dock and wait until it is back online.

### 3. Install the voice

1. Start → type `PowerShell` → right-click → **Run as administrator**. This lets the vacuum through the firewall; access is closed again afterwards.
2. Paste this and press Enter:

```powershell
irm https://raw.githubusercontent.com/mobile-part/franya-voice/main/golos.ps1 | iex
```

3. Enter the IP and the token. If the connection drops, the script retries by itself.
4. Wait for the green **"Done!"** and start a cleaning. You should hear "Франя йде прибирати…"

## Other methods

⚠️ We have not verified these. The vacuum downloads the pack straight from GitHub, and in our S10+ tests that was slow and kept breaking off.

| Field | Value |
|---|---|
| URL | `https://raw.githubusercontent.com/mobile-part/franya-voice/main/franya.tar.gz` |
| Language code | `FR` |
| MD5 | `06a5aecb29d35633fedb689db010cf49` |
| Size | `12035976` |

**Home Assistant** with the [Dreame Vacuum](https://github.com/Tasshack/dreame-vacuum) integration: Developer tools → Actions → YAML mode:

```yaml
action: dreame_vacuum.vacuum_install_voice_pack
target:
  entity_id: vacuum.your_robot
data:
  lang_id: FR
  url: https://raw.githubusercontent.com/mobile-part/franya-voice/main/franya.tar.gz
  md5: 06a5aecb29d35633fedb689db010cf49
  size: 12035976
```

**Valetudo:** Robot Settings → Misc Settings → Voice packs, with the values from the table.

## Troubleshooting

- **"Not installed".** Restart the vacuum and try again.
- **"No reply from the vacuum".** Check the IP and token. The IP may have changed after the restart.
- **"The vacuum could not reach this computer".** Both must be on the same home network, not a guest one. Turn off any VPN.
- **No sound.** Check the volume in Xiaomi Home.

## Restoring the stock voice

Choose any voice language in the Xiaomi Home app.

## Please note

- This is an unofficial project, not affiliated with Xiaomi or Dreame. Install at your own risk.
- The voice is AI-generated (Gemini).
- The author wrote the phrases about himself. If you are not an electronics technician who also fixes cars, just feel sorry for him.
