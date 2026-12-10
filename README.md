# DataGuard NG

An AI assistant that answers questions about the **Nigeria Data Protection Act (NDPA) 2023** for student developers, startups and small businesses, with a section citation on every answer.

CSC 309 project, Cavista Technologies × Babcock University Practical Enhancement Series.

- [Project scope](docs/SCOPE.md)
- [Golden conversations](docs/golden_conversations.md)

## Setup

```bash
python3.12 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # then add your API key
docker run hello-world           # Docker sanity check
```

## Layout

```
dataguard-ng/
├── data/          # scraped NDPA text (git-ignored)
├── docs/          # SCOPE.md, golden conversations
├── dataguard/     # package: scrape, kb, bot
├── eval/          # golden-set evaluation
├── .env           # API keys (git-ignored!)
├── requirements.txt
└── Dockerfile
```
