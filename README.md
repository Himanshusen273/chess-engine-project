# Chess Engine Project

A simple yet capable **Python Chess Engine** built using Minimax with Alpha-Beta Pruning, Quiescence Search, and Move Ordering.  
Includes a human-vs-engine interface with resign option and board visualization.

---

## 🚀 Features

- Move logic powered by `python-chess`  
- **Alpha-Beta Pruning** for efficient search  
- **Quiescence Search** at leaf nodes to reduce horizon effect  
- **Move Ordering (MVV-LVA)** for faster pruning  
- **Transposition Table** for caching positions  
- Board display using SVG in Jupyter (with last-move highlight)  
- Human vs Engine mode with **resign option**  

---

## 📂 Repository Structure

.
├── chess_engine.ipynb # Jupyter Notebook with engine logic & UI
├── engine.py # (Optional) Python module version
├── README.md
├── requirements.txt
└── .gitignore

yaml
Copy code

---

## 🧰 Installation

```bash
git clone https://github.com/Himanshusen273/chess-engine-project.git
cd chess-engine-project
pip install -r requirements.txt
Dependencies:

python-chess

cairosvg

numpy

(others if needed)

🎯 Usage
Inside Jupyter Notebook:

python
Copy code
play_human_vs_engine(depth=3)
Enter moves in UCI format (e2e4, g1f3, etc.)

Type resign to quit

Engine responds with best move and board updates

Tip:

Depth 3–4 → fast play

Depth 5+ → stronger but slower

📈 Future Improvements
Add full GUI (desktop / web)

Stronger evaluation: pawn structure, king safety, mobility

Iterative deepening & time control

Bitboard implementation for performance

📝 License
Open-source project — feel free to fork, modify, and contribute.
Built by Himanshusen.
