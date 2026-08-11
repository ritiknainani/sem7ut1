# Natural Language Processing (NLP) - MU Sem 7 Unit Test 1 (PT-1) Preparation 

> [!NOTE]
> **Exam:** Mumbai University, Computer Engineering (Sem 7)
> **Subject:** Natural Language Processing (NLP)
> **Duration:** 1 Hour | **Marks:** 20 Marks

---

## Part A: Question Bank Analysis & Past Trends

### Exam Format Analysis
*   **Time:** 1 hour
*   **Max Marks:** 20
*   **Typical Pattern:**
    *   Q1 (Compulsory): 2 to 3 sub-questions (5 marks total) - Often Definitions / Short notes.
    *   Q2 & Q3 (Internal Choice): 15 marks each (solve any one). Usually composed of one 10-mark Numerical/Algorithm and one 5-mark Theory question.

### Priority Matrix

| Priority | Question Pattern | Key Topics |
| :--- | :--- | :--- |
| 🔴 **HIGHEST** | **Numerical / Algorithm** | Viterbi Algorithm (HMM), Bigram Probabilities, Porter Stemmer Algorithm |
| 🟠 **HIGH** | **Core Theory + Diagrams** | NLP Phases/Pipeline, FST/FSA in Morphological Parsing, Types of Ambiguities |
| 🟡 **MEDIUM** | **Compare / Contrast** | Stemming vs Lemmatization, Inflectional vs Derivational Morphology |
| 🟢 **STANDARD** | **Short Notes / Concepts** | POS Tagging difficulties, N-gram basics, Free vs Bound Morpheme |

---

## Part B: Complete Answers

### Q1) What is Natural language processing? Explain generic NLP system?

**Definition:**
Natural Language Processing (NLP) is a branch of artificial intelligence (AI) that helps computers understand, interpret, and manipulate human language. It bridges the gap between human communication and computer understanding.

**Generic NLP System:**
A generic NLP system takes raw text or speech as input and processes it through multiple stages to derive meaning, generate a response, or translate it.

> [!IMPORTANT]
> The generic NLP system essentially consists of a **pipeline** of sequential stages.

```mermaid
flowchart TD
    A[Raw Text/Speech Input] --> B[Lexical/Morphological Analysis]
    B --> C[Syntactic Analysis / Parsing]
    C --> D[Semantic Analysis]
    D --> E[Discourse Integration]
    E --> F[Pragmatic Analysis]
    F --> G[Meaning Representation / Output]
```

**Components of Generic System:**
1.  **Input:** Text or speech data.
2.  **Processing Engine:** Consists of rules, lexicons, grammars, and machine learning models (e.g., HMMs, N-grams) to process the input.
3.  **Knowledge Base:** Dictionaries, corpuses, and ontological resources (like WordNet) used by the processing engine.
4.  **Output:** Depending on the application, it could be translated text, extracted entities, sentiment score, or a parsed tree.

---

### Q2) What are the components of NLP?

NLP is primarily divided into two main components:

1.  **Natural Language Understanding (NLU):**
    *   Involves understanding the meaning of the given text.
    *   Takes raw language input and converts it into a machine-readable format.
    *   *Challenges:* Dealing with ambiguities (Lexical, Syntactic, Semantic).
    *   *Tasks:* Word Sense Disambiguation, Sentiment Analysis.

2.  **Natural Language Generation (NLG):**
    *   Involves generating meaningful phrases and sentences in the form of natural language from some internal representation.
    *   It acts as a translator that converts computerized data into natural language representation.
    *   *Stages of NLG:* Text planning (what to say), Sentence planning (how to say it), Text Realization (generating the final text).

---

### Q3) Explain about the phases of Natural Language processing?

The processing of natural language happens in progressive phases.

```mermaid
flowchart LR
    Lex[Lexical/Morphological] --> Syn[Syntactic] --> Sem[Semantic] --> Dis[Discourse] --> Prag[Pragmatic]
```

1.  **Lexical/Morphological Analysis:**
    *   *Definition:* Identifies and analyzes the structure of words.
    *   *Process:* Divides text into paragraphs, sentences, and words (Tokenization). It identifies prefixes, roots, and suffixes.
    *   *Example:* `unhappiness` -> `un-` (prefix), `happy` (root), `-ness` (suffix).
2.  **Syntactic Analysis (Parsing):**
    *   *Definition:* Checks the grammar, word arrangements, and relationships among the words.
    *   *Process:* Reject sentences that violate English rules.
    *   *Example:* "The boy goes to the school" is valid. "School the goes boy to" is rejected.
3.  **Semantic Analysis:**
    *   *Definition:* Extracts the exact dictionary meaning from the text. Checks for meaningfulness.
    *   *Process:* Rejects sentences that make no sense even if grammatically correct.
    *   *Example:* "Hot ice-cream" is syntactically valid but semantically invalid.
4.  **Discourse Integration:**
    *   *Definition:* Interprets meaning based on the context of preceding sentences.
    *   *Process:* Resolves references (like pronouns).
    *   *Example:* "John wanted that. **He** bought it." Here, 'He' refers to John.
5.  **Pragmatic Analysis:**
    *   *Definition:* Derives the purposeful, intended meaning of the text based on real-world knowledge.
    *   *Process:* Determines what the user actually meant versus what was literally said.
    *   *Example:* "Can you pass the salt?" is not a yes/no question about physical ability, but a request to pass the salt.

---

### Q4) Explain challenges and applications of NLP?

**Challenges of NLP:**
1.  **Ambiguity:** Words or sentences having multiple meanings (Lexical, Syntactic, Semantic).
2.  **Context and Pragmatics:** Understanding sarcasm, irony, and idioms which depend heavily on context.
3.  **Synonymy:** Different words meaning the same thing (e.g., big, large, huge).
4.  **Co-reference Resolution:** Determining which noun a pronoun refers to across long paragraphs.
5.  **Language Diversity:** Differences in syntax, grammar, and morphology across Indian Regional Languages (e.g., Hindi is SOV, English is SVO).
6.  **Sloppy Language:** Dealing with typos, grammatical errors, and slang in social media text.

