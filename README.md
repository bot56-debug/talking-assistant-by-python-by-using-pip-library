import pyttsx3
import speech_recognition as sr
import webbrowser
import datetime
import sys

engine = pyttsx3.init()

def talk(text):
    engine.say(text)
    engine.runAndWait()

def listen():
    r = sr.Recognizer()
    with sr.Microphone() as source:
        r.adjust_for_ambient_noise(source, duration=0.5)
        print("Listening...")
        try:
            audio = r.listen(source, timeout=5)
            command = r.recognize_google(audio)
            print("You said:", command)
            return command.lower()
        except:
            return ""

def run_assistant():
    command = listen()
    if "time" in command:
        now = datetime.datetime.now().strftime("%I:%M %p")
        talk(f"The time is {now}")
    elif "open google" in command:
        talk("Opening Google")
        webbrowser.open("https://www.google.com")
    elif "open youtube" in command:
        talk("Opening YouTube")
        webbrowser.open("https://www.youtube.com")
    elif "search" in command:
        search_query = command.replace("search", "").strip()
        if search_query:
            talk(f"Searching for {search_query}")
            webbrowser.open(
                f"https://www.google.com/search?q={search_query}"
            )
        else:
            talk("What should I search")
    elif "open" in command:
        site = command.replace("open", "").strip()
        if site:
            url = f"https://{site.replace(' ', '')}.com"
            talk(f"Opening {site}")
            webbrowser.open(url)
    elif "exit" in command or "bye" in command:
        talk("Goodbye")
        sys.exit()

    elif command != "":
        talk("Sorry, I can't understand")

talk("Assistant is ready")
while True:
    run_assistant()
