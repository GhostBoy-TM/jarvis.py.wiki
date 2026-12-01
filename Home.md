Welcome to the jarvis.py wiki!
"""
J.A.R.V.I.S. — Typed Windows Laptop Assistant
No microphone / voice-command recognition. No API keys.
It can speak replies (pyttsx3), but all commands are typed.

Install:
    py -m pip install pyautogui pyttsx3 pillow
Run:
    py jarvis_hud.py

Safety:
- File actions are restricted to your Windows user folder.
- Deleting, overwriting, shutdown and restart require confirmation.
- Move the mouse to a screen corner to trigger PyAutoGUI's failsafe.
"""

import difflib
import json
import math
import os
import queue
import random
import re
import shutil
import subprocess
import threading
import time
import tkinter as tk
import urllib.parse
import urllib.request
import webbrowser
from datetime import datetime, timedelta
from pathlib import Path
from tkinter import messagebox

import pyautogui

try:
    import pyttsx3
except ImportError:
    pyttsx3 = None

try:
    from PIL import Image, ImageDraw, ImageOps, ImageTk
except ImportError:
    Image = ImageDraw = ImageOps = ImageTk = None


# ---------------- Configuration ----------------

pyautogui.FAILSAFE = True
pyautogui.PAUSE = 0.12

HOME = Path.home().resolve()
Q = urllib.parse.quote
UA = {"User-Agent": "JarvisTypedAssistant/2.0"}
ui_q = queue.Queue()
cmd_q = queue.Queue()
speaking = threading.Event()
busy = threading.Event()
engine = None
away = False
reminders = []

APPS = {
    "notepad": "notepad.exe",
    "calculator": "calc.exe",
    "paint": "mspaint.exe",
    "file explorer": "explorer.exe",
    "explorer": "explorer.exe",
    "chrome": "chrome.exe",
    "edge": "msedge.exe",
    "word": "winword.exe",
    "excel": "excel.exe",
    "powerpoint": "powerpnt.exe",
    "settings": "ms-settings:",
    "task manager": "taskmgr.exe",
    "command prompt": "cmd.exe",
}

SITES = {
    "google": "https://www.google.com",
    "youtube": "https://www.youtube.com",
    "gmail": "https://mail.google.com",
    "maps": "https://maps.google.com",
    "github": "https://github.com",
    "wikipedia": "https://www.wikipedia.org",
    "whatsapp": "https://web.whatsapp.com",
}

FOLDERS = {
    "desktop": HOME / "Desktop",
    "documents": HOME / "Documents",
    "downloads": HOME / "Downloads",
    "pictures": HOME / "Pictures",
    "music": HOME / "Music",
    "videos": HOME / "Videos",
}

CLOSE = {
    "chrome": "chrome.exe",
    "edge": "msedge.exe",
    "notepad": "notepad.exe",
    "word": "WINWORD.EXE",
    "excel": "EXCEL.EXE",
    "powerpoint": "POWERPNT.EXE",
    "paint": "mspaint.exe",
    "calculator": "CalculatorApp.exe",
    "task manager": "Taskmgr.exe",
    "file explorer": "explorer.exe",
}

JOKES = [
    "Why do programmers prefer dark mode? Because light attracts bugs.",
    "Why was the computer cold? It left its Windows open.",
    "There are ten kinds of people: those who understand binary and those who don't.",
]

HELP_TEXT = """I can help with these typed commands:

APPS AND WEBSITES
  open notepad
  open calculator
  open chrome
  open youtube
  open example.com
  close chrome

SEARCH AND INFORMATION
  search for Python tutorials
  youtube search science experiments
  who is Albert Einstein
  explain photosynthesis
  weather in Bhuj
  what time is it
  what is today's date

FILES AND FOLDERS (inside your user folder)
  open downloads
  list files in documents
  make folder Projects on desktop
  create note saying Revise chemistry
  find file timetable in documents
  open file Documents/notes.txt
  copy Documents/a.txt to Desktop/a.txt
  move Downloads/report.pdf to Documents/report.pdf
  delete file Desktop/old.txt

LAPTOP CONTROLS
  screenshot
  volume up 10
  volume down 5
  mute
  lock
  sleep
  shutdown
  restart

KEYBOARD AND MOUSE
  type Hello there
  press enter
  press ctrl s
  scroll down 500
  click 500,300

REMINDERS
  remind me in 10 minutes to take a break
  remind me in 2 hours to check my homework

You can combine simple steps:
  open notepad then type Hello then press ctrl s

Type exit to close Jarvis.
"""


