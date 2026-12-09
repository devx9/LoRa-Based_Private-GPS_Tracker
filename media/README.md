# Media

Put photos, screenshots and videos of the working tracker here.

```
media/
├── photos/    real photos (JPEG/PNG/JPG)
└── videos/    demo videos (MP4)
```

**Suggested file names**

| File | What it shows |
|---|---|
| `photos/01_sender_unit.jpeg` | Sender unit: ESP32, GPS module and LoRa module |
| `photos/02_receiver_unit.jpeg` | Receiver unit: ESP32-S3 and LoRa module |
| `photos/03_dotted_pcb_back_sender.jpeg` | Back side of the dotted PCB soldering for sender |
| `photos/04_dotted_pcb_back_receiver.jpeg` | Back side of the dotted PCB soldering for receiver |
| `photos/05_dashboard_map.png` | Live map dashboard in the browser |
| `photos/06_Wifi_Portal.jpg` | Take Wifi credentials |
| `videos/01_live_demo.mp4` | Live working Devise |

**Before you upload**
- Hide or crop anything personal: WiFi names and passwords, IP addresses in the browser address bar, your exact home or college location on the map (zoom out or move the marker), and API keys.
- Keep each file under 25 MB if you upload through the GitHub website.
- Compress a video on Mac: `ffmpeg -i input.mov -vcodec libx264 -crf 28 -vf scale=1280:-2 output.mp4`
