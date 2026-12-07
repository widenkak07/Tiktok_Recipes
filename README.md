# TikTok Recipe Saver (Android / Kotlin)

A lightweight Android app built quickly for personal convenience (a pet project) so recipes saved on TikTok don't get lost in the void. Paste a video link — if the description contains a recipe, the app extracts it, adds a card to your list, and saves it along with the ingredients, step-by-step instructions, source link, and space for personal notes.

## Features

* **Import recipes from TikTok links** – paste a video URL to check and parse the caption for a recipe.
* **Recipe cards** – a clean, scannable list of your saved recipes.
* **Recipe detail view**:
  * ingredient list,
  * step-by-step instructions ("how to make"),
  * link back to the original TikTok video,
  * personal notes section (for tweaks, substitutions, serving sizes, etc.).

## Tech Stack

* **Language:** Kotlin
* **Platform:** Android
* *(Fill in as needed: e.g., Jetpack Compose / XML, Room / DataStore / local JSON, Retrofit / Ktor / WebView / scraping)*

## How It Works

1. Paste a TikTok link into the app.
2. The app fetches/parses the video caption and looks for a recipe structure.
3. It creates a new entry and displays it as a card on your list.
4. Tap a card to view ingredients, cooking steps, jump back to the original TikTok, and jot down your own notes.
