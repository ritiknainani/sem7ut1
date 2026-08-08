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

### Q19) Numericals

#### Q19a) Viterbi Algorithm for POS Tagging

**Given:**
*   Sentence: `the light book`
*   Initial Probability ($\pi$): DT=0.45, NN=0.29, VB=0.01, JJ=0.25
*   Transition & Emission Matrices provided in question.

**Step 1: Initialization (Word 1: `the`)**
Formula: $V_1(Tag) = \pi(Tag) \times Emission(the | Tag)$
*   $V_1(DT) = 0.45 \times 0.30 = 0.135$
*   $V_1(NN) = 0.29 \times 0.1 = 0.029$
*   $V_1(VB) = 0.01 \times 0 = 0$
*   $V_1(JJ) = 0.25 \times 0 = 0$

**Step 2: Iteration 1 (Word 2: `light`)**
Formula: $V_2(Tag_j) = \max_{Tag_i} [ V_1(Tag_i) \times Transition(Tag_i \rightarrow Tag_j) ] \times Emission(light | Tag_j)$

Calculate inner max paths:
*   To DT: All transitions to DT are 0. So $V_2(DT) = 0$.
*   To NN:
    *   From DT: $0.135 \times 0.5 = 0.0675$ (Max)
    *   From NN: $0.029 \times 0.2 = 0.0058$
    $V_2(NN) = 0.0675 \times 0.003 = 0.0002025$ (Backpointer: DT)
*   To VB:
    *   From DT: $0.135 \times 0.00001 = 0.00000135$ (Max)
    *   From NN: $0.029 \times 0.30 = 0.0087$ (Actual Max is from NN, let's recalculate accurately)
    *   Wait, let's look at previous states. $V_1(DT)=0.135, V_1(NN)=0.029, VB=0, JJ=0$.
    *   To VB from NN = $0.029 \times 0.30 = 0.0087$.
    *   To VB from DT = $0.135 \times 0.00001 = 1.35 \times 10^{-6}$.
    *   Max is from NN: $0.0087$.
    $V_2(VB) = 0.0087 \times 0.06 = 0.000522$ (Backpointer: NN)
*   To JJ:
    *   From DT: $0.135 \times 0.60 = 0.081$ (Max)
    *   From NN: $0.029 \times 0.002 = 0.000058$
    $V_2(JJ) = 0.081 \times 0.002 = 0.000162$ (Backpointer: DT)

**Step 3: Iteration 2 (Word 3: `book`)**
States at $t=2$: NN=0.0002025, VB=0.000522, JJ=0.000162
Formula: $V_3(Tag_j) = \max_{Tag_i} [ V_2(Tag_i) \times Transition(Tag_i \rightarrow Tag_j) ] \times Emission(book | Tag_j)$

Note: Emission for `book` is only non-zero for NN (0.003) and VB (0.01). So we only calculate for NN and VB.
*   To NN:
    *   From NN: $0.0002025 \times 0.2 = 0.0000405$
    *   From VB: $0.000522 \times 0.3 = 0.0001566$ (Max)
    *   From JJ: $0.000162 \times 0.2 = 0.0000324$
    $V_3(NN) = 0.0001566 \times 0.003 = 4.698 \times 10^{-7}$ (Backpointer: VB)

*   To VB:
    *   From NN: $0.0002025 \times 0.30 = 0.00006075$
    *   From VB: $0.000522 \times 0.10 = 0.0000522$
    *   From JJ: $0.000162 \times 0.001 = 1.62 \times 10^{-7}$
    *   Max is from NN: $0.00006075$.
    $V_3(VB) = 0.00006075 \times 0.01 = 6.075 \times 10^{-7}$ (Backpointer: NN)

**Step 4: Termination & Backtracking**
*   Max at $V_3$ is VB ($6.075 \times 10^{-7}$).
*   Backtrack from VB (Word 3) -> NN (Word 2) -> DT (Word 1).
*   **Most Likely Tag Sequence:** `DT NN VB` -> `the/DT light/NN book/VB`

---

#### Q19b) Likelihood of sequence

**Sequence:** "Book/VB Ticket/NN"

**Formula:**
Probability = $P(VB | <s>) \times P(Book | VB) \times P(NN | VB) \times P(Ticket | NN)$

**Calculation:**
*   $P(VB | <s>) = 0.3$ (from Trans Matrix)
*   $P(Book | VB) = 0.3$ (from Emission Matrix)
*   $P(NN | VB) = 0.7$ (from Trans Matrix)
*   $P(Ticket | NN) = 0.6$ (from Emission Matrix)

Likelihood = $0.3 \times 0.3 \times 0.7 \times 0.6 = 0.0378$

---

#### Q19c) HMM Bigram Corpus Calculation

**Corpus:**
1) `<s> a/DT dog/NN chases/V a/DT cat/NN </s>`
2) `<s> the/DT dog/NN barks/V loudly/RB </s>`
3) `<s> a/DT cat/NN runs/V fast/RB </s>`

