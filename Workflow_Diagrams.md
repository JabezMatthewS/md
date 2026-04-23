# Workflow Diagrams: Transformer vs. LLM

Here are the clear workflows showing exactly how the data flows in both of the architectures you used for your project.

### 1. Traditional Transformer Workflow (mT5 / Seq2Seq)
*This is the architecture you used initially. It has two separate blocks: an **Encoder** that reads the input, and a **Decoder** that translates it to the output.*

```mermaid
flowchart TD
    %% Define Styles
    classDef inputStyle fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef processStyle fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    classDef modelStyle fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef outputStyle fill:#f3e5f5,stroke:#4a148c,stroke-width:2px;

    %% Workflow Nodes
    A["Raw Input Verse\n(e.g., 'அகர முதல...')"]:::inputStyle
    B["Tokenizer\n(Converts words to numbers)"]:::processStyle
    
    subgraph "Transformer Architecture (mT5)"
        C["ENCODER\n(Reads entire verse at once\nand understands context)"]:::modelStyle
        D["Context Vector\n(Mathematical representation\nof the verse)"]:::modelStyle
        E["DECODER\n(Takes context and generates\nmeaning word-by-word)"]:::modelStyle
    end
    
    F["De-Tokenizer\n(Converts numbers back to words)"]:::processStyle
    G["Final Output Explanation\n(Modern Tamil Meaning)"]:::outputStyle

    %% Connections
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

***

### 2. Generative LLM Workflow (Gemma-2B / Decoder-Only)
*This is your final, successful architecture. It throws away the Encoder and relies entirely on a massive **Decoder** that predicts the next word based on a conversational prompt.*

```mermaid
flowchart TD
    %% Define Styles
    classDef inputStyle fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef processStyle fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    classDef modelStyle fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef outputStyle fill:#f3e5f5,stroke:#4a148c,stroke-width:2px;

    %% Workflow Nodes
    A["Structured Prompt\n('Instruction: Explain verse... Input: அகர முதல...')"]:::inputStyle
    B["Tokenizer\n(Converts text to tokens)"]:::processStyle
    
    subgraph "LLM Architecture (Gemma-2B)"
        C["DECODER (Causal Language Modeling)\nReads the prompt and predicts the very next token.\nLoops repeatedly until it generates a stop token."]:::modelStyle
    end
    
    D["De-Tokenizer\n(Converts tokens to text)"]:::processStyle
    E["Final Output Explanation\n(Modern Tamil Meaning)"]:::outputStyle

    %% Connections
    A --> B
    B --> C
    C -- "Loop: Generates next word based on previous words" --> C
    C -->|Stop Token Reached| D
    D --> E
```

### Key Differences to Mention in Your Presentation:
1. **The Encoder:** The Transformer uses an Encoder to read the input first. The LLM completely drops the Encoder and feeds the prompt straight into the Decoder.
2. **The Task:** The Transformer treats this as a **"Translation Task"** (Verse -> Meaning). The LLM treats this as a **"Text Continuation Task"** (Finish the thought started by the prompt).