**Applications of NLP:**
1.  **Machine Translation:** Translating text from one language to another (e.g., Google Translate).
2.  **Sentiment Analysis:** Identifying user opinion from text (positive, negative, neutral) - used in product reviews.
3.  **Chatbots / Virtual Assistants:** Siri, Alexa, and customer support bots.
4.  **Information Extraction:** Pulling out specific entities (Names, Dates, Locations) from large documents.
5.  **Text Summarization:** Generating a concise summary of a long article.
6.  **Spell/Grammar Checking:** Tools like Grammarly.

---

### Q5) Explain types of ambiguities and ways to resolve it with examples?

**Definition:** Ambiguity refers to a situation where a sentence or word can be interpreted in more than one way.

**Types of Ambiguity:**

1.  **Lexical Ambiguity:**
    *   *Concept:* A single word has multiple meanings.
    *   *Example:* "I went to the **bank**." (River bank or Financial institution?)
    *   *Resolution:* **Word Sense Disambiguation (WSD)** using context. If the next word is "to deposit money", it resolves to a financial institution.

2.  **Syntactic Ambiguity (Structural):**
    *   *Concept:* A sentence can be parsed in multiple grammatical structures, leading to different meanings.
    *   *Example:* "I saw the man with the telescope." (Did I have the telescope, or did the man have the telescope?)
    *   *Resolution:* **Probabilistic Parsing**. Using statistical models (like PCFG) to find the most probable parse tree based on training data.

3.  **Semantic Ambiguity:**
    *   *Concept:* The sentence is grammatically clear, but the meaning in the real world is confusing.
    *   *Example:* "Every student loves a teacher." (Do they all love the *same* teacher, or does *each* student love their *own* teacher?)
    *   *Resolution:* **Semantic Role Labeling** and deep knowledge representation.

4.  **Pragmatic/Referential Ambiguity:**
    *   *Concept:* Occurs when pronouns cannot be mapped to a specific noun easily.
    *   *Example:* "The boy told his father the truth. **He** was upset." (Who was upset? The boy or the father?)
    *   *Resolution:* **Anaphora Resolution / Co-reference Resolution** techniques.

---

### Q6) What is the output of Morphological Analysis for Regular Verb, Irregular Verb, Singular noun, Plural noun.

Morphological analysis breaks words into their root/lemma and grammatical features (tags).

| Word Type | Input Word | Output of Morphological Analysis | Explanation |
| :--- | :--- | :--- | :--- |
| **Regular Verb** | `walked` | `walk + V + Past` | Root "walk" + Verb tag + Past Tense |
| **Irregular Verb** | `caught` | `catch + V + Past` | Root maps to "catch" + Verb + Past Tense |
| **Singular Noun** | `cat` | `cat + N + Sg` | Root "cat" + Noun tag + Singular |
| **Plural Noun** | `geese` | `goose + N + Pl` | Root maps to "goose" + Noun tag + Plural |

---

### Q7) What is the significance of FSA in morphological analysis?

**Definition:** A Finite State Automaton (FSA) is a computational model consisting of a finite number of states and transitions between them, used to recognize regular languages.

**Significance in Morphological Analysis:**
1.  **Word Recognition:** FSA acts as a morphological recognizer. It can verify whether an input string is a valid word in a language based on a lexicon.
2.  **Morphotactics Modeling:** It rules how morphemes can be ordered. For example, an FSA can enforce that a plural suffix `-s` can only attach to a noun stem, not a verb stem.
3.  **Efficiency:** FSA lookups are extremely fast ($O(N)$ time complexity where N is the length of the word).
4.  **Limitations:** Standard FSA can only *recognize* words. They cannot produce the internal structure or parse the word (which requires FST).

```mermaid
stateDiagram-v2
    [*] --> q0
    q0 --> q1: c
    q1 --> q2: a
    q2 --> q3: t
    q3 --> q4: s
    q3 --> [*]: (Accept 'cat')
    q4 --> [*]: (Accept 'cats')
```

---

### Q8) Explain Role of FST in Morphological Parsing with an example

**Definition:** A Finite State Transducer (FST) is an extension of an FSA that has two tapes: an input tape and an output tape. It maps a string from one set of symbols to a string from another set.

**Role in Morphological Parsing:**
While an FSA only says "Yes/No" to whether a word is valid, an **FST translates the surface form of a word into its lexical (parsed) form**.

*   **Surface Level (Input):** The actual spelling of the word (e.g., `cats`).
*   **Lexical Level (Output):** The root word plus morphological features (e.g., `cat + N + Pl`).

**Example: Parsing the word "cats"**
*   **FST Transitions:** $q_0 \xrightarrow{c:c} q_1 \xrightarrow{a:a} q_2 \xrightarrow{t:t} q_3 \xrightarrow{s:+N+Pl} q_4$
*   Input tape reads: `c a t s`
*   Output tape writes: `c a t +N +Pl`

> [!TIP]
> FSTs are bidirectional.
> - Recognition (Parsing): Surface -> Lexical (cats -> cat +N +Pl)
> - Generation: Lexical -> Surface (cat +N +Pl -> cats)

---

### Q9) Explain pre-processing steps generally used in NLP.

Before feeding text into ML models, raw text must be cleaned and structured.

1.  **Tokenization:** Breaking text into smaller units (tokens) like sentences or words.
    *   *Input:* "NLP is fun!"
    *   *Output:* `["NLP", "is", "fun", "!"]`
2.  **Lowercasing:** Converting all text to lowercase to maintain uniformity (so "Cat" and "cat" are treated identically).
3.  **Stop-word Removal:** Removing highly common words that carry little meaning (e.g., "is", "the", "and").
4.  **Stemming / Lemmatization:** Reducing words to their base or root form. (e.g., "running" -> "run").
5.  **Punctuation/Special Character Removal:** Stripping out symbols that do not contribute to meaning.
6.  **Part of Speech (POS) Tagging:** Assigning grammatical categories (Noun, Verb, Adjective) to each token.

---

