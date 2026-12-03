# MedSense: Trust-Aware Medicine Identification for Elderly Care

> An AI assistant that helps older adults tell their medicines apart, and knows when to say "ask a pharmacist."

**Project type:** SIC AI Capstone Project 
**Domain:** Healthcare AI: medication safety and accessibility
**Author:** Pavitra Jain

---

## 1. Problem Statement

Older adults often manage several medicines at once. The packaging is small-print, looks similar, or has similar-sounding names, so medicines are easy to mix up. Existing apps mostly act as reminders or one-shot scanners. They do not remember a household's own medicines, flag look-alike confusion, or admit when they are unsure.

## 2. Our Solution

MedSense reads medicine packaging with a vision model, compares each scan against the household's saved medicines using **deterministic rules**, and **refuses to guess** when confidence is low.

**What makes it different**

| Idea | What it means |
|---|---|
| Packaging-first extraction | Information comes from what is printed on the pack, never invented |
| Personal medicine library | Each household saves confirmed medicines and compares new scans against them |
| Look-alike detection | A similar brand name never overrides an ingredient or strength mismatch |
| Abstention | If unsure, the system says so and recommends a pharmacist |
| Accessibility | Large text, voice output, Hindi and English labels |
| Caregiver support (optional) | A caregiver can review and add records |

## 3. Safety Statement

MedSense **only reads and compares printed information**. It does **not**:

- recommend, change or stop any medicine or dose
- say a medicine is safe, correct, effective or genuine
- replace a doctor or pharmacist

Any mismatch or uncertainty is referred to a qualified pharmacist or doctor. This is a research prototype and has not been evaluated for real-world clinical use.

## 4. Features

- [ ] Upload or capture a photo of a medicine strip, box or bottle
- [ ] Extract brand, ingredients, strength, dosage form and manufacturer
- [ ] Manual review and correction of extracted fields
- [ ] Personal medicine library (save, view, delete)
- [ ] Compare a new scan against saved medicines (match / mismatch / needs review)
- [ ] Confidence-aware abstention
- [ ] Text-to-speech and large-text interface, English and Hindi labels
- [ ] _Optional:_ caregiver accounts linked by invite code, with an audit trail

_Tick each box as you finish it._

## 5. How It Works

```
Photo of medicine pack
        |
        v
1. Extraction       Vision model returns JSON (brand, ingredient, strength, form)
        |           with per-field confidence, "unreadable" when unclear
        v
2. Validation       Check JSON format, normalize text and units
        |
        v
3. Comparison       Rule-based checks against the saved library
        |           ingredient -> strength -> form -> brand similarity
        v
4. Decision         MATCH  |  MISMATCH (fields shown)  |  NEEDS REVIEW
        |
        v
5. Output           Large-text result + voice, caregiver review if needed
```

**Trust hierarchy:** printed packaging first, saved library second, any web lookup last (if used) and always labeled "unverified".

**Design principle:** the AI model only *reads* the photo. All match and mismatch decisions come from plain Python rules that can be tested.

## 6. Tech Stack

| Layer | Technology |
|---|---|
| Vision extraction | Gemini API (vision model; check the current model name in the docs) |
| Baseline | Tesseract OCR with regex |
| Backend | Python, FastAPI (or Streamlit for the UI) |
| Database | SQLite with SQLAlchemy |
| Matching | RapidFuzz plus custom rules |
| Testing | pytest |
| Voice | Browser text-to-speech |

## 7. Project Structure

```
medsense/
├── app/
│   ├── main.py              # API / app entry point
│   ├── extraction.py        # Gemini vision extraction
│   ├── baseline.py          # Tesseract baseline
│   ├── compare.py           # Rule-based comparison logic
│   ├── abstain.py           # Confidence and abstention logic
│   ├── models.py            # Database models
│   └── database.py
├── data/
│   ├── images/              # Test images (not committed if licensing is unclear)
│   └── ground_truth.csv     # Hand-labeled correct fields
├── evaluation/
│   ├── run_eval.py          # Runs extraction and baseline on the test set
│   └── results/             # Tables and plots
├── tests/
│   └── test_compare.py      # Look-alike and mismatch tests
├── frontend/                # UI files (if separate)
├── .env.example
├── requirements.txt
└── README.md
```

## 8. Setup

1. **Clone the repo**
   ```bash
   git clone <your-repo-url>
   cd medsense
   ```
2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   ```
3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
4. **Install Tesseract** (needed only for the baseline) from its official site.
5. **Add your API key.** Copy `.env.example` to `.env` and set:
   ```
   GEMINI_API_KEY=your_key_here
   ```
   Never commit `.env`.
6. **Run the app**
   ```bash
   uvicorn app.main:app --reload
   ```
   _(or `streamlit run app/main.py` if you use Streamlit)_

## 9. Usage

1. Open the app and upload a photo of a medicine pack.
2. Review the extracted fields and correct any mistakes.
3. Save it to **My Medicines**.
4. Scan another pack to compare it with your saved medicines.
5. Read or listen to the result. If it says "needs review," ask a pharmacist.

## 10. Dataset and Ethics

- **Test set:** _N_ product images from _source(s)_, plus _N_ real photos taken by the author.
- **Ground truth:** labeled by hand from the printed packaging.
- **Look-alike pairs:** _N_ pairs (same brand in different strengths, similar names).
- Product images were used for academic evaluation only, with credit to the source. Check the source's terms before sharing images.
- No real patient data, prescriptions or personal information are used. Any personal details on packaging were covered or excluded.

## 11. Evaluation

_Fill these in with your real results. Do not report numbers you did not measure._

**Field extraction accuracy (test set)**

| Field | MedSense (Gemini) | Tesseract baseline |
|---|---|---|
| Brand name | _ % | _ % |
| Ingredient | _ % | _ % |
| Strength | _ % | _ % |
| Dosage form | _ % | _ % |

Report product-image and real-photo groups separately.

**Look-alike safety**

| Metric | Result |
|---|---|
| Look-alike pairs tested | _ |
| Correctly flagged as different | _ |
| False acceptance rate (wrong medicine accepted) | _ |

**Abstention (accuracy vs coverage)**

_Insert plot and brief explanation here._

## 12. Limitations

- Evaluated on a small test set, so results may not generalize.
- Clean product images are easier than real-world photos.
- Extraction can fail on glossy, curved or tiny print.
- Does not check prescriptions, drug interactions, expiry validity or authenticity.
- Not a medical device and not validated for clinical use.

## 13. Future Work

- Prescription matching
- Expiry and batch verification
- More Indian languages
- A larger, more diverse test set
- Supervised usability study with older adults and caregivers, with proper consent
- Pharmacist review of the safety rules

## 14. Acknowledgements and References

- _Data sources and credits_
- _Gemini API documentation_
- _Prior work on medicine OCR and look-alike/sound-alike medication safety (add the sources you actually read)_

## 15. License

_Choose a license (for example MIT) or state "for academic use only"._
