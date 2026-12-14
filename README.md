# DLNN Assignment V — Tasks 1 and 4 (Team 1)

**Course:** Deep Learning and Neural Networks — Master's Programme in Artificial Intelligence, Universidad Nacional Mayor de San Marcos  
**Instructor:** Dr. A. V. Kalpana  
**Team 1:** Yimy José Porras Vilcahuamán, Edinson Sánchez Medina, Antonio Víctor Osorio Lozada

## Selected tasks

- **Task 1 — Scaled Dot-Product Attention and Multi-Head Self-Attention Analysis.** Modification: number of heads changed from H = 2 to H = 4 at d_model = 256 (same 263,168 MHA parameters). Includes causal and padding masks, a scaled versus unscaled attention experiment, and trained models with H ∈ {1, 2, 4, 8}.
- **Task 4 — Variational Autoencoders and Latent Space Regularization.** Modification: β-VAE with β = 4, trained alongside a standard autoencoder and a VAE with β = 1 on MNIST (z_dim = 2), plus a β sweep {0.1, 20, 100}.

## Files

| File | Content |
|---|---|
| `DLNN_Assignment_V_Tasks_1_4_Team_1_Porras_Sanchez_Osorio.ipynb` | Executed notebook: code, tables, figures and analysis answers |
| `DLNN_Assignment_V_Tasks_1_4_Team_1_Porras_Sanchez_Osorio_Report.pdf` | Report: modifications, results, analysis, conclusion and Appendix A with all code and recorded outputs |

## Reproducing the results

Open the notebook in Google Colab, select a GPU runtime and use **Runtime → Run all** (`QUICK_RUN = False`). MNIST is downloaded automatically and verified with SHA-256. The reported results were obtained on a Google-hosted Colab runtime with a Tesla T4 GPU (Python 3.13.18, PyTorch 2.14.1+cu130). Results on other hardware can differ even with fixed seeds.