**i) Computations:**

**Tag Counts:**
`<s>`: 3, `DT`: 4 (a, a, the, a), `NN`: 4 (dog, cat, dog, cat), `V`: 3 (chases, barks, runs), `RB`: 2 (loudly, fast), `</s>`: 3

**Transition Probabilities $P(T_i | T_{i-1}) = \frac{Count(T_{i-1}, T_i)}{Count(T_{i-1})}$:**
*   $P(DT | <s>) = 3 / 3 = 1.0$
*   $P(NN | DT) = 4 / 4 = 1.0$
*   $P(V | NN) = 3 / 4 = 0.75$
*   $P(DT | V) = 1 / 3 = 0.33$
*   $P(RB | V) = 2 / 3 = 0.67$
*   $P(NN | V) = 0 / 3 = 0$
*   $P(</s> | NN) = 1 / 4 = 0.25$
*   $P(</s> | RB) = 2 / 2 = 1.0$

**Emission Probabilities $P(Word | Tag) = \frac{Count(Word, Tag)}{Count(Tag)}$:**
*   $P(a | DT) = 3 / 4 = 0.75$
*   $P(the | DT) = 1 / 4 = 0.25$
*   $P(dog | NN) = 2 / 4 = 0.5$
*   $P(cat | NN) = 2 / 4 = 0.5$
*   $P(chases | V) = 1 / 3 = 0.33$

**ii) Decode "The cat chases the dog" using Viterbi:**
*(Abbreviated steps due to space - apply same formula as 19a)*
*   **The:** $V_1(DT) = P(DT|<s>) \times P(the|DT) = 1.0 \times 0.25 = 0.25$
*   **cat:** $V_2(NN) = V_1(DT) \times P(NN|DT) \times P(cat|NN) = 0.25 \times 1.0 \times 0.5 = 0.125$
*   **chases:** $V_3(V) = V_2(NN) \times P(V|NN) \times P(chases|V) = 0.125 \times 0.75 \times 0.33 = 0.031$
*   **the:** $V_4(DT) = V_3(V) \times P(DT|V) \times P(the|DT) = 0.031 \times 0.33 \times 0.25 = 0.0025$
*   **dog:** $V_5(NN) = V_4(DT) \times P(NN|DT) \times P(dog|NN) = 0.0025 \times 1.0 \times 0.5 = 0.00125$
*   **Tag Sequence:** `DT NN V DT NN`

---

#### Q19d) Bigram Probability Calculation

**Corpus Sentences:**
1. I am Sam
2. I like college
3. Do Sam like college
4. Sam I am
5. Do I like Sam
6. Do I like college
7. I do like Sam

