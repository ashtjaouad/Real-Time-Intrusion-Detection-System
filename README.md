# Real-Time Intrusion Detection System Using Machine Learning

## Description

This project implements an Intrusion Detection System (IDS) based on Machine Learning for real-time network attack detection.

The system uses:

- Python
- Scapy
- Random Forest
- PCA
- NSL-KDD Dataset

## Project Structure

```text
feature_extractor.py
generer_modele.py
ids_live.py
requirements.txt
README.md
```

## Dataset

Download the NSL-KDD dataset and place:

- train.txt
- test.txt

in the project root directory.

## Installation

```bash
pip install -r requirements.txt
```

## Training

```bash
python generer_modele.py
```

## Real-Time Detection

```bash
sudo python ids_live.py
```

## Author

- ASSIHOUT Jaouad
- BOUZAROUATA Salama
