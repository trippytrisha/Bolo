# Bolo

**An AI voice agent for everyday errands. Stop opening ten apps. Just say what you need.**

## What is Bolo?

Bolo ("say it" in Hindi) is an AI voice agent that does the app-hopping for you. Instead of checking Uber, Ola and Rapido one by one, or comparing Blinkit, Zepto and Instamart before ordering milk, you tap the orb and talk to Bolo like a friend. She asks only what she needs to know, compares the apps, shows you the best option and gets it ready to book.

**What it's for:** rides, groceries, food and medicines, the four things most people in Indian cities order from their phones every week.

**Who it's for:** anyone tired of switching between apps to find the cheapest or fastest option, and anyone who finds typing and tapping through apps hard, such as parents and grandparents. It understands English and Hinglish ("mujhe jaldi auto chahiye").

**How it works:** you speak, Bolo understands what you want, asks follow-up questions (where to, how urgent, cab or bike), compares prices and times across the apps, and confirms with you before anything is booked. She remembers your home, college or office, usual groceries and medicines, so she asks fewer questions each time.

**Live app:** https://trippytrisha.github.io/Bolo/

![Bolo screens: home, listening, thinking, results, confirmation](screenshots/overview.png)

## What it does

**A voice agent that talks back.** Tap the orb and Bolo greets you, then listens. She replies out loud in a female voice (Indian English where your phone has one), reacts to what you say and asks follow-up questions only when it needs to: where to, how urgent, whether you're comfortable on a bike taxi. It understands Hinglish such as "mujhe jaldi auto chahiye". You can also tap a suggestion or type.

**Talk about anything.** Bolo never gets stuck on one task. Say hi, ask the time, ask for a joke or ask "who is Virat Kohli" and it answers, then picks up where you left off. Change your mind mid-task ("actually I'm craving momos") and it switches; say "cancel" any time to start over. In Chrome with built-in on-device AI, open questions are answered by that model; otherwise Bolo uses quick offline replies and Wikipedia.

**Rides.** Bolo compares cab, auto and bike options across Uber, Rapido and Ola. If it's urgent, it puts the fastest pickup first; otherwise it picks the cheapest you're comfortable with. Give it an arrival time and it tells you when to leave. Say "the cheapest one" or "Ola" to switch, and "yes" to book.

**Your usuals.** "Order my usuals from Blinkit" builds your regular basket, shows it for a quick check, compares the full price including fees on Blinkit, Zepto and Instamart, and suggests a change if you had the same vegetable last week. Say "add paneer" or "remove eggs" to edit by voice.

**Cravings.** "I'm craving spring rolls" finds options across Swiggy and Zomato with delivery included, marking the cheapest and fastest.

**Medicines.** "Reorder my medicine" remembers what you take and compares Tata 1mg, PharmEasy and Apollo 24|7.

**It gets to know you.** Bolo remembers your home, college or office, bike preference, usual groceries and regular medicines, so it asks fewer questions each time.

| Your usuals |
| --- |
| ![Usuals basket](screenshots/6-usuals.png) |

## Prototype status

This is a working prototype of the experience. Prices and times are estimates, and no real booking or payment is made; the confirmation screen links to the real app to finish. The next step is connecting the official AI ordering servers that Swiggy, Zomato and Zepto have opened to developers, and applying for ride-booking access from Uber and Ola.

## Privacy

Your profile and history stay in your browser's local storage. Bolo has no server and no account. Voice recognition uses your browser's built-in speech service.

## Run it

No build step. Open `index.html` in Chrome, or serve the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. The microphone needs `localhost` or HTTPS.

## Tech

Plain HTML, CSS and JavaScript; Web Speech API for speech recognition and text-to-speech; a slot-filling conversation engine; a service worker so it installs to your phone's home screen; hosted on GitHub Pages.

## Disclaimer

Bolo is an independent student project and is not affiliated with any of the apps it names.

## License

MIT
