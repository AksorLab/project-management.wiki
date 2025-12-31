## Phase 1: Foundation (Cross-Platform Setup)

* **Task 1:** Initialize Git repository with KMP structure (`androidApp`, `iosApp`, `shared`).
* 
**Task 2:** Port the legacy logic to Kotlin in the `shared` module.


* **Task 3:** Build basic UI skeletons:
* Android: Custom View extending `InputMethodService`.


* iOS: Storyboard/SwiftUI for `UIInputViewController`.



## Phase 2: Intelligence & Hybrid Input

* **Task 4:** Implement the "Toggle" logic to switch between Phonetic (QWERTY) and Unicode (Khmer Standard) layouts.
* **Task 5:** Implement the `ដែរ` vs `ដែល` grammar rule using a basic look-behind algorithm.
* **Task 6:** Integrate TensorFlow Lite for Android and CoreML for iOS (via KMP wrappers) for next-word prediction.

## Phase 3: Global Ecosystem

* **Task 7:** Build the `Data Collection` service (receiving anonymized N-grams).
* **Task 8:** Train the first "Global Model" using open-source Khmer datasets (e.g., Wikipedia dump, news articles).
* **Task 9:** Release public Beta on Play Store and TestFlight.