# ---------------- General helpers ----------------

def log(who, message):
    ui_q.put(("log", who, str(message)))


def speak(message):
    message = str(message).strip()
    print("JARVIS:", message)
    log("JARVIS", message)
    speaking.set()
    try:
        if engine is not None and message:
            # Break long replies into smaller chunks. Some Windows speech
            # drivers stop early when given a long block of text at once.
            words = message.split()
            chunks = []
            current = ""
            for word in words:
                candidate = f"{current} {word}".strip()
                if len(candidate) > 220 and current:
                    chunks.append(current)
                    current = word
                else:
                    current = candidate
            if current:
                chunks.append(current)

            for chunk in chunks:
                engine.say(chunk)
                engine.runAndWait()
    except Exception as exc:
        print("Speech error:", exc)
    finally:
        speaking.clear()


def safe_path(value):
    """Resolve a path and prevent it from escaping the user's home directory."""
    raw = os.path.expandvars(os.path.expanduser(str(value).strip().strip('"')))
    path = Path(raw)
    if not path.is_absolute():
        path = HOME / path
    path = path.resolve()
    if path != HOME and HOME not in path.parents:
        raise ValueError("For safety, Jarvis can only access files inside your user folder.")
    return path


def confirm(question):
    event = threading.Event()
    result = {}
    ui_q.put(("confirm", question, event, result))
    event.wait()
    return result.get("ok", False)


def focus_away():
    global away
    if not away:
        away = True
        ui_q.put(("iconify",))
        time.sleep(0.8)


def open_app(name):
    name = name.lower().strip()
    if name not in APPS:
        return False
    target = APPS[name]
    if target.startswith("ms-"):
        os.startfile(target)
    else:
        subprocess.Popen(["cmd", "/c", "start", "", target], shell=False)
    return True


def scan_start_menu():
    found = {}
    bases = [
        os.environ.get("ProgramData"),
        os.environ.get("APPDATA"),
    ]
    for base in bases:
        if not base:
            continue
        folder = Path(base) / "Microsoft" / "Windows" / "Start Menu" / "Programs"
        if folder.exists():
            try:
                for shortcut in folder.rglob("*.lnk"):
                    found[shortcut.stem.lower()] = shortcut
            except OSError:
                pass
    return found


START_APPS = scan_start_menu()


def open_installed_app(name):
    if name in START_APPS:
        os.startfile(str(START_APPS[name]))
        return True
    matches = [key for key in START_APPS if name in key] if len(name) >= 3 else []
    if matches:
        key = min(matches, key=len)
        os.startfile(str(START_APPS[key]))
        return True
    close = difflib.get_close_matches(name, list(START_APPS), n=1, cutoff=0.78)
    if close:
        os.startfile(str(START_APPS[close[0]]))
        return True
    return False


def list_folder(path_value):
    folder = safe_path(path_value)
    if not folder.exists() or not folder.is_dir():
        speak("I couldn't find that folder.")
        return
    entries = sorted(folder.iterdir(), key=lambda p: (not p.is_dir(), p.name.lower()))
    if not entries:
        speak("That folder is empty.")
        return
    names = [p.name + (" folder" if p.is_dir() else "") for p in entries[:20]]
    speak("; ".join(names))


def save_note(text):
    desktop = FOLDERS["desktop"]
    desktop.mkdir(parents=True, exist_ok=True)
    path = desktop / f"jarvis_note_{datetime.now():%Y%m%d_%H%M%S}.txt"
    path.write_text(text, encoding="utf-8")
    speak(f"Note saved on your desktop as {path.name}.")


def take_screenshot():
    pictures = FOLDERS["pictures"]
    pictures.mkdir(parents=True, exist_ok=True)
    path = pictures / f"jarvis_screenshot_{datetime.now():%Y%m%d_%H%M%S}.png"
    pyautogui.screenshot(str(path))
    speak(f"Screenshot saved in Pictures as {path.name}.")


