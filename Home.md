# Project Manifesto: AI Khmer Input Method (AI-KIM)

> **"Bridging the gap between the complexity of the Khmer script and the speed of the digital age."**



## 1. Executive Summary

**AI-KIM** (Artificial Intelligence Khmer Input Method) is an open-source, cross-platform initiative designed to revolutionize how the Khmer language is written on mobile devices. By leveraging **Kotlin Multiplatform (KMP)** and advanced **Machine Learning (ML)**, AI-KIM provides a unified, intelligent typing experience on both Android and iOS.

Our mission is simple yet ambitious: **To make typing in Khmer as fast, fluid, and accurate as typing in English.**

We achieve this by moving away from the rigid, mechanical mapping of traditional keyboards and embracing a **Hybrid AI approach**. We combine a high-speed phonetic input mode (Latin-to-Khmer) with a precision Unicode mode, all underpinned by a context-aware engine that corrects grammar, fixes orthography, and predicts user intent in real-time. This is not just a keyboard; it is a linguistic preservation tool designed to reverse the trend of "Khmer-lish" and restore the Khmer script to its rightful place in digital communication.



## 2. The Problem Landscape

To understand why AI-KIM is necessary, we must first deeply analyze the friction points that currently exist for Cambodian digital users. The Khmer language, while beautiful and historically rich, presents unique challenges for modern user interface design.


### 2.1 The "Shift-Key" Fatigue & Cognitive Load

The Khmer alphabet is the largest in the world, consisting of 74 distinct characters (33 consonants, 23 vowels, and 12 independent vowels), plus various diacritics and subscripts.

* **The Hardware Mismatch:** Modern smartphones are designed around the Latin alphabet, which has only 26 letters.
* **The Layering Problem:** Traditional input methods (like the standard *Khmer NiDA* or *Google Keyboard*) attempt to jam these 74+ characters onto a standard screen. The result is a keyboard with multiple "layers." To type a single complex word, a user often has to navigate through a base layer, a "Shift" layer, and sometimes an "Alt" layer.
* **The Consequence:** Typing a complete sentence requires a mental "context switch" every few seconds. This high cognitive load slows down communication drastically. For new users, older generations, or digital immigrants, this complexity acts as a gatekeeper, effectively discouraging them from using their native language online.


### 2.2 The "Phonetic" Trap (Khmer-lish)

Because the standard keyboard is difficult to master, a significant portion of the population—particularly the youth—has adopted a workaround: **"Khmer-lish."**

* **Definition:** Using Latin characters to spell Khmer words phonetically. For example, typing *"sok sabay"* instead of *"សុខសប្បាយ"* (How are you?).
* **The Speed Incentive:** Typing "sok sabay" takes 9 keystrokes on a single layer. Typing "សុខសប្បាយ" on a traditional keyboard might take 10+ keystrokes across two or three different layers. The path of least resistance wins.
* **The Cultural Erosion:** While practical, Khmer-lish is an imprecise tool. It strips the language of its depth, tone, and etymology. It creates ambiguity (is "kor" referring to "neck" ក or "mute" គ?). Over time, this habit creates a generation that is functionally literate in speaking Khmer but increasingly uncomfortable writing it.


### 2.3 The Orthography Crisis

Casual digital communication encourages shortcuts. In English, this might look like "u" instead of "you." In Khmer, however, these shortcuts often violate the fundamental rules of the language (Orthography).

* **The Silent Letter Issue:** Words like **សង្សារ** (Sweetheart/Lover) end with a silent 'r' (រ). In casual typing, users often drop the silent letter because it adds keystrokes, resulting in **សង្សា**.
* **The Impact:** When these errors are repeated millions of times in chat apps and social feeds, they begin to look "correct" to the untrained eye. We are witnessing a degradation of the written standard, where the correct spelling looks "formal" or "old-fashioned," and the incorrect spelling becomes the de facto standard.


### 2.4 Grammatical Context Blindness

Current keyboards are "dumb" input devices. They output exactly what is typed, regardless of grammatical correctness. The most pervasive example in Khmer is the confusion between homophones:

* **ដែល (Dael):** A relative pronoun meaning "which," "that," or "who."
* **ដែរ (Dae):** An adverb/particle meaning "also" or "too."
* **The Error:** Because they sound nearly identical in rapid speech, users frequently swap them. A user might type "The person *too* I know" (មនុស្ស *ដែរ* ខ្ញុំស្គាល់) instead of "The person *who* I know" (មនុស្ស *ដែល* ខ្ញុំស្គាល់). Existing keyboards do nothing to prevent this, cementing the error in the user's mind.



