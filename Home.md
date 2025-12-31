# Project Name: AI Khmer Input Method (AI-KIM)

## Introduction

**AI-KIM** is an intelligent, cross-platform input method designed to revolutionize Khmer typing on **Android** and **iOS**. This open-source initiative leverages **Kotlin Multiplatform (KMP)** to share core intelligence between mobile platforms while maintaining native performance, focusing on efficiency, accuracy, and smart grammar correction.

## The Problem

* **Fragmentation:** Khmer users on iOS and Android often have vastly different typing experiences.
* 
**Complexity:** Traditional keyboards require frequent shift-state switching (up to 3 layers) to access the 74+ characters of the Khmer script.


* **Context Blindness:** Standard keyboards cannot distinguish between homophones or context-dependent particles (e.g., `ដែរ` vs `ដែល`), leading to widespread grammatical errors in social media communication.
* 
**Inefficiency:** Typing complex Khmer words letter-by-letter is slow; users often resort to inaccurate English phonetic approximations to communicate faster.



## The Solution: A Hybrid AI System

This project implements a **Hybrid Input System** with a shared intelligence core:

1. 
**Phonetic Mode (Latin):** Rapid input using Pinyin-style phonetics (e.g., typing "srey" → "ស្រី") on a QWERTY layout.


2. 
**Khmer Unicode Mode:** Precision input using the standard Khmer layout for custom names and rare words.


3. **Cross-Platform Core:** A single shared C++/Kotlin library handles prediction and grammar, ensuring consistent behavior on both iPhone and Android.

### Key Features

* **Dual-Platform Support:** Native Android (Kotlin) and iOS (Swift) apps powered by a shared logic core.
* **Contextual Grammar Correction:** Automatically detects and corrects grammatical errors in phrases (e.g., auto-correcting `ដែរ` to `ដែល` based on sentence structure).
* **AI/ML Word Prediction:**
* 
**Local:** Learns from the user's personal style and contact names.


* **Global:** Crowdsourced N-Gram models for state-of-the-art next-word prediction.


* 
**Smart Spelling:** "Fat-finger" detection algorithms that understand the QWERTY layout adjacency to correct typos.