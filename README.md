# Aspirin QSAR & Molecular Analysis Project

## 1. Project Description
Aspirin molecule ku RDKit + DeepChem use panni Lipinski, Veber, Similarity, QSAR analysis pannina project.

## 2. Molecules Used
- Aspirin
- Paracetamol
- Ibuprofen
- Caffeine
- Ethanol

## 3. Tools Used
- Python
- RDKit
- DeepChem
- Scikit-learn
- Pandas

## 4. Work Done

### 4.1 SMILES to Molecule Creation
SMILES la irunthu Molecule create panninom.

### 4.2 Molecular Weight Check
Molecular Weight calculate panninom.

### 4.3 Lipinski Rule Check
MW, LogP, HBD, HBA check panni PASS nu confirm panninom.

### 4.4 Veber Rule Check
TPSA and Rotatable Bonds check panni PASS nu confirm panninom.

### 4.5 Fingerprint & Similarity Check
Morgan Fingerprint create panni Tanimoto Similarity calculate panninom. Aspirin vs Paracetamol Similarity = 0.299.

### 4.6 Substructure Search
Benzene Ring and COOH Group irukka nu check panninom. Multiple molecules ku Generic Code use panninom.

### 4.7 Multiple Molecules Comparison
4 Molecules oda MW, LogP, HBD, HBA compare panninom.

### 4.8 CSV File Save
Results ah molecules.csv la save panninom.

### 4.9 QSAR Descriptor Table
MW, LogP, TPSA, Rotatable Bonds table create panni qsar_descriptors.csv la save panninom.

### 4.10 QSAR Model Training
Delaney Dataset + RDKit Descriptors + RandomForest use panni Model train panninom.
R2 Score = 0.8269

### 4.11 Solubility Prediction
Aspirin oda Solubility Predict panninom.
Predicted LogS = 0.4 - Moderately Soluble

## 5. Results
- Lipinski Rule: PASS
- Veber Rule: PASS
- QSAR R2 Score: 0.8269
- Aspirin: Drug-like Molecule

## 6. How to Run
```bash
pip install rdkit deepchem scikit-learn pandas
python main.py
