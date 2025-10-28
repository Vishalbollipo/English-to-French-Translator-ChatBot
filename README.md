# English-to-French-Translator-ChatBot

This repository contains the code for a web-based, real-time English-to-French translation chatbot. The application provides a simple chat interface where users can type in English and receive the French translation streamed back with a live "typing" effect.

## 🤖 Model & Technology

This project is built in Python and relies on two key libraries: **Hugging Face `transformers`** for the AI model and **`gradio`** for the web interface.

* **Model:** The core of this translator is the **`Helsinki-NLP/opus-mt-en-fr`** model. This is a highly optimized, pre-trained MarianMT model from the Helsinki-NLP group, specifically designed for English-to-French translation.

* **Technology Stack:**
    * **Hugging Face `transformers`**: This library is used to load and run the translation model. The script specifically uses the `pipeline` function to create an easy-to-use `translation_en_to_fr` task.
    * **`gradio`**: This library is used to instantly create and launch the interactive web UI. The `gr.ChatInterface` component provides the familiar chatbot layout.
    * **`time`**: This standard Python library is used in the streaming function to create the character-by-character typing animation.

---

## 💡 How It Works

The application's logic is simple and effective:

1.  **Load Pipeline**: At startup, the script initializes a `transformers` pipeline, loading the `Helsinki-NLP/opus-mt-en-fr` model for the `"translation_en_to_fr"` task.
2.  **Launch UI**: A `gradio.ChatInterface` is launched, providing the front-end for the user.
3.  **Translate & Stream**: When a user submits an English message:
    * The message is passed to the `translate_stream` function.
    * The `translator` pipeline processes the text and generates the French translation.
    * Instead of returning the full translation at once, the function loops through the translated string, yielding it one character at a time with a short `time.sleep` delay.
    * `gradio` handles this stream, displaying the text as it's received, which creates the "typing" effect.

---

## ⚡ Demo

The `gradio` interface provides a simple chat window.

**Examples:**

* **You:** `Hello, world!`
* **Bot:** `Bonjour, le monde !`

* **You:** `How are you today?`
* **Bot:** `Comment vas-tu aujourd'hui ?`

* **You:** `Please translate this sentence into French.`
* **Bot:** `Veuillez traduire cette phrase en français.`
