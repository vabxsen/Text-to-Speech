# Text to Speech

A tiny Python script that reads your text aloud, using the voice already on your computer. It works without an internet connection.

## Use it

1. Install [Python](https://www.python.org/downloads/), then the speech library:

   ```bash
   pip install pyttsx3
   ```

2. Save this as `speak.py`, with your own text:

   ```python
   import pyttsx3

   engine = pyttsx3.init()
   engine.say("Hello! This is my computer speaking.")  # Your text
   engine.runAndWait()
   ```

3. Run it with your sound on:

   ```bash
   python speak.py
   ```

On Linux, install eSpeak first, for example with `sudo apt install espeak-ng`.

## Change the voice

Add these lines before `engine.say(...)`:

```python
engine.setProperty("rate", 150)    # Speed, in words per minute
engine.setProperty("volume", 0.8)  # From 0 to 1
```

## Where's the code?

The original script, `Text to Speech.py`, is on the [`master` branch](https://github.com/vabxsen/Text-to-Speech/tree/master).

---

Made by [Vaibhav Sen](https://vabxsen.vercel.app)
