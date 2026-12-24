# BILRESA Light Control

![BILRESA scroll wheel controlling brightness, white temperature and RGB color](images/bilresa-light-control.png)

*Illustration of the three-channel controls; the white-temperature range shown is the tested Govee H6076 range.*

A lightweight, dependency-free Home Assistant automation blueprint for the IKEA BILRESA scroll wheel (three-channel Matter remote). Designed for daily use: dimming, warm/cool white and RGB color on one remote.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FA3omrani%2FBILRESA-Light-Control%2Fblob%2Fmain%2Fblueprints%2Fbilresa_light_control.yaml)

## Controls

| Gesture | Channel 1 | Channel 2 | Channel 3 |
| --- | --- | --- | --- |
| Clockwise | Brighter | Cooler white | Next RGB hue |
| Counterclockwise | Dimmer | Warmer white | Previous RGB hue |
| Single press | Toggle | Toggle | Toggle |
| Long press | Warm night light | Warm night light | Warm night light |

Defaults: 5% brightness, 200 K color temperature, 15° hue per wheel step, 10% night light. Rapid rotation uses the event's step count, capped at eight. Color changes preserve brightness; rotating while off is ignored. White temperature is limited to the light's advertised range (fallback 2700–6500 K). Switching from RGB to white uses 4000 K as the baseline, before applying the step.

## Requirements

- Home Assistant 2024.10 or later (minimum syntax requirement; tested workflow on a newer HA installation).
- IKEA BILRESA scroll wheel paired with Home Assistant's Matter integration.
- Nine event entities on the same remote, reporting `multi_press_1`, `multi_press_N` for rotation, and `long_press` if supported.
- One light entity supporting brightness, color temperature and RGB/HS color.

The original fixed-entity automation was physically tested with a Govee H6076. This portable blueprint is based on that implementation; the blueprint itself has been statically checked, not yet imported and physically tested across installations. It is not affiliated with IKEA, Govee or Home Assistant.

## Installation

1. Pair the remote and light; check that each is available in Home Assistant.
2. Open **Settings → Automations & scenes → Blueprints → Import blueprint** and use the import button above (or paste the URL of the YAML file).
3. Create an automation from the blueprint. Select the light and the nine **event** entities, all from the same remote; map buttons 1–9 in order. If the event names differ, rotate and press in each channel while watching the device's activity log to identify them.
4. Save, enable, and test the controls. Avoid running two automations targeting the same gestures on the same remote.
5. Adjust step sizes to preference. No HACS or add-ons are required.

## Troubleshooting

- If the remote does not respond, check that event timestamps and event types update in Developer Tools → States.
- If the direction is reversed, swap the corresponding two rotation entities.
- If changing temperature does not work, verify that the light exposes `color_temp` in `supported_color_modes`.
- Long press requires the remote integration to report `long_press`. If it does not, that gesture will do nothing.
- RGB and white temperature are separate light modes. Changing one switches modes; this is not independent color-temperature tinting of RGB.

## Deutsch

Ein schlanker Home-Assistant-Blueprint für das IKEA BILRESA Scrollrad über Matter.

| Bedienung | Kanal 1 | Kanal 2 | Kanal 3 |
| --- | --- | --- | --- |
| Rechts drehen | Heller | Kälteres Weiß | Nächste RGB-Farbe |
| Links drehen | Dunkler | Wärmeres Weiß | Vorherige RGB-Farbe |
| Kurz drücken | Ein/Aus | Ein/Aus | Ein/Aus |
| Lang drücken | Nachtlicht | Nachtlicht | Nachtlicht |

**Installation:** Blueprint importieren, eine Automation daraus erstellen, eine dimmbare RGB-/Farbtemperatur-Leuchte und die neun Event-Entitäten desselben BILRESA-Geräts auswählen. Speichern und alle Kanäle testen. Keine zusätzlichen Add-ons oder HACS erforderlich.

**Einstellungen:** Standardmäßig 5 % Helligkeit, 200 K Farbtemperatur und 15° Farbton pro Schritt; Nachtlicht 10 %. Die Helligkeit bleibt bei Farbwechseln erhalten. Beim Wechsel von RGB zu Weiß wird von 4000 K ausgehend die Farbtemperatur angepasst.

Die ursprüngliche Automation wurde mit einer Govee H6076 praktisch getestet. Der portable Blueprint ist statisch geprüft; ein separater Praxistest steht noch aus.

## License

MIT — see [LICENSE](LICENSE).