def set_volume(direction, amount=5):
    amount = max(1, min(int(amount), 50))
    if direction == "mute":
        pyautogui.press("volumemute")
    else:
        key = "volumeup" if direction == "up" else "volumedown"
        for _ in range(amount):
            pyautogui.press(key)
    speak("Volume updated.")


def get_weather(city):
    try:
        url = "https://wttr.in/" + Q(city) + "?format=3"
        request = urllib.request.Request(url, headers={"User-Agent": "curl/8"})
        result = urllib.request.urlopen(request, timeout=10).read().decode("utf-8")
        result = result.replace("°C", " degrees Celsius").replace("°F", " degrees Fahrenheit")
        speak(result.strip())
    except Exception:
        speak("I couldn't get the weather. Check your internet connection.")


def wikipedia_answer(query):
    try:
        search_url = (
            "https://en.wikipedia.org/w/api.php?action=opensearch&limit=1&format=json&search="
            + Q(query)
        )
        req = urllib.request.Request(search_url, headers=UA)
        found = json.load(urllib.request.urlopen(req, timeout=10))
        if not found[1]:
            return False
        title = found[1][0].replace(" ", "_")
        summary_url = "https://en.wikipedia.org/api/rest_v1/page/summary/" + Q(title)
        req = urllib.request.Request(summary_url, headers=UA)
        data = json.load(urllib.request.urlopen(req, timeout=10))
        summary = data.get("extract", "")
        if not summary or data.get("type") == "disambiguation":
            return False
        sentences = re.split(r"(?<=[.!?])\s+", summary)
        speak(" ".join(sentences[:2])[:500])
        return True
    except Exception:
        return False


def search_web(query, youtube=False):
    if youtube:
        url = "https://www.youtube.com/results?search_query=" + Q(query)
    else:
        url = "https://www.google.com/search?q=" + Q(query)
    webbrowser.open(url)
    speak("Here are the search results.")


def add_reminder(delay_seconds, message):
    delay_seconds = max(1, min(int(delay_seconds), 7 * 24 * 3600))
    when = datetime.now() + timedelta(seconds=delay_seconds)

    def fire():
        ui_q.put(("reminder", message))

    timer = threading.Timer(delay_seconds, fire)
    timer.daemon = True
    timer.start()
    reminders.append((when, message, timer))
    speak(f"Reminder set for {when.strftime('%I:%M %p')}: {message}")


def show_reminders():
    active = [(when, msg) for when, msg, timer in reminders if timer.is_alive()]
    if not active:
        speak("You have no active reminders.")
    else:
        speak("; ".join(f"{when.strftime('%I:%M %p')}: {msg}" for when, msg in active))


def parse_duration(text):
    match = re.fullmatch(r"\s*(\d+)\s*(seconds?|secs?|minutes?|mins?|hours?|hrs?)\s*", text, re.I)
    if not match:
        return None
    value = int(match.group(1))
    unit = match.group(2).lower()
    if unit.startswith(("second", "sec")):
        return value
    if unit.startswith(("minute", "min")):
        return value * 60
    return value * 3600


def close_app(name):
    exe = CLOSE.get(name.lower().strip())
    if not exe:
        speak("I can only close the common apps listed in my help.")
        return
    if confirm(f"Close {name}? Unsaved work in that app may be lost."):
        subprocess.run(["taskkill", "/im", exe], capture_output=True, text=True)
        speak(f"I sent a close request to {name}.")


# ---------------- Command handling ----------------