### Q10) Compare Stemming and lemmatization?

| Feature | Stemming | Lemmatization |
| :--- | :--- | :--- |
| **Definition** | Heuristic process that cuts off the ends of words to find the root. | Vocabulary and morphological analysis-based process to find the dictionary base form. |
| **Output** | May result in a non-dictionary word (Stem). | Always results in a valid dictionary word (Lemma). |
| **Speed** | Very Fast (Rule-based). | Slower (Requires dictionary lookup). |
| **Context** | Operates on a single word without context. | Considers context and POS tags. |
| **Example (Caring)** | `caring` $\rightarrow$ `car` (Meaning lost) | `caring` $\rightarrow$ `care` |
| **Example (Better)** | `better` $\rightarrow$ `better` (Fails) | `better` $\rightarrow$ `good` |
| **Algorithm** | Porter Stemmer, Snowball Stemmer. | WordNet Lemmatizer. |

---

### Q11) Explain Porter Stemmer algorithm in detail

**Definition:**
The Porter Stemmer is a widely used, lexicon-free, rule-based stemming algorithm for English. It relies on sequential rules to strip suffixes from words.

**Key Concept:**
Words are treated as combinations of consonants (C) and vowels (V).
A word has the form: `[C](VC)^m[V]` where `m` is the **measure** of the word (number of vowel-consonant sequences).

**Algorithm Structure:**
It consists of 5 phases applied sequentially. Each phase has a set of rules of the form:
`(Condition) S1 -> S2` (If condition matches, replace suffix S1 with S2).

**The 5 Steps:**
1.  **Step 1:** Handles plurals and past participles.
    *   `SSES -> SS` (caresses -> caress)
    *   `IES -> I` (ponies -> poni)
    *   `SS -> SS` (caress -> caress)
    *   `S -> ` (cats -> cat)
    *   Also handles `-ing` and `-ed` (motoring -> motor).
2.  **Step 2:** Reduces double suffixes to single suffixes (if m > 0).
    *   `ATIONAL -> ATE` (relational -> relate)
    *   `IZATION -> IZE` (modernization -> modernize)
3.  **Step 3:** Deals with suffixes like `-ic`, `-full`, `-ness` (if m > 0).
    *   `ICATE -> IC` (triplicate -> triplic)
    *   `FUL -> ` (hopeful -> hope)
4.  **Step 4:** Removes suffixes like `-ant`, `-ence` based on measure (if m > 1).
    *   `EMENT -> ` (replacement -> replac)
5.  **Step 5:** Removes final `-e` and cleans up.
    *   If `m > 1`, remove `-e` (probate -> probat)
    *   If word ends in double consonant (like `ll`), remove one (controll -> control).

---

### Q12) Illustrate Inflectional and derivational morphology with an example?

**Morphology** is the study of the internal structure of words. It is divided into two types:

**1. Inflectional Morphology:**
*   **Definition:** Modifies a word to express different grammatical categories (like tense, mood, person, number) **without changing its core meaning or Part of Speech (POS)**.
*   **Characteristics:** Creates variations of the *same* word.
*   **Example (Nouns):** `Cat` (Singular) + `s` -> `Cats` (Plural). POS remains Noun.
*   **Example (Verbs):** `Walk` (Present) + `ed` -> `Walked` (Past). POS remains Verb.

**2. Derivational Morphology:**
*   **Definition:** Adds affixes to a root word to create a **new word with a new meaning**, and often **changes the Part of Speech (POS)**.
*   **Characteristics:** Derives entirely new words.
*   **Example (POS change):** `Teach` (Verb) + `er` -> `Teacher` (Noun).
*   **Example (Meaning change):** `Happy` (Adjective) + `un` -> `Unhappy` (Adjective, but antonym meaning).

---

### Q13) Explain Affixes and types of Affixes

**Definition:** An affix is a bound morpheme (a unit of meaning) that is attached to a word stem/root to form a new word or express a grammatical function. Affixes cannot stand alone.

**Types of Affixes:**

1.  **Prefix:**
    *   Attached at the **beginning** of the root word.
    *   *Example:* `un-` + `happy` = `unhappy`, `re-` + `do` = `redo`.
2.  **Suffix:**
    *   Attached at the **end** of the root word.
    *   *Example:* `read` + `-able` = `readable`, `quick` + `-ly` = `quickly`.
3.  **Infix:**
    *   Inserted **inside** the root word itself (rare in English, common in languages like Tagalog).
    *   *Example (Colloquial English):* `abso-blooming-lutely`.
4.  **Circumfix:**
    *   Attached to **both the beginning and the end** of a root simultaneously (found in German).
    *   *Example (German):* `ge-` + `mach` + `-t` = `gemacht` (made).

---

### Q14) What is a regular expression? What is significance in word level analysis

**Definition:** A Regular Expression (Regex) is a sequence of characters that forms a search pattern. It is an algebraic notation for characterizing a set of strings.

**Significance in Word Level Analysis (Lexical Analysis):**
1.  **Tokenization:** Regex patterns are used to split text by spaces, punctuation, or specific delimiters to extract tokens.
2.  **Morphological Parsing:** Regex helps in identifying and stripping affixes. (e.g., `/(.*)ing$/` matches words ending in 'ing').
3.  **Pattern Matching:** Identifying specific entities like email addresses, phone numbers, or URLs in a corpus.
4.  **Corpus Cleaning:** Removing unwanted HTML tags, numbers, or special characters rapidly.

*Example:* `^[A-Z][a-z]*$` can identify capitalized words (Proper nouns) in word-level analysis.

---

### Q15) Difference between free and bound morpheme?

| Feature | Free Morpheme | Bound Morpheme |
| :--- | :--- | :--- |
| **Definition** | A morpheme that can stand alone as an independent word with meaning. | A morpheme that cannot stand alone; it must be attached to another morpheme. |
| **Role** | Acts as the root or stem of the word. | Acts as an affix (prefix, suffix). |
| **Meaning** | Carries the primary semantic meaning. | Modifies the meaning or grammatical function of the root. |
| **Examples** | `book`, `happy`, `run` | `-s`, `un-`, `-ed`, `-ing` |
| **In a word (Unhappiness)** | `happy` is the free morpheme. | `un-` and `-ness` are bound morphemes. |

