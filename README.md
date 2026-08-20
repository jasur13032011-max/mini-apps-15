StringSession yordamida seansni muhit o'zgaruvchisidan o'qish, event handler o'rnatish va Telegram spam xatoliklarini (FloodWaitError, PeerFloodError) to'g'ri ushlash bo'yicha to'liq kod strukturasi:

Python
import os
import asyncio
from telethon import TelegramClient, events
from telethon.sessions import StringSession
from telethon.errors import FloodWaitError, PeerFloodError

# Muhit o'zgaruvchilarini o'qish
API_ID = int(os.getenv("API_ID", 0))
API_HASH = os.getenv("API_HASH", "")
SESSION_STRING = os.getenv("SESSION_STRING", "")

# StringSession yordamida mijozni yaratish
client = TelegramClient(StringSession(SESSION_STRING), API_ID, API_HASH)

# 1. Event Handler: Kelayotgan xabarlarni tutib olish
@client.on(events.NewMessage(incoming=True))
async def message_handler(event):
    try:
        # Xabarga avto-javob berish misoli
        if event.raw_text.lower() == "salom":
            await event.reply("Valaykum assalom!")
            
    except PeerFloodError:
        print("[Xato] PeerFloodError: Akkountingiz spamblokka tushgan. Xabar yuborib bo'lmaydi.")
    except FloodWaitError as e:
        print(f"[Xato] FloodWaitError: So'rovlar ko'payib ketdi. {e.seconds} soniya kutilmoqda...")
        await asyncio.sleep(e.seconds)
    except Exception as e:
        print(f"[Boshqa xatolik]: {e}")

async def main():
    try:
        await client.start()
        print("Mijoz muvaffaqiyatli ishga tushdi va xabarlarni tinglamoqda...")
        await client.run_until_disconnected()
        
    except PeerFloodError:
        print("[Ulanish xatosi] Akkountingizda spamblok cheklovi mavjud.")
    except FloodWaitError as e:
        print(f"[Ulanish xatosi] Telegram cheklovi: {e.seconds} soniya kutishingiz kerak.")

if __name__ == "__main__":
    asyncio.run(main())
Talab qilingan shartlar bajarilishi:

StringSession va muhit o'zgaruvchilari: os.getenv("SESSION_STRING") orqali o'qilib, StringSession(...) ichiga uzatiladi.

Event Handler: @client.on(events.NewMessage(...)) orqali yangi kelgan xabarlar ushlanadi.

Xatoliklarni ushlash: PeerFloodError (akkaunt spamblokka tushganda) va FloodWaitError (Telegram vaqtinchalik taym-aut berganida e.seconds bilan kutish) try-except blokida alohida va xavfsiz boshqariladi.