def handle_one(raw):
    original = raw.strip()
    if not original:
        return

    text = re.sub(
        r"^(?:(?:hey|hi|ok)\s+)?(?:jarvis[, ]+)?(?:please\s+)?",
        "",
        original,
        flags=re.I,
    ).strip()
    command = text.lower().rstrip("?!. ")

    if command in ("help", "commands", "what can you do"):
        speak(HELP_TEXT)
        return

    # Close only the Jarvis application; do not shut down Windows.
    if command in ("shut down jarvis", "shutdown jarvis", "close jarvis", "exit jarvis"):
        speak("Closing Jarvis. Your laptop will stay on.")
        cmd_q.put(None)
        return

    if command in ("exit", "quit", "bye"):
        cmd_q.put(None)
        return

    # Greetings and small talk
    if re.fullmatch(r"(hi|hello|hey)", command):
        hour = datetime.now().hour
        greeting = "morning" if hour < 12 else "afternoon" if hour < 18 else "evening"
        speak(f"Good {greeting}. How can I help?")
        return
    if "joke" in command:
        speak(random.choice(JOKES))
        return
    if command in ("thanks", "thank you"):
        speak("You're welcome.")
        return
    if command in ("who are you", "what is your name", "what's your name"):
        speak("I am Jarvis, your typed laptop assistant.")
        return

    # Reminder commands
    m = re.fullmatch(r"remind me in (.+?) to (.+)", text, re.I)
    if m:
        seconds = parse_duration(m.group(1))
        if seconds is None:
            speak("Please use seconds, minutes, or hours, for example: remind me in 10 minutes to study.")
        else:
            add_reminder(seconds, m.group(2))
        return
    if command in ("show reminders", "list reminders", "my reminders"):
        show_reminders()
        return

    # Date and time
    if re.fullmatch(r"(what time is it|what is the time|time)", command):
        speak("It is " + datetime.now().strftime("%I:%M %p"))
        return
    if re.fullmatch(r"(what is )?(today'?s date|date|what day is it)", command):
        speak("Today is " + datetime.now().strftime("%A, %d %B %Y"))
        return

    # Weather and information
    m = re.fullmatch(r"(?:what is the )?weather(?: like)?(?: in| at| for)?\s*(.*)", text, re.I)
    if m:
        city = m.group(1).strip() or "Bhuj"
        get_weather(city)
        return

    m = re.match(r"(?:who is|who was|what is|what are|what was|tell me about|define|explain)\s+(.+)", text, re.I)
    if m and wikipedia_answer(m.group(1)):
        return

    # Search commands
    m = re.fullmatch(r"(?:search for|google|search)\s+(.+)", text, re.I)
    if m:
        search_web(m.group(1))
        return
    m = re.fullmatch(r"(?:youtube search|search youtube for|play on youtube)\s+(.+)", text, re.I)
    if m:
        search_web(m.group(1), youtube=True)
        return
    m = re.fullmatch(r"(?:open )?youtube(?: and)? search(?: for)?\s+(.+)", text, re.I)
    if m:
        search_web(m.group(1), youtube=True)
        return

    # Create folders and notes
    m = re.fullmatch(
        r"(?:make|create) (?:a )?(?:new )?folder (?:called |named )?(.+?)(?: on (desktop|documents|downloads))?",
        text,
        re.I,
    )
    if m:
        folder_name = m.group(1).strip()
        parent_name = (m.group(2) or "desktop").lower()
        parent = FOLDERS[parent_name]
        target = safe_path(str(parent / folder_name))
        target.mkdir(parents=True, exist_ok=True)
        speak(f"Created folder {folder_name} in {parent_name}.")
        return

    m = re.fullmatch(r"(?:write|make|create) (?:a )?note(?: saying|:)?\s+(.+)", text, re.I)
    if m:
        save_note(m.group(1))
        return

    # List and find files
    m = re.fullmatch(r"(?:what'?s|list|show)(?: me)?(?: the)?(?: files)? in (?:my )?(.+?)(?: folder)?", text, re.I)
    if m:
        folder_text = m.group(1).strip().lower()
        list_folder(FOLDERS.get(folder_text, folder_text))
        return

    m = re.fullmatch(r"find file (.+?) in (.+)", text, re.I)
    if m:
        needle = m.group(1).lower()
        folder = safe_path(m.group(2))
        if not folder.exists() or not folder.is_dir():
            speak("I couldn't find that folder.")
            return
        matches = []
        try:
            for item in folder.rglob("*"):
                if needle in item.name.lower():
                    matches.append(str(item.relative_to(HOME)))
                    if len(matches) >= 10:
                        break
        except OSError:
            pass
        speak("; ".join(matches) if matches else "I couldn't find a matching file.")
        return

    # Copy and move files
    m = re.fullmatch(r"copy (.+?) to (.+)", text, re.I)
    if m:
        source, destination = safe_path(m.group(1)), safe_path(m.group(2))
        if not source.exists():
            speak("The source file or folder does not exist.")
            return
        if destination.exists():
            if not confirm(f"{destination.name} already exists. Replace it?"):
                speak("Copy cancelled.")
                return
        destination.parent.mkdir(parents=True, exist_ok=True)
        if source.is_dir():
            if destination.exists():
                shutil.rmtree(destination)
            shutil.copytree(source, destination)
        else:
            shutil.copy2(source, destination)
        speak("Copy completed.")
        return

    m = re.fullmatch(r"move (.+?) to (.+)", text, re.I)
    if m:
        source, destination = safe_path(m.group(1)), safe_path(m.group(2))
        if not source.exists():
            speak("The source file or folder does not exist.")
            return
        if destination.exists():
            speak("The destination already exists. Move cancelled to avoid replacing it.")
            return
        destination.parent.mkdir(parents=True, exist_ok=True)
        shutil.move(str(source), str(destination))
        speak("Move completed.")
        return

    # Delete with confirmation
    m = re.fullmatch(r"delete (?:file|folder) (.+)", text, re.I)
    if m:
        target = safe_path(m.group(1))
        if not target.exists():
            speak("I couldn't find that item.")
            return
        if target == HOME:
            speak("I won't delete your home folder.")
            return
        if confirm(f"Delete {target.name}? This cannot be easily undone."):
            if target.is_dir():
                shutil.rmtree(target)
            else:
                target.unlink()
            speak("Deleted.")
        else:
            speak("Delete cancelled.")
        return

    # Open a file/folder
    m = re.fullmatch(r"open (?:file |folder )?(.+)", text, re.I)
    if m:
        name = m.group(1).strip()
        lower = name.lower()
        if lower in APPS and open_app(lower):
            speak(f"Opening {lower}.")
            return
        if lower in SITES:
            webbrowser.open(SITES[lower])
            speak(f"Opening {lower}.")
            return
        if lower in FOLDERS:
            os.startfile(str(FOLDERS[lower]))
            speak(f"Opening {lower}.")
            return
        if "." in lower and " " not in lower and "/" not in lower and "\\" not in lower:
            webbrowser.open("https://" + lower)
            speak(f"Opening {lower}.")
            return
        path = safe_path(name)
        if path.exists():
            os.startfile(str(path))
            speak(f"Opening {path.name}.")
            return
        if open_installed_app(lower):
            speak(f"Opening {name}.")
            return
        speak(f"I couldn't find {name}.")
        return

    # Close app
    m = re.fullmatch(r"close (.+)", command)
    if m:
        close_app(m.group(1))
        return

    # Volume
    if command == "mute" or command == "mute volume":
        set_volume("mute")
        return
    m = re.fullmatch(r"volume (up|down)(?: (\d+))?", command)
    if m:
        set_volume(m.group(1), int(m.group(2) or 5))
        return

    # Screenshot and system commands
    if command in ("screenshot", "take screenshot", "capture screen"):
        take_screenshot()
        return
    if command in ("lock", "lock laptop", "lock computer", "lock screen"):
        speak("Locking the laptop.")
        subprocess.run(["rundll32.exe", "user32.dll,LockWorkStation"])
        return
    if command in ("sleep", "put laptop to sleep"):
        if confirm("Put the laptop to sleep?"):
            speak("Going to sleep.")
            subprocess.run(["rundll32.exe", "powrprof.dll,SetSuspendState", "0,1,0"])
        return
    if command in ("shutdown", "shut down", "shutdown laptop", "shut down laptop"):
        if confirm("Shut down the laptop?"):
            speak("Shutting down.")
            subprocess.run(["shutdown", "/s", "/t", "5"])
        return
    if command in ("restart", "restart laptop", "reboot"):
        if confirm("Restart the laptop?"):
            speak("Restarting.")
            subprocess.run(["shutdown", "/r", "/t", "5"])
        return

    # Keyboard/mouse automation
    m = re.fullmatch(r"type (.+)", text, re.I)
    if m:
        focus_away()
        pyautogui.write(m.group(1), interval=0.025)
        speak("Text typed.")
        return

    m = re.fullmatch(r"press (.+)", text, re.I)
    if m:
        keys = [part for part in re.split(r"[\s+]+", m.group(1).lower()) if part and part != "and"]
        allowed = {
            "enter", "tab", "esc", "escape", "space", "backspace", "delete",
            "up", "down", "left", "right", "home", "end", "pageup", "pagedown",
            "ctrl", "shift", "alt", "win", "command", "f1", "f2", "f3", "f4",
            "f5", "f6", "f7", "f8", "f9", "f10", "f11", "f12",
            "a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l",
            "m", "n", "o", "p", "q", "r", "s", "t", "u", "v", "w", "x", "y", "z",
            "0", "1", "2", "3", "4", "5", "6", "7", "8", "9",
        }
        if not keys or any(key not in allowed for key in keys):
            speak("That key or shortcut is not on my allowed list.")
            return
        focus_away()
        if len(keys) > 1:
            pyautogui.hotkey(*keys)
        else:
            pyautogui.press(keys[0])
        speak("Key command completed.")
        return

    m = re.fullmatch(r"scroll (up|down)(?: (\d+))?", command)
    if m:
        focus_away()
        amount = int(m.group(2) or 500)
        pyautogui.scroll(amount if m.group(1) == "up" else -amount)
        return

    m = re.fullmatch(r"click(?: at)? (\d+)[,\s]+(\d+)", command)
    if m:
        x, y = int(m.group(1)), int(m.group(2))
        width, height = pyautogui.size()
        if x >= width or y >= height:
            speak("Those coordinates are outside the screen.")
            return
        focus_away()
        pyautogui.click(x, y)
        speak("Clicked.")
        return

    # Calculator: deliberately limited to basic arithmetic.
    expression = re.sub(r"^(what is|what's|calculate|compute|calc)\s+", "", command)
    expression = re.sub(r"\bplus\b", "+", expression)
    expression = re.sub(r"\bminus\b", "-", expression)
    expression = re.sub(r"\b(times|multiplied by)\b", "*", expression)
    expression = re.sub(r"\bdivided by\b", "/", expression)
    expression = re.sub(r"(?<=\d)\s*x\s*(?=\d)", "*", expression)
    if (
        re.fullmatch(r"[\d\s+\-*/().%]+", expression)
        and re.search(r"\d", expression)
        and re.search(r"[+\-*/%]", expression)
        and "**" not in expression
        and len(expression) < 60
    ):
        try:
            answer = eval(expression, {"__builtins__": {}}, {})
            speak(f"The answer is {round(answer, 6) if isinstance(answer, float) else answer}.")
        except Exception:
            speak("I couldn't calculate that expression.")
        return

    speak("I don't know that command yet. Type help to see what I can do.")