---

### Q16) Explain following Terms:

1.  **Free and Bound Morpheme:**
    *   *(See Q15 above)*. Free morphemes stand alone (e.g., `play`). Bound morphemes must attach to other morphemes (e.g., `-er` in `player`).
2.  **Morphotactics:**
    *   **Definition:** The set of rules governing the allowable sequences of morphemes in a given language. It dictates which morphemes can be attached to which stems and in what order.
    *   *Example:* In English, the plural suffix `-s` can attach to nouns (cats), but not verbs. The suffix `-ize` turns a noun into a verb (modern -> modernize).
3.  **Orthographic Rule:**
    *   **Definition:** Rules that dictate spelling changes that occur when morphemes are combined.
    *   *Example (Consonant doubling):* `run` + `ing` -> `running` (the 'n' is doubled).
    *   *Example (E-deletion):* `make` + `ing` -> `making` (the silent 'e' is dropped).

---

### Q17) Explain Hidden Markov model for POS based tagging? What are the limitations of the HMM model?

**Hidden Markov Model (HMM) for POS Tagging:**
HMM is a stochastic, generative model used to assign the most likely sequence of Part-Of-Speech tags to a sequence of words.
*   **Observation Sequence ($O$):** The sequence of words in the sentence (visible).
*   **State Sequence ($S$):** The sequence of POS tags (hidden).

The goal is to find the tag sequence $T$ that maximizes the probability $P(T|W)$ for a given word sequence $W$. Using Bayes' rule, this is equivalent to maximizing:
$P(T) \times P(W|T)$

HMM relies on two probabilities:
1.  **Transition Probability $P(t_i | t_{i-1})$:** The probability of a tag occurring given the previous tag (e.g., probability of a Noun following an Adjective).
2.  **Emission Probability $P(w_i | t_i)$:** The probability of a word being generated by a specific tag (e.g., probability of the word "book" given the tag Noun).

The **Viterbi Algorithm** is used to decode the HMM and find the most probable hidden state sequence efficiently.

**Limitations of HMM:**
1.  **Markov Assumption:** It assumes the next tag only depends on the *immediately preceding* tag (Bigram assumption). It ignores long-range dependencies in complex sentences.
2.  **Out-of-Vocabulary (OOV) Words:** It struggles with words not seen during training because their emission probability is zero. (Requires smoothing techniques).
3.  **Generative Nature:** It models the joint probability $P(W, T)$, which can be less accurate than discriminative models (like CRFs) that directly model conditional probability $P(T|W)$ using broader features.

---

### Q18) Explain n-gram language model and its application?

**Definition:**
An N-gram language model is a probabilistic model that predicts the next word in a sequence based on the history of previous $(N-1)$ words.
*   **Unigram (1-gram):** Predicts word independently. $P(w_i)$
*   **Bigram (2-gram):** Predicts word based on the 1 previous word. $P(w_i | w_{i-1})$
*   **Trigram (3-gram):** Predicts word based on 2 previous words. $P(w_i | w_{i-2}, w_{i-1})$

**Formula (Markov Assumption for Bigrams):**
$P(w_1, w_2, ..., w_n) \approx \prod_{i=1}^{n} P(w_i | w_{i-1})$
where $P(w_i | w_{i-1}) = \frac{Count(w_{i-1}, w_i)}{Count(w_{i-1})}$

**Applications:**
1.  **Speech Recognition:** Resolving ambiguities by predicting which word sequence is more likely.
2.  **Machine Translation:** Ensuring the generated translated sentence sounds natural in the target language.
3.  **Predictive Text / Autocomplete:** Suggesting the next word while typing on a smartphone keyboard.
4.  **Spell Checking:** Contextual spell checking (e.g., correcting "piece of cake" instead of "peace of cake").

---

> [!CAUTION]
> **EXAM TIP: HMM Viterbi numerical is CONFIRMED as the only numerical coming. Master this section thoroughly — show every step, draw the trellis table, and clearly state the backtracking path.**

### Q19) Numericals — HMM & Viterbi (MOST IMPORTANT)

---

#### 🔴 How to Solve ANY Viterbi Problem (Master Template)

**The Viterbi Algorithm** finds the most likely sequence of hidden states (POS tags) given a sequence of observations (words).

**Formula at each step:**

$$V_t(j) = \max_{i} \left[ V_{t-1}(i) \times A(i \rightarrow j) \right] \times B(j, O_t)$$

Where:
- $V_t(j)$ = Viterbi probability of state $j$ at time $t$
- $A(i \rightarrow j)$ = Transition probability from state $i$ to state $j$
- $B(j, O_t)$ = Emission probability of observation $O_t$ from state $j$
- **Backpointer** = store which state $i$ gave the maximum (for traceback)

**Steps:**
1. **Initialize:** $V_1(j) = \pi(j) \times B(j, O_1)$ for all states $j$
2. **Recurse:** For each subsequent word, compute $V_t(j)$ using above formula for ALL states
3. **Terminate:** Pick the state with highest $V_T$ at the last time step
4. **Backtrace:** Follow backpointers from last to first to get the tag sequence

```mermaid
flowchart LR
    subgraph "Viterbi Algorithm Flow"
        I["Initialize<br/>V₁(j) = π(j) × B(j,O₁)"] --> R["Recurse<br/>V_t(j) = max[V_{t-1}(i) × A(i→j)] × B(j,O_t)"]
        R --> T["Terminate<br/>Pick max V_T(j)"]
        T --> B["Backtrace<br/>Follow backpointers ← ← ←"]
    end
```

---

#### Q19a) Viterbi Algorithm — "the light book"

**Given:**
- Sentence: **the light book** (3 words)
- Tags: DT, NN, VB, JJ (4 states)
- Initial Probability (π): DT=0.45, NN=0.29, VB=0.01, JJ=0.25

**Transition Matrix A:**

