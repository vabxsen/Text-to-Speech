# Text to Speech

A tiny Python script that reads your text aloud, using the voice already on your computer. It works without an internet connection.

## Use it

1. Install [Python](https://www.python.org/downloads/), then the speech library:

   ```bash
   pip install pyttsx3
   ```

2. Download [`Text to Speech.py`](Text%20to%20Speech.py) and open it in any text editor. Put your text between the quotes:

   ```python
   import pyttsx3
   engine = pyttsx3.init()
   engine.say("Hello! This is my computer speaking.")     # Enter your text here
   engine.runAndWait()
   ```

3. Turn your sound on and run it from the folder it's in:

   ```bash
   python "Text to Speech.py"
   ```

On Linux, install eSpeak first, for example with `sudo apt install espeak-ng`.

## Change the voice

Add these lines before `engine.say(...)`:

```python
engine.setProperty("rate", 150)    # Speed, in words per minute
engine.setProperty("volume", 0.8)  # From 0 to 1
```

---

Made by [Vaibhav Sen](https://vabxsen.vercel.app)