def handle_command(raw):
    """Run sequential commands separated by the word 'then'."""
    pieces = [
        part.strip()
        for part in re.split(r"\s+\bthen\b\s+", raw, flags=re.I)
        if part.strip()
    ]
    for piece in pieces:
        if re.match(r"^(type|press|scroll|click)\b", piece, re.I):
            focus_away()
        handle_one(piece)
        time.sleep(0.25)


# ---------------- GUI ----------------

BG = "#04101a"
ACCENT = "#00e5ff"
DIM = "#0b4a5c"
WARNING = "#ffb300"
PANEL = "#061a26"
WIDTH, HEIGHT = 560, 350
CENTER_X, CENTER_Y = 280, 175


def load_photo():
    if Image is None:
        return None
    folder = Path(__file__).resolve().parent
    for filename in ("jarvis.png", "jarvis.jpg", "jarvis.jpeg", "jarvis.gif"):
        file_path = folder / filename
        if file_path.exists():
            try:
                picture = ImageOps.fit(Image.open(file_path).convert("RGBA"), (130, 130))
                mask = Image.new("L", (130, 130), 0)
                ImageDraw.Draw(mask).ellipse((0, 0, 129, 129), fill=255)
                picture.putalpha(mask)
                return ImageTk.PhotoImage(picture)
            except Exception:
                pass
    return None


