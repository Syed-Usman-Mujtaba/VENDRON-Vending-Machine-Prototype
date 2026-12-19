# Vendron — Smart QR-Based Vending Machine

**A cashless vending machine prototype.** The customer picks an item on the machine's keypad, a QR code appears on the built-in screen, the customer scans it and lands on the Vendron website, payment is confirmed, and a DC motor drops the packet into the pickup slot.

🌐 **Live website:** https://vendron.pythonanywhere.com/

> Air University · Department of Mechatronics Engineering · ICT (Semester 01) · Supervisor: Umer Farooq

---

## How it works

1. The customer walks up to the machine and presses **1** or **2** on the keypad to choose an item.
2. Press **A** to confirm (**D** clears the selection).
3. The 1.44" TFT screen shows a **QR code** for the selected item.
4. The customer scans the QR code with their phone. It opens the Vendron website.
5. On the website the customer selects the item and pays. Payment is **confirmed manually by the team** (sandbox/demo flow).
6. After confirmation the customer taps **Buy Now** and the DC motor turns the coil so the packet drops.
7. The customer takes the packet from the pickup slot.

An **HC-SR04 ultrasonic sensor** watches the drop area and stops the motor as soon as an object passes closer than 15 cm.

```
 Keypad ──► ESP32-S3 ──► TFT (QR code) ──► Phone scans ──► Vendron website
                │                                              │
                ├──► L298N ──► DC motor 1 / DC motor 2         ▼
                └──◄ HC-SR04 (stops motor)            Manual payment confirmation
                                                       └─► Buy Now ─► dispense
```

## Repository layout

```
vendron/
├── firmware/vendron_esp32/vendron_esp32.ino   # ESP32 Arduino sketch
├── docs/
│   ├── Vendron_Project_Proposal.pdf           # Original project proposal
│   ├── Vendron_Design_Artifact.html           # Interactive design document (open in browser)
│   ├── hardware.md                            # Wiring / pin map
│   └── bom.md                                 # Bill of materials
├── LICENSE
└── README.md
```

## Hardware

| Part | Purpose |
|------|---------|
| ESP32-S3 dev board | Main controller |
| ST7735 1.44" TFT (128×128) | Item menu and QR code |
| Membrane keypad (2 rows × 3 columns used) | Keys `1`, `2`, `A` (confirm), `D` (clear) |
| L298N motor driver | Drives both motors |
| 2 × DC gear motors | One per item (dispensing coils) |
| HC-SR04 ultrasonic sensor | Stops the motor when an item drops |
| External motor supply + 5 V supply | Power |
| Custom cabinet | Houses everything |

Full wiring is in [`https://wokwi.com/projects/483839043034695681`](https://wokwi.com/projects/483839043034695681).

## Firmware

**Arduino IDE setup**

1. Install the ESP32 board package (Espressif) and select your ESP32-S3 board.
2. Install libraries via Library Manager: **Adafruit GFX Library** and **Adafruit ST7735 and ST7789 Library**.
3. The QR generator (`qrcode.h`) is built into the ESP32 Arduino core, no install needed.
4. Open `firmware/vendron_esp32/vendron_esp32.ino`.
5. Set `ITEM1_URL` / `ITEM2_URL` to the page each QR code should open (defaults point to the live site).
6. Upload.

**Settings at the top of the sketch**

| Setting | Meaning |
|---------|---------|
| `MOTOR1_SPEED`, `MOTOR2_SPEED` | PWM speed, 0–255 |
| `ITEM1_NAME`, `ITEM2_NAME` | Names shown on the menu |
| `ITEM1_URL`, `ITEM2_URL` | Link encoded in each QR code |
| `START_MOTOR_ON_CONFIRM` | `true` = motor starts when **A** is pressed; `false` = QR code only, no motor |
| `QR_VERSION` | Raise to 6 or 7 for longer links |
| `STOP_DISTANCE_CM` | Ultrasonic stop distance (default 15 cm) |

**Keypad controls**

| Key | Selection screen | QR screen |
|-----|------------------|-----------|
| `1` / `2` | Select item | — |
| `A` | Confirm, show QR | — |
| `D` | Clear selection | Stop motors, back to menu |

## Current status

- ✅ Item selection, QR display, motor control and ultrasonic stop work on the machine.
- ✅ Website is live on PythonAnywhere.
- ⚠️ Payment is confirmed **manually** by the team. There is no automatic payment verification yet.
- ⚠️ The ESP32 does not yet talk to the server. The Wi-Fi/server constants in the sketch are reserved for that.
- 🔜 Future work: automatic Easypaisa/Raast verification, ESP32 ↔ server dispense command, transaction log and owner dashboard.

## Team

| Name | Reg. no. | Role |
|------|----------|------|
| Muhammad Touseef Ayub | 2600874 | ESP32 wiring, dispensing motors, cabinet, hardware testing |
| Arqam Javed | 2600778 | QR-accessed mobile web page and payment flow |
| Syed Usman Mujtaba | 2600760 | Server, payment verification logic, transaction logs, integration |

## Security note

Never commit real Wi-Fi passwords or API keys. The sketch ships with placeholders.

## License

MIT, see [LICENSE](LICENSE).
