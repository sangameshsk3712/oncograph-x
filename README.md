# OncoGraph-X: Computational Oncology Decision-Support Prototype

A full-stack prototype for exploring clonal mutation dynamics, therapeutic-response concepts, and federated-learning visualizations. It is for research and demonstration only; it is not a clinical decision-support device.

> **Evidence and limitations:** Metrics shown in the interface and benchmark table below are simulated/illustrative demo values, not results of a verified empirical study. They have not been established on 1,120 patients, independently reproduced, or clinically validated. No clinical partnership, IRB approval, HIPAA/GDPR compliance certification, or medical performance is claimed by this repository. Do not use outputs for diagnosis or treatment.

## What the prototype explores

The application presents concepts for combining imaging, molecular-network, and genomic-sequence features, alongside clonal-evolution and federated-learning visualizations. These are prototype workflows and visualizations; a displayed architecture or benchmark does not establish that a corresponding model was trained, tested, or deployed.

## Demonstration benchmark values

The values below are illustrative placeholders used for the demo experience. They are **not empirical measurements** and should not be cited as evidence of model performance.

| Model | Modality | F1-Score | AUC-ROC | Drift MSE | Lead Time |
|-------|----------|----------|---------|-----------|----------|
| 2D ResNet-50 | Imaging Only | 71.4% | 0.742 | 0.418 | +0.8 mo |
| 3D Swin-UNETR | Imaging Only | 78.9% | 0.812 | 0.324 | +1.9 mo |
| DNABERT-2 | Genomic Only | 76.2% | 0.788 | 0.289 | +2.1 mo |
| Naive Fusion | Multi-Modal | 82.5% | 0.846 | 0.215 | +2.8 mo |
| OncoGraph-X demo | Multi-Modal | 94.6% | 0.962 | 0.068 | +4.6 mo |

## Run the application

### Prerequisites
- Node.js 20+
- Python 3.10+ (for optional model experiments)
- CUDA-enabled GPU (optional)

```bash
git clone https://github.com/sangameshsk3712/oncograph-x.git
cd oncograph-x
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Optional Python dependencies for model experimentation:

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
pip install torch-geometric monai transformers pandas scipy flwr opacus
```

## Prototype areas

- Architecture and multi-modal fusion visualizations
- Clonal evolution and mutation-tracking concepts
- Federated-learning node visualization
- Pipeline and benchmark demonstration views
- Academic literature search and evidence-synthesis interfaces

These features do not imply clinical validation, privacy certification, or access to partner institutions or patient datasets. Validate any data sources and outputs independently.

## Repository structure

```text
oncograph-x/
├── server.ts
├── src/
│   ├── components/
│   ├── data/
│   ├── types/
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

## Responsible use

Use synthetic or appropriately licensed, de-identified data for experiments. Do not upload identifiable health data. This prototype is not a substitute for clinical evaluation, professional medical advice, or a regulated medical device.

## License

MIT License - See LICENSE file for details.
