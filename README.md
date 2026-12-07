# AI-Car-Service-Bot

import os
import time
import asyncio
from dotenv import load_dotenv
import requests
import re
import json
from datetime import datetime, timedelta
from typing import Optional, Dict, List, Any

from vkbottle import Bot, Keyboard, KeyboardButtonColor, Text
from vkbottle.bot import BotLabeler, Message

# Загружаем переменные окружения (токен и ссылку) из файла .env
load_dotenv()
TOKEN = os.getenv("VK_TOKEN")
WEB_APP_URL = os.getenv("GOOGLE_URL")

# Заглушка для ID администратора
ADMIN_IDS = [123456789] 
SERVICE_NAME = "Автотехцентр «Мастер»"
PHONE = "+7 (999) 123-45-67"

bot = Bot(TOKEN)
labeler = BotLabeler()

booking_states: Dict[int, Dict[str, Any]] = {}
ALL_TIMES = ["09:00", "10:00", "11:00", "12:00", "14:00", "15:00", "16:00", "17:00"]

# ========== GOOGLE SHEETS ==========
def save_to_google_sheet(date_str, time_str, name, phone):
    payload = {"date": date_str, "time": time_str, "name": name, "phone": phone}
    try:
        response = requests.post(WEB_APP_URL, json=payload, timeout=15)
        return response.status_code == 200
    except Exception as e:
        print(f"❌ Ошибка сети: {e}")
        return False

# ========== ЗАГРУЗКА ДЕРЕВА ==========
DIAGNOSTIC_TREE = {}
def load_tree():
    global DIAGNOSTIC_TREE
    try:
        with open("tree.json", "r", encoding="utf-8") as f:
            DIAGNOSTIC_TREE = json.load(f)
        print("✅ Дерево tree.json загружено.")
    except Exception as e:
        print(f"❌ Ошибка загрузки дерева: {e}")
load_tree()

# ========== ИИ-МЕХАНИК ==========
def ask_local_ai(user_text: str) -> str:
    url = "http://127.0.0.1:11434/api/generate"
    prompt = f"Ты — опытный автомеханик. Клиент жалуется: '{user_text}'. Задай ОДИН уточняющий вопрос ИЛИ дай краткий совет."
    payload = {"model": "qwen2.5:3b", "prompt": prompt, "stream": False}
    try:
        response = requests.post(url, json=payload, timeout=30)
        return response.json().get("response", "Извините, не могу ответить.")
    except Exception:
        return "Извините, ИИ-механик недоступен."

# ========== КЛАВИАТУРЫ ==========
def get_date_keyboard():
    kb = Keyboard(one_time=True)
    kb.add(Text("Завтра")); kb.add(Text("Послезавтра"))
    kb.row(); kb.add(Text("Ввести вручную")); kb.row(); kb.add(Text("❌ Отмена"))
    return kb.get_json()

def get_time_keyboard():
    kb = Keyboard(one_time=True)
    for i, t in enumerate(ALL_TIMES):
        kb.add(Text(t))
        if (i + 1) % 4 == 0: kb.row()
    kb.row(); kb.add(Text("❌ Отмена"))
    return kb.get_json()

def get_cancel_keyboard():
    kb = Keyboard(one_time=True)
    kb.add(Text("❌ Отмена"))
    return kb.get_json()

def build_diag_keyboard(answers: List[dict]) -> str:
    keyboard = Keyboard(one_time=True)
    for i, ans in enumerate(answers):
        if i % 2 == 0: keyboard.row()
        keyboard.add(Text(ans["text"]), color=KeyboardButtonColor.PRIMARY)
    return keyboard.get_json()