root = tk.Tk()
root.title("J.A.R.V.I.S — Typed Laptop Assistant")
root.configure(bg=BG)
root.geometry("580x720")
root.minsize(500, 650)

canvas = tk.Canvas(root, width=WIDTH, height=HEIGHT, bg=BG, highlightthickness=0)
canvas.pack(fill="x")

for x, y, dx, dy in (
    (12, 12, 1, 1), (WIDTH - 12, 12, -1, 1),
    (12, HEIGHT - 12, 1, -1), (WIDTH - 12, HEIGHT - 12, -1, -1),
):
    canvas.create_line(x, y, x + 36 * dx, y, fill=ACCENT, width=2)
    canvas.create_line(x, y, x, y + 36 * dy, fill=ACCENT, width=2)

ticks = canvas.create_oval(
    CENTER_X - 160, CENTER_Y - 160, CENTER_X + 160, CENTER_Y + 160,
    outline=DIM, width=3, dash=(2, 7),
)
rings = []
for radius, line_width, extent, speed in ((142, 3, 70, 8), (118, 2, 100, -5), (94, 4, 50, 11)):
    arcs = [
        canvas.create_arc(
            CENTER_X - radius, CENTER_Y - radius,
            CENTER_X + radius, CENTER_Y + radius,
            start=start, extent=extent, style="arc",
            outline=ACCENT, width=line_width,
        )
        for start in (0, 120, 240)
    ]
    rings.append((arcs, speed))

