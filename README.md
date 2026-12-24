# Quantum-Enhanced AES Encryption

[![Python](https://img.shields.io/badge/Python-3.x-3776AB.svg)](https://www.python.org/)
[![Qiskit](https://img.shields.io/badge/Qiskit-Aer-6929C4.svg)](https://www.ibm.com/quantum/qiskit)

A solo 6th-semester Cyber Security university project demonstrating symmetric **AES-CBC** encryption keyed by quantum-simulated random bitstrings generated with **Qiskit Aer**, paired with empirical avalanche, throughput, and chi-square bit-balance evaluation scripts.

**Status:** Completed academic prototype (uses local Qiskit `AerSimulator` rather than live quantum hardware; for educational and experimental use, not production cryptography).

---

## Overview & Pipeline

1. **Quantum-Simulated Bit Generation (`src/qrw_generator.py`):** Builds a 2-qubit Qiskit circuit applying a Hadamard gate (`H`) on qubit 0 (superposition coin flip) followed by a `CNOT` (`CX(0, 1)`) and single-shot measurement on qubit 1 via `AerSimulator`, repeated to assemble the requested key length (`128` or `256` bits).
2. **AES-CBC Encryption (`src/aes_qrw.py`):** Converts the generated bitstring into raw key bytes and encrypts/decrypts UTF-8 text with PyCryptodome `AES.MODE_CBC` and PKCS7 padding, returning Base64-encoded `IV || ciphertext` alongside the hex IV.
3. **Evaluation & Visualization (`src/metrics.py`, `src/demo.py`):** Runs repeated encryption trials and reports:
   - **Key avalanche** (bit-flip percentage against the bit-reversed key),
   - **Ciphertext avalanche** (bit-flip percentage when flipping the first bit of the key),
   - **Encryption throughput** (bytes/second across trials), and
   - **Chi-square bit-balance test** (`0` vs `1` distribution in the generated key),
   with optional Matplotlib plots saved to `results/`.

---

## Sample Output Plots

| Ciphertext Avalanche | Key Avalanche | Throughput |
| --- | --- | --- |
| ![Ciphertext Avalanche](results/ciphertext_avalanche.png) | ![Avalanche Distribution](results/avalanche_distribution.png) | ![Throughput](results/throughput.png) |

---

## Tech Stack

- **Quantum Simulation:** `qiskit`, `qiskit-aer` (`AerSimulator`)
- **Cryptography:** `pycryptodome` (`Crypto.Cipher.AES`, `Crypto.Util.Padding`)
- **Analysis & CLI:** `numpy`, `matplotlib`, `tqdm`, `argparse`, Jupyter (`notebooks/demo.ipynb`)

---

## Repository Structure

```text
Quantum-Enhanced-AES-Encryption/
├── src/
│   ├── qrw_generator.py    # 2-qubit Qiskit Aer bitstring generator
│   ├── aes_qrw.py          # AES-CBC encrypt/decrypt wrapper
│   ├── metrics.py          # Avalanche, throughput, and chi-square helpers
│   └── demo.py             # CLI runner and optional plot generator
├── notebooks/
│   └── demo.ipynb          # Interactive Jupyter walkthrough
├── results/                # Generated metric plots (PNG)
└── requirement.txt         # Core Python dependencies
```

---

## Installation & Usage

**Prerequisites:** Python 3.9+ and `pip`.

```bash
git clone https://github.com/fenilmodi823/Quantum-Enhanced-AES-Encryption.git
cd Quantum-Enhanced-AES-Encryption
pip install -r requirement.txt
pip install tqdm
```

*(Note: the dependency file in this repository is named `requirement.txt`, and `src/demo.py` also imports `tqdm`.)*

### Run the CLI demo

Run from inside `src/` (so module imports resolve cleanly) using a valid AES key size (`128` or `256` bits):

```bash
cd src
python demo.py --key-bits 128 --message "Cybersecurity meets Quantum!" --iterations 20 --show-plot
```

**CLI arguments:**
- `--key-bits`: Key length in bits (`128` or `256` for valid AES; note `--key-bits 64` is listed in `argparse` choices in `demo.py` but is not a valid AES key size).
- `--message`: Plaintext string to encrypt and benchmark.
- `--iterations`: Number of metric trials (default `20`).
- `--show-plot`: Saves `avalanche_distribution.png`, `ciphertext_avalanche.png`, and `throughput.png` into `results/`.

You can also run the standalone modules directly (`python qrw_generator.py`, `python aes_qrw.py`) or explore `notebooks/demo.ipynb`.