| From \ To | DT | NN | VB | JJ |
|---|---|---|---|---|
| **DT** | 0 | 0.5 | 0.00001 | 0.60 |
| **NN** | 0 | 0.2 | 0.30 | 0.002 |
| **VB** | 0 | 0.3 | 0.10 | 0 |
| **JJ** | 0 | 0.2 | 0.001 | 0 |

**Emission Matrix B:**

| Tag | the | light | book |
|---|---|---|---|
| **DT** | 0.30 | 0 | 0 |
| **NN** | 0.1 | 0.003 | 0.003 |
| **VB** | 0 | 0.06 | 0.01 |
| **JJ** | 0 | 0.002 | 0 |

---

**STEP 1: Initialization — Word 1: "the"**

$V_1(j) = \pi(j) \times B(j, \text{"the"})$

| State | π(j) | × | B(j, "the") | = | V₁(j) | Backpointer |
|---|---|---|---|---|---|---|
| **DT** | 0.45 | × | 0.30 | = | **0.1350** | — |
| **NN** | 0.29 | × | 0.10 | = | **0.0290** | — |
| **VB** | 0.01 | × | 0.00 | = | **0** | — |
| **JJ** | 0.25 | × | 0.00 | = | **0** | — |

---

**STEP 2: Recursion — Word 2: "light"**

For each target state $j$, compute: $V_2(j) = \max_i[V_1(i) \times A(i,j)] \times B(j, \text{"light"})$

Only DT and NN have non-zero $V_1$ values (0.135 and 0.029), so only transitions from these matter.

**State DT:** All transitions TO DT = 0, so $V_2(DT) = 0$

**State NN:**
| From | V₁(i) | × | A(i→NN) | = | Path Value |
|---|---|---|---|---|---|
| DT | 0.1350 | × | 0.5 | = | **0.0675** ← MAX |
| NN | 0.0290 | × | 0.2 | = | 0.0058 |

$V_2(NN) = 0.0675 \times B(NN, \text{"light"}) = 0.0675 \times 0.003 = \mathbf{2.025 \times 10^{-4}}$ → Backpointer: **DT**

**State VB:**
| From | V₁(i) | × | A(i→VB) | = | Path Value |
|---|---|---|---|---|---|
| DT | 0.1350 | × | 0.00001 | = | 1.35 × 10⁻⁶ |
| NN | 0.0290 | × | 0.30 | = | **0.0087** ← MAX |

$V_2(VB) = 0.0087 \times B(VB, \text{"light"}) = 0.0087 \times 0.06 = \mathbf{5.22 \times 10^{-4}}$ → Backpointer: **NN**

**State JJ:**
| From | V₁(i) | × | A(i→JJ) | = | Path Value |
|---|---|---|---|---|---|
| DT | 0.1350 | × | 0.60 | = | **0.0810** ← MAX |
| NN | 0.0290 | × | 0.002 | = | 5.8 × 10⁻⁵ |

$V_2(JJ) = 0.0810 \times B(JJ, \text{"light"}) = 0.0810 \times 0.002 = \mathbf{1.62 \times 10^{-4}}$ → Backpointer: **DT**

**Summary after Word 2:**

| State | V₂ Value | Backpointer |
|---|---|---|
| DT | 0 | — |
| NN | 2.025 × 10⁻⁴ | DT |
| **VB** | **5.22 × 10⁻⁴** (highest) | NN |
| JJ | 1.62 × 10⁻⁴ | DT |

---

**STEP 3: Recursion — Word 3: "book"**

Emission B(j, "book"): DT=0, NN=0.003, VB=0.01, JJ=0 → Only compute for NN and VB.

Active previous states: NN (2.025×10⁻⁴), VB (5.22×10⁻⁴), JJ (1.62×10⁻⁴)

**State NN:**
| From | V₂(i) | × | A(i→NN) | = | Path Value |
|---|---|---|---|---|---|
| NN | 2.025×10⁻⁴ | × | 0.2 | = | 4.05 × 10⁻⁵ |
| VB | 5.22×10⁻⁴ | × | 0.3 | = | **1.566 × 10⁻⁴** ← MAX |
| JJ | 1.62×10⁻⁴ | × | 0.2 | = | 3.24 × 10⁻⁵ |

$V_3(NN) = 1.566 \times 10^{-4} \times 0.003 = \mathbf{4.698 \times 10^{-7}}$ → Backpointer: **VB**

**State VB:**
| From | V₂(i) | × | A(i→VB) | = | Path Value |
|---|---|---|---|---|---|
| NN | 2.025×10⁻⁴ | × | 0.30 | = | **6.075 × 10⁻⁵** ← MAX |
| VB | 5.22×10⁻⁴ | × | 0.10 | = | 5.22 × 10⁻⁵ |
| JJ | 1.62×10⁻⁴ | × | 0.001 | = | 1.62 × 10⁻⁷ |

$V_3(VB) = 6.075 \times 10^{-5} \times 0.01 = \mathbf{6.075 \times 10^{-7}}$ → Backpointer: **NN**

---

**STEP 4: Termination & Backtracking**

| State | V₃ Value |
|---|---|
| NN | 4.698 × 10⁻⁷ |
| **VB** | **6.075 × 10⁻⁷** ← MAXIMUM |

**Backtrace:**
- Word 3 ("book"): **VB** (max state) → backpointer = NN
- Word 2 ("light"): **NN** → backpointer = DT
- Word 1 ("the"): **DT**

---

**★ COMPLETE VITERBI TRELLIS TABLE:**

| | Word 1: "the" | Word 2: "light" | Word 3: "book" |
|---|---|---|---|
| **DT** | **0.1350** | 0 | 0 |
| **NN** | 0.0290 | 2.025×10⁻⁴ (←DT) | 4.698×10⁻⁷ (←VB) |
| **VB** | 0 | **5.22×10⁻⁴** (←NN) | **6.075×10⁻⁷** (←NN) ★ |
| **JJ** | 0 | 1.62×10⁻⁴ (←DT) | 0 |

