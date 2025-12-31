## 1. Phonetic Mapping & "Fat Finger" Correction

**Goal:** Map user input (Latin) to Khmer candidates, accounting for typos.

* **Data Structure:** A **Trie** (Prefix Tree) is used for the dictionary to allow fast prefix searching (e.g., "sro" matches "srok", "srey").
* **Neighbor Key Algorithm:**
If an exact lookup fails, the system generates "fuzzy" query variations based on QWERTY adjacency.


* *Input:* `sua` (User meant `sue` -> `សួរ`)
* *Logic:*
1. User typed 'a'.
2. System checks neighbors of 'a': {q, w, s, z}.


3. System queries database for `suq`, `suw`, `sus`, `suz`.
4. `sue` (neighbor of `w`/`r`?) is found as a high-frequency match.


* *Result:* `សួរ` is shown as a candidate.



## 2. AI/ML Word Prediction (N-Gram Model)

**Goal:** Predict the *next* word before the user types it.

* **Model:** A Back-off N-Gram Model (Bigram & Trigram).
* **Storage:**
* **Table:** `ngrams_table`
* **Columns:** `context_hash` (hash of previous 2 words), `next_word`, `probability`.


* **Hybrid Prediction:**
1. **Check Local:** Query local user DB for next-word probability.
2. **Check Global:** If local confidence is low, query the pre-shipped Global Model (compressed).
3. **Merge:** Weighted average of probabilities.



## 3. Grammar Correction: `ដែរ` vs `ដែល`

**Goal:** Fix the most common grammatical error in written Khmer.

* **Linguistic Rule:**
* **`ដែល` (Dael):** Relative Pronoun (that/which/where/who). Used to introduce a relative clause.
* *Pattern:* `Noun` + `ដែល` + `Verb/Adjective` (e.g., មនុស្សដែលខ្ញុំស្គាល់ - "Person **who** I know").


* **`ដែរ` (Dae):** Adverb/Particle (also/too). Used at the end of a clause or after a verb.
* *Pattern:* `Subject` + `Verb` + `ដែរ` (e.g., ខ្ញុំទៅដែរ - "I go **too**").




* **Correction Algorithm:**
The system runs a lightweight **Part-of-Speech (POS) Tagger** on the current sentence buffer.
```kotlin
fun correctDaeDael(previousWord: String, currentInput: String): String {
    val prevPos = getPOS(previousWord) // e.g., NOUN, VERB

    // Rule 1: If previous word is a NOUN or PRONOUN, user likely means "that/which" (ដែល)
    if (prevPos == POS.NOUN && currentInput == "dae") {
         return "ដែល" // Auto-correct to Relative Pronoun
    }

    // Rule 2: If previous word is a VERB or end of sentence, user likely means "too" (ដែរ)
    if (prevPos == POS.VERB && currentInput == "dael") {
         return "ដែរ" // Suggest correction to Adverb
    }

    return currentInput // No change
}

```