## 3. The Solution: A Hybrid AI Ecosystem

AI-KIM is not just a keyboard layout; it is a smart input engine. We solve the problems above by rethinking *how* input is captured and processed.


### 3.1 The Hybrid Input Architecture

We acknowledge that one size does not fit all. AI-KIM introduces a seamless toggle between two distinct input modes, allowing the user to choose the right tool for the job.

#### Mode A: The Phonetic Speed Layer (Latin-to-Khmer)

This is the default mode for 90% of daily communication. It allows users to leverage their existing muscle memory of the QWERTY layout to generate Khmer script.

* **How it works:** The user types phonetically using Latin characters.
* **Example:** The user types `s-r-o-k`.
* **The Engine:** The system queries its local database, processes the phonemes, and instantly presents candidates: `ស្រុក` (Village/District), `ស្រក` (Recede), etc.
* **The Benefit:** The user never leaves the "home row." There is no shift key, no layer switching, and no hunting for obscure subscript keys. Typing becomes fluid and fast.

#### Mode B: The Unicode Precision Layer

For moments when phonetic input is insufficient—such as typing a rare Pali loanword, a specific personal name, or a technical term not yet in our dictionary—the user can toggle to the Standard Khmer Unicode layout.

* **Why we need it:** Pure phonetic systems fail when the user encounters a word they know how to write but don't know how to spell phonetically, or when the word is brand new.
* **Integration:** This mode is always one tap away, ensuring the user is never "stuck" if the AI fails to predict their intent.


### 3.2 The Intelligence Engine (AI & ML)

At the heart of AI-KIM is a sophisticated prediction engine powered by **TensorFlow Lite**.

#### Local & Global Prediction

Prediction is the key to efficiency. If the system knows what you are going to say, you don't have to type it.

* **Local Learning:** The app learns from *you*. If you frequently type specific slang or use a nickname for your spouse, the local model upweights those tokens. This data never leaves your device.
* **Global Intelligence:** We aggregate anonymized typing data (N-grams) from the community to build a "Global Language Model." This model understands general Khmer sentence structures. It knows that after the word "សូម" (Please), the word "ជួយ" (Help) or "អរគុណ" (Thank you) is statistically likely to follow.

#### The "Fat Finger" Typo Corrector

On a small mobile screen, precision is difficult.

* **The Algorithm:** AI-KIM uses a "Neighbor Key" algorithm. It understands the physical geometry of the QWERTY keyboard.
* **Scenario:** You want to type `sut` (to get `សួរ`). You accidentally hit `s-u-t` because 't' is right next to 'r'.
* **The Fix:** A standard dictionary would return nothing for "sut". AI-KIM sees "sut", checks the neighbors of the final 't', finds 'r', and suggests `សួរ` as if you had typed it perfectly.



## 4. Social & Linguistic Impact

This project is driven by a belief that technology should preserve culture, not erode it. By enhancing the input experience, we aim to achieve four major social impacts.

### 4.1 Reclaiming Digital Communication (The Efficiency Shift)

The primary reason users switch to English or "Khmer-lish" is **friction**. Humans are efficient creatures; we choose the path of least resistance.

* **The Impact:** By making Khmer typing as fast as English typing via our Phonetic Mode, we remove the "friction penalty" associated with the native script. When it is no longer "hard" to type in Khmer, users will naturally return to it. We are removing the technological barrier that forces users to abandon their language for the sake of speed.

### 4.2 Elevating Orthographic Precision

We are facing a generation where "close enough" spelling is becoming the norm. AI-KIM acts as a guardian of the language's integrity.

* **The Impact:** By implementing strict dictionary validation, we ensure that the output is always spelled correctly. When a user types `songsa` (phonetic), the system *only* offers **សង្សារ** (correct spelling with the silent 'r'). The user gets the speed they want, but the language gets the respect it deserves. We effectively stop the propagation of simplified, incorrect spellings.


### 4.3 Standardizing Digital Literacy

Education doesn't just happen in the classroom; it happens in the millions of messages we send every day.

* **The Impact:** Our Contextual Grammar Engine (fixing `ដែរ` vs `ដែល`) acts as a passive, always-on tutor. Users who habitually make this grammatical error will see the system auto-correcting it based on context. Over time, this reinforces the correct grammatical rules subconsciously. We are using the keyboard to teach millions of users proper Khmer grammar without them ever opening a textbook.

### 4.4 Preserving Khmer Identity