> [!IMPORTANT]
> **FINAL ANSWER:** Most Likely Tag Sequence = **DT → NN → VB**
> - the/**DT** light/**NN** book/**VB**
> - Interpretation: "the" is a Determiner, "light" is a Noun, "book" is a Verb (as in "to book")

---

#### Q19b) Likelihood of Sequence "Book/VB Ticket/NN"

**Given:**

Transition Matrix A:

| | NN | VB |
|---|---|---|
| **\<s\>** | 0.7 | 0.3 |
| **NN** | 0.2 | 0.7 |
| **VB** | 0.7 | 0.2 |

Emission Matrix B:

| | Book | Ticket |
|---|---|---|
| **NN** | 0.4 | 0.6 |
| **VB** | 0.3 | 0.7 |

**Formula (Forward Probability for a given tag sequence):**

$$P(\text{Book/VB, Ticket/NN}) = P(VB | \langle s \rangle) \times P(\text{Book} | VB) \times P(NN | VB) \times P(\text{Ticket} | NN)$$

**Step-by-step Calculation:**

| # | Component | Source | Value |
|---|---|---|---|
| 1 | $P(VB \| \langle s \rangle)$ | Transition: \<s\> → VB | 0.3 |
| 2 | $P(\text{Book} \| VB)$ | Emission: VB → Book | 0.3 |
| 3 | $P(NN \| VB)$ | Transition: VB → NN | 0.7 |
| 4 | $P(\text{Ticket} \| NN)$ | Emission: NN → Ticket | 0.6 |

$$\text{Likelihood} = 0.3 \times 0.3 \times 0.7 \times 0.6 = \mathbf{0.0378}$$

---

#### Q19c) HMM from Corpus + Viterbi Decoding

**Corpus:**
1. `<s> a/DT dog/NN chases/V a/DT cat/NN </s>`
2. `<s> the/DT dog/NN barks/V loudly/RB </s>`
3. `<s> a/DT cat/NN runs/V fast/RB </s>`

---

**Part (i): Compute Transition and Emission Probabilities**

**Step 1: Count tag occurrences**

| Tag | Occurrences | Count |
|---|---|---|
| \<s\> | Start of each sentence | 3 |
| DT | a, a, the, a | 4 |
| NN | dog, cat, dog, cat | 4 |
| V | chases, barks, runs | 3 |
| RB | loudly, fast | 2 |
| \</s\> | End of each sentence | 3 |

**Step 2: Count tag bigrams (transitions)**

| Bigram (prev → next) | From sentences | Count |
|---|---|---|
| \<s\> → DT | S1, S2, S3 | 3 |
| DT → NN | (a→dog), (the→dog), (a→cat), (a→cat) | 4 |
| NN → V | (dog→chases), (dog→barks), (cat→runs) | 3 |
| NN → \</s\> | (cat→\</s\>) in S1 | 1 |
| V → DT | (chases→a) in S1 | 1 |
| V → RB | (barks→loudly), (runs→fast) | 2 |
| RB → \</s\> | (loudly→\</s\>), (fast→\</s\>) | 2 |

**Step 3: Transition Probabilities** $P(T_j | T_i) = \frac{C(T_i, T_j)}{C(T_i)}$

| Transition | Count | / Total of prev tag | Probability |
|---|---|---|---|
| $P(DT \| \langle s \rangle)$ | 3 | / 3 | **1.00** |
| $P(NN \| DT)$ | 4 | / 4 | **1.00** |
| $P(V \| NN)$ | 3 | / 4 | **0.75** |
| $P(\langle /s \rangle \| NN)$ | 1 | / 4 | **0.25** |
| $P(DT \| V)$ | 1 | / 3 | **0.333** |
| $P(RB \| V)$ | 2 | / 3 | **0.667** |
| $P(\langle /s \rangle \| RB)$ | 2 | / 2 | **1.00** |

**Step 4: Emission Probabilities** $P(W | T) = \frac{C(W, T)}{C(T)}$

| Emission | Count | / Tag total | Probability |
|---|---|---|---|
| $P(a \| DT)$ | 3 | / 4 | **0.75** |
| $P(the \| DT)$ | 1 | / 4 | **0.25** |
| $P(dog \| NN)$ | 2 | / 4 | **0.50** |
| $P(cat \| NN)$ | 2 | / 4 | **0.50** |
| $P(chases \| V)$ | 1 | / 3 | **0.333** |
| $P(barks \| V)$ | 1 | / 3 | **0.333** |
| $P(runs \| V)$ | 1 | / 3 | **0.333** |
| $P(loudly \| RB)$ | 1 | / 2 | **0.50** |
| $P(fast \| RB)$ | 1 | / 2 | **0.50** |

---

**Part (ii): Decode "The cat chases the dog" using Viterbi**

Sentence: **The cat chases the dog** (5 words)

Available tags: DT, NN, V, RB
Note: Since DT is the only tag that can follow \<s\> (with prob 1.0), and transitions are quite deterministic in this small corpus, the path is largely forced.

**Word 1: "The"**

$V_1(j) = P(j | \langle s \rangle) \times P(\text{The} | j)$

Note: "The" not in corpus exactly but "the" is. Treating as case-insensitive → $P(the|DT) = 0.25$

| State | P(j\|\<s\>) | × | P(The\|j) | = | V₁(j) |
|---|---|---|---|---|---|
| **DT** | 1.00 | × | 0.25 | = | **0.2500** |
| NN | 0 | × | 0 | = | 0 |
| V | 0 | × | 0 | = | 0 |
| RB | 0 | × | 0 | = | 0 |

Only DT is active. Backpointer: \<s\>

**Word 2: "cat"**

$V_2(j) = \max_i[V_1(i) \times A(i,j)] \times B(j, \text{cat})$

Only DT is active from previous step.

| State | V₁(DT) × A(DT→j) | × | B(j, cat) | = | V₂(j) |
|---|---|---|---|---|---|
| NN | 0.25 × 1.00 = 0.25 | × | 0.50 | = | **0.1250** |
| DT | 0.25 × 0 = 0 | × | 0 | = | 0 |
| V | 0.25 × 0 = 0 | × | 0 | = | 0 |
| RB | 0.25 × 0 = 0 | × | 0 | = | 0 |

V₂(NN) = **0.1250**, Backpointer: DT

**Word 3: "chases"**

Only NN is active from previous step.

| State | V₂(NN) × A(NN→j) | × | B(j, chases) | = | V₃(j) |
|---|---|---|---|---|---|
| V | 0.125 × 0.75 = 0.09375 | × | 0.333 | = | **0.03123** |
| NN | 0.125 × 0.2 = 0.025 | × | 0 | = | 0 |
| DT | 0 | × | 0 | = | 0 |
| RB | 0 | × | 0 | = | 0 |

V₃(V) = **0.03123**, Backpointer: NN

**Word 4: "the"**

Only V is active from previous step.

| State | V₃(V) × A(V→j) | × | B(j, the) | = | V₄(j) |
|---|---|---|---|---|---|
| DT | 0.03123 × 0.333 = 0.01040 | × | 0.25 | = | **0.002600** |
| RB | 0.03123 × 0.667 = 0.02083 | × | 0 | = | 0 |
| NN | 0 | × | 0 | = | 0 |
| V | 0 | × | 0 | = | 0 |

V₄(DT) = **0.002600**, Backpointer: V

**Word 5: "dog"**

Only DT is active from previous step.

| State | V₄(DT) × A(DT→j) | × | B(j, dog) | = | V₅(j) |
|---|---|---|---|---|---|
| NN | 0.0026 × 1.00 = 0.0026 | × | 0.50 | = | **0.001300** |
| DT | 0 | × | 0 | = | 0 |
| V | 0 | × | 0 | = | 0 |
| RB | 0 | × | 0 | = | 0 |

V₅(NN) = **0.001300**, Backpointer: DT

---

**Complete Trellis Table:**

| | Word 1: "The" | Word 2: "cat" | Word 3: "chases" | Word 4: "the" | Word 5: "dog" |
|---|---|---|---|---|---|
| **DT** | **0.2500** | 0 | 0 | **0.00260** (←V) | 0 |
| **NN** | 0 | **0.1250** (←DT) | 0 | 0 | **0.00130** (←DT) ★ |
| **V** | 0 | 0 | **0.03123** (←NN) | 0 | 0 |
| **RB** | 0 | 0 | 0 | 0 | 0 |

**Backtrace:** NN ← DT ← V ← NN ← DT

> [!IMPORTANT]
> **FINAL ANSWER:** Tag Sequence = **DT → NN → V → DT → NN**
> - The/**DT** cat/**NN** chases/**V** the/**DT** dog/**NN**
> - Path Probability = **0.001300**

---

#### Q19d) Bigram Probability Calculation

**Corpus (7 sentences):**

| # | Sentence |
|---|---|
| 1 | \<s\> I am Sam \</s\> |
| 2 | \<s\> I like college \</s\> |
| 3 | \<s\> Do Sam like college \</s\> |
| 4 | \<s\> Sam I am \</s\> |
| 5 | \<s\> Do I like Sam \</s\> |
| 6 | \<s\> Do I like college \</s\> |
| 7 | \<s\> I do like Sam \</s\> |

**Note:** Treating "Do" and "do" as the **same word** (case-insensitive) for bigram computation, which is standard practice.

---

**Step 1: Count Unigrams**

| Word | Sentences it appears in | Count |
|---|---|---|
| \<s\> | All 7 sentences | 7 |
| I | S1, S2, S4, S5, S6, S7 | 6 |
| am | S1, S4 | 2 |
| Sam | S1, S3, S4, S5, S7 | 5 |
| like | S2, S3, S5, S6, S7 | 5 |
| college | S2, S3, S6 | 3 |
| do | S3, S5, S6, S7 | 4 |
| \</s\> | All 7 sentences | 7 |

**Step 2: Count All Bigrams**

| Bigram (w₁, w₂) | Occurrences | Count |
|---|---|---|
| (\<s\>, I) | S1, S2, S7 (S4 is \<s\> Sam) | 3 |
| (\<s\>, do) | S3, S5, S6 | 3 |
| (\<s\>, Sam) | S4 | 1 |
| (I, am) | S1, S4 | 2 |
| (I, like) | S2 | 1 |
| (I, do) | S7 | 1 |
| (do, Sam) | S3 | 1 |
| (do, I) | S5, S6 | 2 |
| (do, like) | S7 | 1 |
| (am, Sam) | S1 | 1 |
| (am, \</s\>) | S4 | 1 |
| (Sam, like) | S3 | 1 |
| (Sam, I) | S4 | 1 |
| (Sam, \</s\>) | S1, S5, S7 | 3 |
| (like, college) | S2, S6 | 2 |
| (like, Sam) | S5, S7 | 2 |
| (like, \</s\>) | — | 0 |
| (college, \</s\>) | S2, S3, S6 | 3 |

> [!TIP]
> **Verification check:** Count of all bigrams starting with "like" = (like, college)=2 + (like, Sam)=2 + (like, \</s\>)=0 → total outgoing from "like" = 4. But C(like) = 5. The missing one is (like, college) in S3 → let me recount.
>
> S3: Do Sam **like college** → (like, college) ✓
>
> All "like" contexts: S2: I **like college**, S3: Sam **like college**, S5: I **like Sam**, S6: I **like college**, S7: do **like Sam**
>
> So: (like, college) = **3** (S2, S3, S6), (like, Sam) = **2** (S5, S7). Total = 5 ✓

**Corrected bigram counts for "like":**

| Bigram | Count |
|---|---|
| (like, college) | 3 |
| (like, Sam) | 2 |

---

**Step 3: Conditional Probabilities**

**Formula:** $P(w_2 | w_1) = \frac{C(w_1, w_2)}{C(w_1)}$

**i) Predict next word for "like":**

| Next Word | C(like, w₂) | / C(like) | P(w₂ \| like) |
|---|---|---|---|
| college | 3 | / 5 | **0.60** ← HIGHEST |
| Sam | 2 | / 5 | 0.40 |

**★ Prediction: Next word after "like" = college** (P = 0.60)

**ii) Predict next word for "Sam":**

| Next Word | C(Sam, w₂) | / C(Sam) | P(w₂ \| Sam) |
|---|---|---|---|
| \</s\> | 3 | / 5 | **0.60** ← HIGHEST |
| like | 1 | / 5 | 0.20 |
| I | 1 | / 5 | 0.20 |

**★ Prediction: Next word after "Sam" = \</s\>** (end of sentence, P = 0.60)
Among actual words: "like" and "I" are equally likely (P = 0.20 each)

---

**Step 4: Which sentence is better?**

Sentence probability: $P(S) = \prod_{i} P(w_i | w_{i-1})$

**Sentence 1: "\<s\> Sam I am \</s\>"**

| Bigram | P(w₂ \| w₁) | Calculation |
|---|---|---|
| $P(Sam \| \langle s \rangle)$ | C(\<s\>, Sam)/C(\<s\>) = 1/7 | 0.1429 |
| $P(I \| Sam)$ | C(Sam, I)/C(Sam) = 1/5 | 0.2000 |
| $P(am \| I)$ | C(I, am)/C(I) = 2/6 | 0.3333 |
| $P(\langle /s \rangle \| am)$ | C(am, \</s\>)/C(am) = 1/2 | 0.5000 |

$$P(S_1) = 0.1429 \times 0.2000 \times 0.3333 \times 0.5000 = \mathbf{0.00476}$$

**Sentence 2: "\<s\> I do like Sam \</s\>"**

| Bigram | P(w₂ \| w₁) | Calculation |
|---|---|---|
| $P(I \| \langle s \rangle)$ | C(\<s\>, I)/C(\<s\>) = 3/7 | 0.4286 |
| $P(do \| I)$ | C(I, do)/C(I) = 1/6 | 0.1667 |
| $P(like \| do)$ | C(do, like)/C(do) = 1/4 | 0.2500 |
| $P(Sam \| like)$ | C(like, Sam)/C(like) = 2/5 | 0.4000 |
| $P(\langle /s \rangle \| Sam)$ | C(Sam, \</s\>)/C(Sam) = 3/5 | 0.6000 |

$$P(S_2) = 0.4286 \times 0.1667 \times 0.2500 \times 0.4000 \times 0.6000 = \mathbf{0.004286}$$

---

**★ Comparison:**

| Sentence | Probability |
|---|---|
| S1: "Sam I am" | **0.00476** ← HIGHER |
| S2: "I do like Sam" | 0.00429 |

> [!IMPORTANT]
> **FINAL ANSWER:** Sentence 1 "\<s\> Sam I am \</s\>" is the **better** sentence with probability **0.00476** compared to Sentence 2's probability of 0.00429.
>
> Note: S1 has fewer words (3 vs 4), so fewer probability multiplications, which helps despite lower individual bigram probabilities. This demonstrates why shorter sentences often have higher bigram probabilities.

---

## Part C: Quick Revision Cheat Sheet

### ⚡ One-Liner Concept Summaries
*   **Tokenization:** Chopping text into pieces.
*   **Stemming:** Hacking off suffixes (fast, rough, may give non-words).
*   **Lemmatization:** Dictionary-based root finding (slow, accurate, always real words).
*   **Morphology:** Study of word formation (Inflectional = grammatical variation, Derivational = new word/POS).
*   **FSA:** Recognizes valid words (accepts/rejects).
*   **FST:** Parses words into surface and lexical form (two tapes).
*   **POS Tagging:** Labeling Nouns, Verbs, Adj etc.
*   **HMM:** Hidden states = POS tags, Observed = Words. Uses Viterbi to decode.
*   **N-gram:** Predicts next word using previous (N-1) words.

### 📐 Key Formulas

| Formula | Expression |
| :--- | :--- |
| **Bigram Probability** | $P(w_i \| w_{i-1}) = \frac{C(w_{i-1}, w_i)}{C(w_{i-1})}$ |
| **Viterbi Init** | $V_1(j) = \pi(j) \times B(j, O_1)$ |
| **Viterbi Recursion** | $V_t(j) = \max_i [V_{t-1}(i) \times A(i,j)] \times B(j, O_t)$ |
| **HMM Goal** | $\hat{T} = \arg\max_T P(T) \times P(W\|T)$ |
| **Sentence Prob (Bigram)** | $P(S) = \prod_{i=1}^{n} P(w_i \| w_{i-1})$ |
| **Laplace Smoothing** | $P(w_i \| w_{i-1}) = \frac{C(w_{i-1}, w_i) + 1}{C(w_{i-1}) + V}$ |

### 🎯 Viterbi Problem-Solving Checklist (for Exam)
1. ☐ Write down all given matrices clearly (Transition A, Emission B, Initial π)
2. ☐ Draw/create the trellis table (States × Words)
3. ☐ Initialize: multiply π × emission for first word
4. ☐ For each subsequent word: compute ALL paths to each state, pick MAX, multiply by emission
5. ☐ Record backpointer at every cell
6. ☐ At last word: pick state with highest value
7. ☐ Backtrace through backpointers to get final tag sequence
8. ☐ Write the final answer clearly: Word₁/Tag₁ Word₂/Tag₂ ...

### ⚠️ Common Exam Mistakes to Avoid
1. **Viterbi:** Forgetting to multiply the **emission probability** after finding the max transition path. The formula is max(transition) **× emission**, not just max(transition).
2. **Viterbi:** Not storing/showing **backpointers** — you MUST show which previous state gave the max, otherwise you can't backtrace.
3. **Bigram Denominator:** When finding $P(B|A)$, divide by count of **A** (the history/conditioning word), NOT count of B.
4. **Stemming vs Lemma:** Don't write that stemming always produces a real word. (e.g., `caring` → `car`).
5. **Missing Trellis Table:** Always draw the summary trellis table — examiners award marks specifically for this.
6. **Case Sensitivity in Bigrams:** Unless explicitly stated otherwise, treat "Do" and "do" as the same word.