canvas.create_oval(
    CENTER_X - 76, CENTER_Y - 76, CENTER_X + 76, CENTER_Y + 76,
    outline=DIM, width=1,
)
glow = canvas.create_oval(
    CENTER_X - 62, CENTER_Y - 62, CENTER_X + 62, CENTER_Y + 62,
    outline=DIM, width=2,
)
photo = load_photo()
base_radius = 74 if photo else 52
core = canvas.create_oval(
    CENTER_X - base_radius, CENTER_Y - base_radius,
    CENTER_X + base_radius, CENTER_Y + base_radius,
    outline=ACCENT, width=2, fill="" if photo else "#062a38",
)
if photo:
    canvas.create_image(CENTER_X, CENTER_Y, image=photo)
    canvas.create_text(CENTER_X, 30, text="J.A.R.V.I.S", fill=ACCENT, font=("Consolas", 13, "bold"))
    status = canvas.create_text(CENTER_X, HEIGHT - 22, text="ONLINE", fill=ACCENT, font=("Consolas", 9))
else:
    canvas.create_text(CENTER_X, CENTER_Y - 8, text="J.A.R.V.I.S", fill=ACCENT, font=("Consolas", 13, "bold"))
    status = canvas.create_text(CENTER_X, CENTER_Y + 14, text="ONLINE", fill=ACCENT, font=("Consolas", 9))

clock = canvas.create_text(24, 56, anchor="w", text="", fill=ACCENT, font=("Consolas", 11))
canvas.create_text(WIDTH - 24, 56, anchor="e", text="TYPED MODE • NO API KEY", fill=DIM, font=("Consolas", 9))

log_box = tk.Text(
    root, height=13, bg=PANEL, fg=ACCENT, font=("Consolas", 10),
    wrap="word", bd=0, padx=10, pady=8, state="disabled",
)
log_box.pack(fill="both", expand=True, padx=12, pady=(6, 6))
log_box.tag_config("you", foreground="#9be9ff")
log_box.tag_config("jarvis", foreground=ACCENT)

input_frame = tk.Frame(root, bg=BG)
input_frame.pack(fill="x", padx=12, pady=(0, 6))
tk.Label(input_frame, text=">", bg=BG, fg=ACCENT, font=("Consolas", 14, "bold")).pack(side="left")
entry = tk.Entry(
    input_frame, bg=PANEL, fg="white", insertbackground=ACCENT,
    bd=0, font=("Consolas", 12), relief="flat",
)
entry.pack(side="left", fill="x", expand=True, ipady=9, padx=(6, 6))
entry.focus_set()

button_frame = tk.Frame(root, bg=BG)
button_frame.pack(fill="x", padx=12, pady=(0, 12))


def add_log(who, message):
    log_box.configure(state="normal")
    tag = "jarvis" if who == "JARVIS" else "you"
    log_box.insert("end", f"{who}: {message}\n", tag)
    log_box.configure(state="disabled")
    log_box.see("end")