Language is the foundation of identity. If the Khmer script disappears from our screens, it begins to disappear from our minds.

* **The Impact:** By building a world-class, modern input experience, we signal that the Khmer language is compatible with the future. We empower users to express their full range of emotions, technical thoughts, and casual banter in their own script, ensuring that the digital identity of Cambodia remains distinctly Khmer.



## 5. Technical Philosophy

AI-KIM is built on modern engineering principles designed for longevity, maintainability, and privacy.

### 5.1 Cross-Platform Consistency (Kotlin Multiplatform)

Historically, Android and iOS apps are built by different teams, leading to fragmented experiences. The Android keyboard might have great prediction, while the iOS one lags behind.

* **Our Approach:** We use **Kotlin Multiplatform (KMP)** to share the "Business Logic" layer. The prediction algorithms, the dictionary lookups, the grammar rules, and the "fat finger" logic are written *once* in Kotlin.
* **The Benefit:** This shared core is compiled into a native library for Android and a native Framework for iOS. This ensures that any improvement to our AI model is instantly available to users on both platforms. It reduces our maintenance burden and guarantees a consistent quality of service.

### 5.2 Privacy by Design

Keyboards are sensitive. They process passwords, personal messages, and financial data.

* **Local First:** AI-KIM performs all logic **on-device**. Your keystrokes are processed by the local CPU and checked against the local SQLite database.
* **Federated Learning:** For our "Global Prediction" features, we do not upload your text. We use a privacy-preserving technique where only anonymized, aggregated mathematical weights (n-gram counts) are synced. We never see what you type; we only see aggregate mathematical patterns of language usage.

### 5.3 Open Source & Community Driven

This project is not owned by a corporation; it is owned by the community.

* **Transparency:** Our code is open for audit. Anyone can verify that we are not logging keystrokes.
* **Crowdsourcing:** Language evolves. New slang terms emerge every day. We provide a mechanism for the community to submit Pull Requests to our dictionary, ensuring AI-KIM stays current with the streets of Phnom Penh.



## 6. Roadmap: The Path Forward

We are currently in **Phase 1 (Foundation)**, but our vision extends far into the future.

### Phase 1: The Core (Current)

* [x] Establish the Kotlin Multiplatform project structure.
* [ ] Port the legacy SQLite dictionary and "Neighbor Key" logic to the shared module.
* [ ] Build the basic Android `InputMethodService` UI.
* [ ] Build the basic iOS `UIInputViewController` UI.

### Phase 2: The Intelligence (Next)

* [ ] Implement the "Phonetic vs. Unicode" toggle switch.
* [ ] Train the `ដែរ` vs `ដែល` Contextual Grammar Model.
* [ ] Integrate TensorFlow Lite for next-word prediction.
* [ ] Release Alpha builds to internal testers.

### Phase 3: The Global Ecosystem (Future)

* [ ] Launch the "Community Dictionary" portal for word submissions.
* [ ] Deploy the Serverless backend for Global Prediction model syncing.
* [ ] Public Beta launch on Google Play Store and Apple TestFlight.



## 7. How to Join the Movement

We cannot do this alone. We need the brightest minds in the Khmer developer community to help us build this future.

### For Developers

* **Android/Kotlin:** Help us refine the UI and optimize the KMP integration.
* **iOS/Swift:** We need experts in `UIKit` and custom keyboard extensions to ensure a smooth iOS experience.
* **C++/ML:** Help us optimize the TensorFlow Lite models for low-latency inference.

### For Linguists & Data Enthusiasts

* We need help curating the dictionary.
* We need datasets of clean Khmer text to train our grammar models.

### Get Started

1. **Fork** this repository.
2. Read the **[Contribution Guidelines]** (Link to wiki page).
3. Check the **[Issues]** tab for tickets labeled `good first issue`.
4. Join our **Discord/Telegram** community (Link).



> **"Language is the roadmap of a culture. It tells you where its people come from and where they are going."**
> Let's ensure the Khmer language is going forward, together.



### Citations

*  "Modern social networking and the internet... input method is indispensable."
*  "Based on pinyin input method... user only needs to input Latin word... system solved homonym click rate... and typos."
*  "Kampuchea language is the most widely used language in the world [by alphabet size]... necessary to use a key on a keyboard to type a letter."
*  "People in Kampuchea tend to use English phonetic symbols... instead of input to communicate."
*  "Shift key, alt key... such typing effect is very low... inconvenient to remember."
*  "Private final String row1 = 'qwertyuiop'..." (Neighbor Key Logic).