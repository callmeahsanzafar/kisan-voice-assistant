# Kisan Dost (کسان دوست) — Farmer Voice Assistant

A self-contained web app for farmers in Pakistan: ask about weather, mandi
(market) rates and crop care by typing or speaking — in Urdu, Roman Urdu or
English — and get a clear answer in Urdu (with an English toggle).

## Problem

Useful farming information exists, but it is scattered, often in English, and
hard to reach for farmers who prefer speaking Urdu. Kisan Dost shows how a
simple voice-first assistant can answer the most common questions — *mausam
kaisa rahega? gandum ka bhao? kapas kab boen?* — in the farmer's own language.

## Features

- **Ask three ways** — type in Urdu script, Roman Urdu or English, or speak
  via the Web Speech API (`SpeechRecognition`) where available, with a clear
  fallback message where it is not.
- **Intent matching** with Urdu + Roman Urdu + English keyword rules for:
  - **Weather** — a mock 3-day forecast, clearly labelled **SAMPLE**, with the
    data structured like a real weather API response so a live API can plug
    in later (an optional API-key field is included; the key stays in the
    browser and answers remain labelled SAMPLE until a real API is wired in)
  - **Mandi rates** — sample table for wheat, cotton, rice, sugarcane and
    maize with a city selector (Bahawalpur / Multan / Lahore), clearly
    labelled as sample data with its date
  - **Crop advice knowledge base** — 6 crops (wheat, cotton, rice, sugarcane,
    maize, vegetables), each with sowing time, water and fertilizer basics
    in Urdu and English
  - **Fertilizer / pesticide general guidance** with a safety note (gloves,
    mask, label dose, keep children and animals away)
- **Urdu-first answer panel** with an English UI toggle; Urdu renders
  right-to-left.
- **Suggested question chips** so first-time users can tap instead of typing.
- **Honest labelling** — sample/mock data is marked SAMPLE everywhere it
  appears, with a prompt to confirm from local sources before real decisions.

## How to run

No build step, no server, no dependencies.

1. Download or clone this folder.
2. Open `index.html` in any modern browser (double-click it, or drag it into
   the browser). It works from `file://`.
3. Voice questions need a browser with `SpeechRecognition` support (Chrome
   works best) and microphone permission; typing works everywhere.

## Tech stack

- HTML, CSS and vanilla JavaScript in a single `index.html`
- Web Speech API (`SpeechRecognition`) for voice questions
- Rule-based intent matching over Urdu / Roman Urdu / English keywords
- No CDN, no external fonts or images, no backend

## Future scope

- Live weather from a real API (Pakistan Meteorological Department / Open-Meteo)
- Daily mandi rates from an official market source
- More crops, pest/disease identification from photos, and spray schedules
- WhatsApp / IVR voice access for farmers without smartphones
- Location-aware advice (district, soil type, canal vs tube-well)

## Screenshots

_Screenshots placeholder — add screenshots of the Urdu answer panel, mandi
table and crop guidance here._

<!-- ![Urdu answer panel](screenshots/answer.png) -->
<!-- ![Mandi rates](screenshots/mandi.png) -->