# ========== ОБРАБОТЧИК ==========
@labeler.message()
async def handle_message(message: Message):
    try:
        user_id = message.from_id
        text = message.text.strip()
        if not text: return
        text_lower = text.lower()
        clean_text = text_lower.lstrip('-!/ ')

        if user_id in ADMIN_IDS and text_lower == "/test_sheet":
            if save_to_google_sheet("01.01.2027", "12:00", "Тест", "+79990000000"):
                await message.answer("✅ Тестовая запись добавлена!")
            else:
                await message.answer("❌ Ошибка. Проверьте ссылку.")
            return

        # --- ЛОГИКА ЗАПИСИ ---
        state = booking_states.get(user_id)
        if state:
            step = state.get("step")
            if clean_text == "❌ отмена":
                del booking_states[user_id]
                await message.answer("Запись отменена.", keyboard=None)
                return
            
            if step == "date":
                if clean_text == "завтра": date_str = (datetime.now() + timedelta(days=1)).strftime('%d.%m.%Y')
                elif clean_text == "послезавтра": date_str = (datetime.now() + timedelta(days=2)).strftime('%d.%m.%Y')
                elif clean_text == "ввести вручную":
                    await message.answer("Напишите дату ДД.ММ.ГГГГ:", keyboard=get_cancel_keyboard()); return
                else: date_str = text
                
                booking_states[user_id] = {"step": "time", "date": date_str}
                await message.answer(f"📅 {date_str}. Выберите время:", keyboard=get_time_keyboard())
                return
                
            if step == "time":
                booking_states[user_id] = {"step": "name", "date": state["date"], "time": text}
                await message.answer("Как вас зовут?", keyboard=get_cancel_keyboard())
                return

            if step == "name":
                booking_states[user_id] = {"step": "phone", "date": state["date"], "time": state["time"], "name": text}
                await message.answer("Напишите ваш номер телефона:", keyboard=get_cancel_keyboard())
                return

            if step == "phone":
                phone = text; name = state["name"]
                date_str = state["date"]; time_str = state["time"]
                
                await message.answer("⏳ Сохраняю...", keyboard=None)
                success = save_to_google_sheet(date_str, time_str, name, phone)
                del booking_states[user_id]
                
                if success:
                    await message.answer(f"✅ **Запись оформлена!**\n📅 {date_str} в {time_str}\n👤 {name}\n\nЖдем вас!")
                    for admin_id in ADMIN_IDS:
                        await bot.api.messages.send(peer_id=admin_id, message=f"🔔 **Новая запись!**\n{name}, {phone}\n{date_str} в {time_str}", random_id=int(time.time()))
                else:
                    await message.answer("⚠️ Ошибка сохранения. Позвоните нам.")
                return

        if "записаться" in clean_text:
            booking_states[user_id] = {"step": "date"}
            await message.answer("📅 На какую дату хотите записаться?", keyboard=get_date_keyboard())
            return

        # --- ДИАГНОСТИКА ---
        if "диагностика" in clean_text:
            session = diagnostic_sessions.get(user_id)
            if not session:
                start_node = start_diagnostic(user_id)
                await message.answer(start_node.get("question", "Выберите:"), keyboard=build_diag_keyboard(start_node.get("answers", [])))
            return

        session = diagnostic_sessions.get(user_id)
        if session:
            current_node_id = session["current_node"]
            current_node = get_node(current_node_id)
            
            if current_node_id == "other_1":
                finish_diagnostic(user_id)
                await message.answer("🤖 ИИ-механик анализирует...", keyboard=None)
                loop = asyncio.get_event_loop()
                ai_advice = await loop.run_in_executor(None, ask_local_ai, text)
                await message.answer(f"🛠️ **Совет:**\n\n{ai_advice}", keyboard=None)
                return
            
            if current_node and "answers" in current_node and current_node["answers"]:
                next_node_id = None
                for ans in current_node["answers"]:
                    if ans["text"].lower() == text_lower:
                        next_node_id = ans["next"]; break
                
                if next_node_id:
                    next_node = get_node(next_node_id)
                    session["current_node"] = next_node_id
                    if "solution" in next_node:
                        await message.answer(next_node["solution"] + "\n\n🔧 **Записаться?** `записаться`.", keyboard=None)
                        finish_diagnostic(user_id)
                    else:
                        await message.answer(next_node.get("question", "..."), keyboard=build_diag_keyboard(next_node.get("answers", [])))
                    return
                else:
                    await message.answer("🔹 Выберите из кнопок:", keyboard=build_diag_keyboard(current_node["answers"]))
                    return

        if "старт" in clean_text or "помощь" in clean_text:
            await message.answer(f"👋 Привет!\n🔧 `диагностика`\n📅 `записаться`\n\nВаш ID: {user_id}")
            return
    except Exception as e:
        print(f"Ошибка: {e}")

diagnostic_sessions: Dict[int, Dict[str, Any]] = {}
def get_node(node_id: str) -> Optional[dict]: return DIAGNOSTIC_TREE.get(node_id)
def start_diagnostic(user_id: int) -> dict:
    diagnostic_sessions[user_id] = {"current_node": "start"}
    return get_node("start")
def finish_diagnostic(user_id: int) -> None:
    if user_id in diagnostic_sessions: del diagnostic_sessions[user_id]

bot.labeler.load(labeler)
if __name__ == "__main__":
    print("🚀 Бот (Open-Source версия) запущен!")
    bot.run()
