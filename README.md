Tizimni xavfsiz va barqaror ishlatish uchun zarur bo'lgan konfiguratsiya va kod namunalari:

1. Muhit fayli ruxsatlarini sozlash (.env)

Maxfiy ma'lumotlar saqlanadigan .env fayliga faqat fayl egasi o'qish va yozish huquqiga ega bo'lishi uchun Terminalda quyidagi buyruq bajariladi:

Bash
chmod 600 .env
2. Telethon kodi (SIGTERM signalini ushlash)

Python dasturida Linux tomonidan yuboriladigan SIGTERM signalini to'g'ri ushlab olish va resurslarni xavfsiz yopish:

Python
import os
import signal
import asyncio
from telethon import TelegramClient, events
from telethon.sessions import StringSession
from telethon.errors import FloodWaitError, PeerFloodError

API_ID = int(os.getenv("API_ID", 0))
API_HASH = os.getenv("API_HASH", "")
SESSION_STRING = os.getenv("SESSION_STRING", "")

client = TelegramClient(StringSession(SESSION_STRING), API_ID, API_HASH)

# SIGTERM signalini ushlash va mijozni xavfsiz to'xtatish
def handle_sigterm():
    print("SIGTERM signali qabul qilindi. Tizim to'xtatilmoqda...")
    asyncio.create_task(client.disconnect())

async def main():
    loop = asyncio.get_running_loop()
    loop.add_signal_handler(signal.SIGTERM, handle_sigterm)

    await client.start()
    print("Skript ishga tushdi...")
    await client.run_until_disconnected()

if __name__ == "__main__":
    try:
        asyncio.run(main())
    except (KeyboardInterrupt, SystemExit):
        print("Dastur to'xtatildi.")
3. Systemd servis fayli (/etc/systemd/system/mybot.service)

Xizmat xatolik bilan to'xtab qolganda qayta ishga tushishi uchun Restart=on-failure parametri bilan sozlanadi:

Ini, TOML
[Unit]
Description=Telethon Bot Service
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/path/to/your/app
EnvironmentFile=/path/to/your/app/.env
ExecStart=/path/to/your/app/venv/bin/python main.py
Restart=on-failure
RestartSec=5s
KillMode=mixed
TimeoutStopSec=10s

[Install]
WantedBy=multi-user.target
Sozlamalarni faollashtirish:

Bash
sudo systemctl daemon-reload
sudo systemctl enable mybot.service
sudo systemctl start mybot.service