**(Wait, adjusting counts for precision - let's count individual unigrams first):**
`I`: 6, `am`: 2, `Sam`: 5, `like`: 5, `college`: 3, `Do`: 3, `do`: 1, `<s>`: 7

**Bigram Frequencies (Targeted):**
*   (like, college) = 2
*   (like, Sam) = 3
*   (Sam, I) = 1
*   (Sam, like) = 1
*   (I, am) = 2
*   (I, like) = 4
*   (I, do) = 1

**Compute conditional probabilities $P(w2 | w1) = \frac{C(w1, w2)}{C(w1)}$:**
**i) Predict next word for "like":**
*   $P(college | like) = 2 / 5 = 0.4$
*   $P(Sam | like) = 3 / 5 = 0.6$
*   **Prediction:** Next word is **Sam** (Highest probability).

**ii) Predict next word for "Sam":**
*   $P(I | Sam) = 1 / 5 = 0.2$
*   $P(like | Sam) = 1 / 5 = 0.2$
*   **Prediction:** Both `I` and `like` have equal probability (0.2). (Also, end of sentence `</s>` occurs 3 times, $P(</s> | Sam) = 3/5 = 0.6$, so theoretically end of sentence is most likely).

**Which sentence is better?**
Calculate sentence probability: $P(S) = P(w_1 | <s>) \times P(w_2 | w_1) ...$

**1) `<s> Sam I am </s>`**
*   $P(Sam | <s>) = 1 / 7$
*   $P(I | Sam) = 1 / 5$
*   $P(am | I) = 2 / 6$
*   Probability = $(1/7) \times (1/5) \times (2/6) = 0.0095$

**2) `<s> I do like Sam </s>`**
*   $P(I | <s>) = 3 / 7$
*   $P(do | I) = 1 / 6$
*   $P(like | do) = 1 / 1 = 1.0$ (assuming 'do' and 'Do' are treated separately, or combined: C(do/Do)=4, C(do/Do, like)=2. Let's assume case-sensitive based on data: C(do)=1, C(do, like)=1)
*   $P(Sam | like) = 3 / 5$
*   Probability = $(3/7) \times (1/6) \times 1.0 \times (3/5) = 0.0428$

**Conclusion:** Sentence 2 (`I do like Sam`) is better because its probability (0.0428) is higher than Sentence 1 (0.0095).

---

## Part C: Quick Revision Cheat Sheet

### ⚡ One-Liner Concept Summaries
*   **Tokenization:** Chopping text into pieces.
*   **Stemming:** Hacking off suffixes (fast, rough).
*   **Lemmatization:** Dictionary-based root finding (slow, accurate).
*   **Morphology:** Study of word formation (Inflectional = grammatical variation, Derivational = new word class).
*   **FSA:** Recognizes valid words.
*   **FST:** Parses words into surface and lexical tape.
*   **POS Tagging:** Labeling Nouns, Verbs, etc.
*   **HMM:** Hidden states = POS tags, Visible states = Words.

### 📐 Key Formulas
| Metric | Formula |
| :--- | :--- |
| **Bigram Probability** | $P(W_i \| W_{i-1}) = \frac{Count(W_{i-1}, W_i)}{Count(W_{i-1})}$ |
| **HMM Viterbi State Prob**| $V_t(j) = \max_i [V_{t-1}(i) \times P(Tag_j \| Tag_i)] \times P(Word_t \| Tag_j)$ |
| **Bayes Rule (HMM)** | $P(T\|W) \propto P(W\|T) \times P(T)$ |

### ⚠️ Common Exam Mistakes to Avoid
1.  **Viterbi Numericals:** Forgetting to multiply the emission probability at the very end of the max transition calculation for each step.
2.  **Stemming vs Lemma:** Writing that Stemming always produces a real word. (It doesn't. `caring` -> `car`).
3.  **Bigram Denominator:** When finding $P(B|A)$, dividing by the count of $B$ instead of $A$. (Always divide by the history/first word count).
4.  **Diagrams:** Explaining Porter Stemmer or FST without drawing block diagrams or state machines. (Examiners deduct marks for missing visual representation).
