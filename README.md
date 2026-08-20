Navbat mexanizmi (fayl orqali), belgilanadigan kanallar ro'yxati va kalit so'z bo'yicha kuzatuv bilan ishlaydigan Telethon kodi:

Python
import os
import json
import asyncio
from telethon import TelegramClient, events
from telethon.sessions import StringSession
from telethon.errors import FloodWaitError, PeerFloodError

API_ID = int(os.getenv("API_ID", 0))
API_HASH = os.getenv("API_HASH", "")
SESSION_STRING = os.getenv("SESSION_STRING", "")

# Administrator tomonidan qat'iy belgilangan kanallar va kalit so'zlar
ADMIN_CHANNELS = ["@test_kanal1", "@test_kanal2", -100123456789]
KEYWORDS = ["python", "telethon", "vakansiya"]

QUEUE_FILE = "queue_data.json"

def save_to_queue(data):
    queue = []
    if os.path.exists(QUEUE_FILE):
        try:
            with open(QUEUE_FILE, "r", encoding="utf-8") as f:
                queue = json.load(f)
        except json.JSONDecodeError:
            queue = []
    
    queue.append(data)
    
    with open(QUEUE_FILE, "w", encoding="utf-8") as f:
        json.dump(queue, f, ensure_ascii=False, indent=2)

client = TelegramClient(StringSession(SESSION_STRING), API_ID, API_HASH)

# Belgilangan kanallarni va yangi xabarlarni kuzatish
@client.on(events.NewMessage(chats=ADMIN_CHANNELS))
async def keyword_monitor(event):
    try:
        text = event.raw_text.lower()
        
        # Kalit so'z bo'yicha tekshirish
        if any(keyword in text for keyword in KEYWORDS):
            message_data = {
                "chat_id": event.chat_id,
                "message_id": event.id,
                "text": event.raw_text,
                "date": str(event.date)
            }
            # Navbatga (faylga) saqlash
            save_to_queue(message_data)
            print(f"[NAVBA TGA QO'SHILDI] Xabar ID: {event.id}")

    except PeerFloodError:
        print("[Xato] PeerFloodError: Akkountga spamblok cheklovi qo'yilgan.")
    except FloodWaitError as e:
        print(f"[Xato] FloodWaitError: {e.seconds} soniya кутиш kerak.")
        await asyncio.sleep(e.seconds)
    except Exception as e:
        print(f"[Boshqa xatolik]: {e}")

async def main():
    await client.start()
    print("Kanallar kuzatuv ostida...")
    await client.run_until_disconnected()

if __name__ == "__main__":
    asyncio.run(main())
Koddagi asosiy mexanizmlar:

ADMIN_CHANNELS: Kanallar ro'yxati kod ichida administrator tomonidan qat'iy belgilangan.

chats=ADMIN_CHANNELS: Event handler faqat ko'rsatilgan kanallardagi xabarlarni tutib oladi.

Kalit so mezonlari: any(keyword in text ...) yordamida kamida bitta kalit so'z borligi tekshiriladi.

Faylli Navbat (Queue): Mos kelgan xabarlar queue_data.json fayliga ketma-ket yozib boriladi.
