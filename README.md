# Medical Image Registration & Segmentation — Research Notebooks

Research notebooks from my work as a research assistant on brain MRI registration and segmentation. Each section below is one sub-project.

> These are research-in-progress notebooks, not polished final deliverables.

---

## 1. Generative Modeling & Vision–Language Models for Image Registration

Early pipeline validation for combining SigLIP-based vision encoders with VoxelMorph-style deformable registration — custom registration losses and displacement-field analysis, tested on paired-image data as a fast testbed before scaling to volumetric MRI. Uses `google/medsiglip-448` as the vision encoder.

📁 [`MedSigLip_+_VoxelMorph.ipynb`](./MedSigLip_+_VoxelMorph.ipynb)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1r77vcfLMmq1015wJym1f88S9O9NjcsJY?usp=sharing)

![Source with predicted flow vectors, target and flow magnitude](figures/registration_flow_field.png)

*Predicted displacement field on a source-target pair: flow vectors over the source, the target, and the flow magnitude.*

---

## 2. SynthSeg Pipeline Dissection & Quantitative Evaluation

Dissected each stage of the SynthSeg (Billot et al.) synthetic image generation pipeline from first principles using NumPy/SciPy — reparameterization trick, diffeomorphic elastic deformation via scaling-and-squaring — rather than treating the released code as a black box.

📁 [`SynthSeg_step_by_step_v3.ipynb`](./SynthSeg_step_by_step_v3.ipynb)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1vxKs-QMnYOQjGWqMcS4Br54SFXbQPe_C?usp=sharing)

![SynthSeg generation stages](figures/synthseg_pipeline_stages.png)

*Three stages of the generation pipeline: the input label map, the image after GMM sampling, and the final cropped synthetic image.*

Quantitative comparison of SynthSeg (v1.0, v2.0) against FastSurfer on the Mindboggle-101 dataset (NKI-TRT-20 cohort, 20 subjects, manual DKT+aseg ground truth) — Dice, HD95, ASSD, and qualitative overlays.

📁 [`SynthSeg_v1_vs_v2_vs_FastSurfer_comparison_v2.ipynb`](./SynthSeg_v1_vs_v2_vs_FastSurfer_comparison_v2.ipynb)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/19xyEA6nxiVUU8SMbd62IZ4UJVI4LhYDn?usp=sharing)

![Dice by anatomical category for FastSurfer, SynthSeg v1 and SynthSeg v2](figures/synthseg_vs_fastsurfer_dice.png)

*Dice overlap by anatomical category on the 20 NKI-TRT-20 subjects.*

---

## Tech Stack

Python, PyTorch, TensorFlow/Keras, NumPy/SciPy, HuggingFace Transformers, FreeSurfer, SynthSeg, VoxelMorph, Google Colab (GPU)

---

## Notes

Next planned addition: cross-modality generalization evaluation (T1 vs. T2, HCP S1200), extending the SynthSeg-vs-FastSurfer comparison beyond T1-weighted MRI.