def submit(_event=None):
    command = entry.get().strip()
    entry.delete(0, "end")
    if not command:
        return
    add_log("YOU", command)
    cmd_q.put(command)


entry.bind("<Return>", submit)


def send_help():
    cmd_q.put("help")


def clear_chat():
    log_box.configure(state="normal")
    log_box.delete("1.0", "end")
    log_box.configure(state="disabled")


tk.Button(
    button_frame, text="SEND", command=submit, bg="#063448",
    fg=ACCENT, activebackground="#0b4a5c", activeforeground="white",
    bd=0, padx=18, pady=7,
).pack(side="left")
tk.Button(
    button_frame, text="HELP", command=send_help, bg="#063448",
    fg=ACCENT, activebackground="#0b4a5c", activeforeground="white",
    bd=0, padx=18, pady=7,
).pack(side="left", padx=8)
tk.Button(
    button_frame, text="CLEAR", command=clear_chat, bg="#063448",
    fg=ACCENT, activebackground="#0b4a5c", activeforeground="white",
    bd=0, padx=18, pady=7,
).pack(side="left")


frame_count = 0
angles = [0.0, 0.0, 0.0]


def animate():
    global frame_count
    frame_count += 1
    if speaking.is_set():
        multiplier, label, color, pulse, rate = 3.0, "SPEAKING", ACCENT, 11, 0.7
    elif busy.is_set():
        multiplier, label, color, pulse, rate = 5.0, "WORKING", WARNING, 4, 0.5
    else:
        multiplier, label, color, pulse, rate = 1.0, "ONLINE", ACCENT, 3, 0.15

    for index, (arcs, speed) in enumerate(rings):
        angles[index] = (angles[index] + speed * multiplier * 0.25) % 360
        for arc_index, item in enumerate(arcs):
            canvas.itemconfigure(
                item,
                start=(angles[index] + arc_index * 120) % 360,
                outline=color,
            )

    canvas.itemconfigure(ticks, dashoffset=int(frame_count * multiplier * 0.6))
    radius = base_radius + pulse * math.sin(frame_count * rate)
    canvas.coords(
        core,
        CENTER_X - radius, CENTER_Y - radius,
        CENTER_X + radius, CENTER_Y + radius,
    )
    canvas.coords(
        glow,
        CENTER_X - radius - 10, CENTER_Y - radius - 10,
        CENTER_X + radius + 10, CENTER_Y + radius + 10,
    )
    canvas.itemconfigure(core, outline=color)
    canvas.itemconfigure(status, text=label, fill=color)
    if frame_count % 12 == 1:
        canvas.itemconfigure(clock, text=datetime.now().strftime("%H:%M:%S   %a %d %b"))
    root.after(40, animate)


def pump_ui():
    try:
        while True:
            item = ui_q.get_nowait()
            kind = item[0]
            if kind == "log":
                add_log(item[1], item[2])
            elif kind == "confirm":
                item[3]["ok"] = messagebox.askyesno("Jarvis confirmation", item[1])
                item[2].set()
            elif kind == "iconify":
                root.iconify()
            elif kind == "restore":
                root.deiconify()
                entry.focus_set()
            elif kind == "reminder":
                messagebox.showinfo("Jarvis reminder", item[1])
                cmd_q.put(("speak", "Reminder: " + item[1]))
            elif kind == "quit":
                root.destroy()
                return
    except queue.Empty:
        pass
    root.after(60, pump_ui)


def worker():
    global engine, away
    if pyttsx3 is not None:
        try:
            engine = pyttsx3.init()
        except Exception as exc:
            print("Text-to-speech unavailable:", exc)
            engine = None

    speak("Jarvis online. Type help to see my commands.")
    while True:
        command = cmd_q.get()
        if command is None:
            speak("Goodbye.")
            ui_q.put(("quit",))
            return
        if isinstance(command, tuple) and command[0] == "speak":
            speak(command[1])
            continue

        busy.set()
        try:
            handle_command(command)
        except Exception as exc:
            print("Command error:", repr(exc))
            speak("Sorry, that command failed. Check the command and try again.")
        finally:
            busy.clear()
            if away:
                away = False
                ui_q.put(("restore",))


threading.Thread(target=worker, daemon=True).start()
animate()
pump_ui()
root.mainloop()
