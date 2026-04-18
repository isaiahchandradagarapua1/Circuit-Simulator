# ⚡ DC Circuit Simulator

A lightweight, interactive platform for **analyzing DC circuits using graph-based methods**.  
Instead of relying only on traditional node or mesh analysis, this tool models circuits as graphs and computes **branch currents and voltages over time**.

---

## 🔍 Overview

This project represents electrical circuits as structured networks, enabling analysis using **graph algorithms and symbolic mathematics**.  

It demonstrates how concepts like **tie-set, cut-set, and Laplace transforms** can be applied in a practical simulation tool.

---

## ✨ Features

- Graph-based circuit modeling  
- Automatic equation generation  
- Tie-set and cut-set matrix formulation  
- Symbolic solving using Laplace transforms  
- Time-domain conversion of results  
- Visualization of current and voltage waveforms  
- Interactive UI using Streamlit  

---

## 🧩 Core Idea

The circuit is treated as a **directed graph**:

- **Nodes** → junctions  
- **Edges** → electrical components  

### Workflow

1. Generate a spanning tree from the circuit graph  
2. Classify edges into tree edges and links  
3. Construct:
   - Tie-set matrix (current relations)  
   - Cut-set matrix (voltage relations)  
4. Solve equations in the Laplace domain  
5. Convert solutions to time domain  
6. Plot the results  

---

## 🛠️ Tech Stack

- Python  
- Streamlit  
- NetworkX  
- NumPy  
- SymPy  
- Matplotlib  

---

## ▶️ Setup Instructions

Install dependencies
pip install networkx numpy matplotlib sympy streamlit

Run the app
streamlit run streamlit_app.py