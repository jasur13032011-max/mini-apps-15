StringSession va muhit o'zgaruvchisidan (os.getenv) foydalanib yozilgan, event handler hamda xatoliklarni ushlovchi to'liq kod misoli:

Python
import os
import asyncio
from telethon import TelegramClient, events
from telethon.sessions import StringSession
from telethon.errors import FloodWaitError, PeerFloodError

# Muhit o'zgaruvchilaridan ma'lumotlarni o'qish
API_ID = int(os.getenv("API_ID", 0))
API_HASH = os.getenv("API_HASH", "")
SESSION_STRING = os.getenv("SESSION_STRING", "")

client = TelegramClient(StringSession(SESSION_STRING), API_ID, API_HASH)

# Event Handler: Yangi kelgan xabarlarga javob berish
@client.on(events.NewMessage(pattern=r"(?i)^ping"))
async def ping_handler(event):
    try:
        await event.reply("Pong!")
    except PeerFloodError:
        print("Xatolik: PeerFloodError — Akkauntingizga cheklov qo'yilgan!")
    except FloodWaitError as e:
        print(f"Xatolik: FloodWaitError — {e.seconds} soniya kuting.")
        await asyncio.sleep(e.seconds)
    except Exception as e:
        print(f"Boshqa xatolik: {e}")

async def main():
    try:
        await client.start()
        print("Bot muvaffaqiyatli ishga tushdi!")
        await client.run_until_disconnected()
    except PeerFloodError:
        print("Ulanishda xatolik: Telegram tomonidan cheklov berilgan.")
    except FloodWaitError as e:
        print(f"Ulanishda xatolik: {e.seconds} soniya kutish kerak.")

if __name__ == "__main__":
    asyncio.run(main())
Asosiy qismlar:

StringSession: Faylsiz (memory storage) seanslarni saqlash va muhit o'zgaruvchisi orqali ishga tushirish imkonini beradi.

os.getenv(): Maxfiy kalitlar va seans qatorini havfsiz o'qiydi.

FloodWaitError: Telegram so'rovlar limitidan oshganda qaytaradigan soniyani (e.seconds) aniqlaydi va kutadi.

PeerFloodError: Spaming yoki ortiqcha xabarlar tufayli profilga qo'yilgan cheklovlarni aniq ushlab oladi.
