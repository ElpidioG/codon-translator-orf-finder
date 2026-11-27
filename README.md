# Codon Translator & ORF Finder

Translates DNA or RNA into protein and finds open reading frames (ORFs) on both strands.

**Status:** in progress · Level 1 · Pure Python · Project 2 of my [bioinformatics portfolio](https://github.com/ElpidioG?tab=repositories)

## Features

- [ ] Translate with a codon table stored as a dictionary
- [ ] Show all 6 reading frames (3 forward, 3 reverse complement)
- [ ] Find ORFs from ATG to a stop codon with position and length
- [ ] Configurable minimum ORF length
- [ ] pytest tests

## Tech stack

- Python 3 (standard library only)
- pytest

**Concepts:** Loops, slicing, reading frames, the genetic code

## Run locally

```bash
git clone https://github.com/ElpidioG/codon-translator-orf-finder.git
cd codon-translator-orf-finder
pip install -r requirements.txt
python main.py
```

Run the tests with `pytest`.

## Project structure

```
codon-translator-orf-finder/
├── main.py             # CLI entry point
├── tests/              # pytest tests
├── requirements.txt
└── README.md
```

## What I learned

_To be written when the project is finished._

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
