## 1. High-Level Architecture (Kotlin Multiplatform)

To minimize code duplication and ensure identical prediction logic, we use **Kotlin Multiplatform (KMP)**. The complex linguistic processing lives in a "Shared Core" module, which is compiled into a `.aar` for Android and a `.framework` for iOS.

**Architecture Diagram:**

```mermaid
graph TD
    subgraph ios ["iOS (Native)"]
        UI_iOS["UIInputViewController (Swift)"]
        Render_iOS["Custom Keyboard Layout"]
    end

    subgraph android ["Android (Native)"]
        UI_And["InputMethodService (Kotlin)"]
        Render_And["Compose/XML Layout"]
    end

    subgraph shared ["Shared Core (Kotlin Multiplatform)"]
        Logic["Input Logic Engine"]
        Dict["SQLite / Room DB"]
        Algo["Spelling & Grammar Algos"]
        ML["TFLite Model Wrapper"]
    end

    UI_iOS --> Logic
    UI_And --> Logic
    Logic --> Dict
    Logic --> Algo
    Logic --> ML
```

## 2. Platform Specifics

### **Android Implementation**

* **Language:** Kotlin.
* **Framework:** Android IMF (`InputMethodService`).
* **ML Engine:** TensorFlow Lite (Native).
* **Database:** Room (SQLite) with FTS4 (Full-Text Search) for fast phonetic lookups.



### **iOS Implementation**

* **Language:** Swift.
* **Framework:** `UIInputViewController` (Custom Keyboard Extension).
* *Constraint:* iOS keyboard extensions have a strict 50MB memory limit. The shared core must be optimized for low memory footprint.


* **Integration:** The KMP shared module is imported as a CocoaPod or Swift Package.

### 3. Server-Side (Global Intelligence)

* **Architecture:** Serverless functions (AWS Lambda or Google Cloud Functions) to handle stateless prediction requests.
* **Sync Protocol:** "Federated-Lite." Devices send anonymized *n-gram* frequencies (not full text) to the server. The server aggregates these counts to update the global weightings and distributes a compact `.tflite` or SQLite update back to clients.
