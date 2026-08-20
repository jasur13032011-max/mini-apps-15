Barcha 6 ta talabni (xavfsiz autentifikatsiya, 2+ event handler, tarixiy kontekst, media ishlov, tezlik nazorati, xavfsiz konfiguratsiya) to'liq qamrab olgan va tayyor loyiha tuzilishi:

1. Muhit fayli (.env)

Code snippet
API_ID=1234567
API_HASH=your_api_hash_here
SESSION_STRING=your_string_session_here
ADMIN_ID=123456789
Ishga tushirishdan oldin terminalda: chmod 600 .env

2. Asosiy kod (main.py)

Python
import os
import time
import signal
import asyncio
import logging
from dotenv import load_dotenv
from telethon import TelegramClient, events
from telethon.sessions import StringSession
from telethon.errors import FloodWaitError, PeerFloodError

load_dotenv()

# 1. XAVFSIZ KONFIGURATSIYA VA AUTENTIFIKATSIYA
API_ID = int(os.getenv("API_ID", 0))
API_HASH = os.getenv("API_HASH", "")
SESSION_STRING = os.getenv("SESSION_STRING", "")
ADMIN_ID = int(os.getenv("ADMIN_ID", 0))

logging.basicConfig(level=logging.INFO)
client = TelegramClient(StringSession(SESSION_STRING), API_ID, API_HASH)

# TEZLIK NAZORATI (Rate Limiting)
last_action_time = 0.0
RATE_LIMIT_DELAY = 2.0  # Har bir amal orasida kamida 2 soniya kutiladi

def apply_rate_limit():
    global last_action_time
    now = time.time()
    elapsed = now - last_action_time
    if elapsed < RATE_LIMIT_DELAY:
        time.sleep(RATE_LIMIT_DELAY - elapsed)
    last_action_time = time.time()

# 2. EVENT HANDLER 1: Kelayotgan xabarlarni kuzatish va Media ishlov
@client.on(events.NewMessage(incoming=True))
async def handle_new_message(event):
    try:
        # Media faylni yuklab olish va qayta ishlash
        if event.media:
            apply_rate_limit()
            os.makedirs("downloads", exist_ok=True)
            path = await event.download_media(file="downloads/")
            logging.info(f"Media yuklab olindi: {path}")

        if "statistika" in event.raw_text.lower():
            await event.reply("Tizim barqaror ishlamoqda.")

    except PeerFloodError:
        logging.error("PeerFloodError: Akkountga cheklov qo'yilgan.")
    except FloodWaitError as e:
        logging.warning(f"FloodWaitError: {e.seconds} soniya kutilmoqda.")
        await asyncio.sleep(e.seconds)
    except Exception as e:
        logging.error(f"Xatolik: {e}")

# 3. EVENT HANDLER 2: Tarixiy kontekst (xabar tahrirlanganda oldingi ma'lumotni tahlil qilish)
@client.on(events.MessageEdited())
async def handle_edited_message(event):
    try:
        # Tarixiy kontekstni olish (oxirgi 5 ta xabarni tekshirish)
        async for msg in client.iter_messages(event.chat_id, limit=5):
            if msg.id == event.id:
                logging.info(f"Tahrirlangan xabar konteksti topildi ID: {msg.id}")
                break
    except Exception as e:
        logging.error(f"Tahrirni qayta ishlashda xato: {e}")

# SIGTERM signalini to'g'ri ushlash
def handle_sigterm():
    logging.info("SIGTERM signali qabul qilindi. Mijoz o'chirilmoqda...")
    asyncio.create_task(client.disconnect())

async def main():
    loop = asyncio.get_running_loop()
    loop.add_signal_handler(signal.SIGTERM, handle_sigterm)

    await client.start()
    logging.info("Telethon mijoz muvaffaqiyatli ishga tushdi.")
    await client.run_until_disconnected()

if __name__ == "__main__":
    try:
        asyncio.run(main())
    except (KeyboardInterrupt, SystemExit):
        logging.info("Dastur to'xtatildi.")
3. Hujjatlashtirish (README.md)

Markdown
# Telethon Production Worker

Ushbu loyiha Telegram platformasida xavfsiz va barqaror avtomatlashtirishni ta'minlaydi.

## Xususiyatlari
- **Xavfsiz autentifikatsiya**: `StringSession` va `.env` muhit o'zgaruvchilari orqali xavfsizlik ta'minlangan.
- **Event Handlerlar**: Yangi xabarlar va tahrirlangan xabarlar uchun alohida 2 ta handler.
- **Tarixiy kontekst**: `iter_messages` orqali muloqot tarixini tahlil qilish.
- **Media ishlov**: Kelayotgan fayllarni avtomatik yuklab olish.
- **Tezlik nazorati**: `FloodWaitError` va so'rovlar orasidagi intervalni nazorat qilish.
- **Xavfsiz konfiguratsiya**: Systemd va SIGTERM signallarini to'g'ri ushlash.

## Sozlash va Ishga tushirish
1. Bog'liqliklarni o'rnating: `pip install telethon python-dotenv`
2. `.env` faylini yarating va kirish huquqini cheklang: `chmod 600 .env`
3. Dasturni ishga tushiring: `python main.py`
