# AI-Training-Policies | Max Hostetter

This project examines how AI language in major online platforms' and AI labs' privacy policies and terms of service changed from 2019 to 2026, and whether those changes tracked rising federal attention to AI. Using archived versions of policy pages from the Wayback Machine, it measures how often AI terms appear over time, identifies when each policy first allowed user content to be used to train AI models, and compares where companies disclosed training (privacy policy vs. terms of service). It then compares that timeline with federal AI activity (Federal Register documents and FTC press releases and blog posts) and with key events: ChatGPT's launch (November 30, 2022), the FTC's February 13, 2024 warning against quietly changing terms to allow AI training, and the EU AI Act entering into force (August 1, 2024).

## Data

**1. Company policies (Wayback Machine CDX API)**
- 43 policy pages from 19 companies: 15 platforms (e.g., Google, Meta, X, LinkedIn, Microsoft, Reddit, Zoom, Adobe) and 4 AI labs (OpenAI, Anthropic, xAI, Perplexity).
- For each company: the main privacy policy and terms of service, plus any separate official page governing AI use of user data. Pages that moved (e.g., twitter.com → x.com) are merged into one history.
- One snapshot per quarter, 2019–2026, plus daily snapshots where needed to date a training clause.

**2. Federal Register (Federal Register API)**
- Every document mentioning "artificial intelligence," published 2016–2026 (one request per year, paginated).
- 1,293 documents; 244 are mainly about AI (AI in the title or abstract).
- Fields kept: document number, title, type, agencies, publication date, abstract, URL.

**3. FTC activity (Wayback Machine CDX API)**
- FTC press releases, business blog posts, and Tech@FTC posts whose URL slug mentions AI, algorithms, chatbots, machine learning, or generative AI.
- 65 items, 2019 through 2026 Q3.

**Personal information:** none. All sources are public corporate policies and public government publications. No user data or private individuals' information was collected.

## Repository structure

```
├── ai_training_policies-For_Github.ipynb  
├── data/
│   ├── training_clause_review.csv  
│   ├── training_dates.csv     
│   ├── policy_versions.csv        
│   ├── coverage.csv                
│   ├── federal_register_ai.csv
│   ├── ftc_ai_items.csv
│   ├── quarterly_series.csv
│   └── anthropic_timeline.csv
└── cache/                           # cached API responses and page text
    ├── cdx/      # Wayback snapshot lists
    ├── text/     # extracted text of each archived policy page
    └── fedreg/   # Federal Register API responses
```
