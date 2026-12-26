# Transformers-in-Action

Repositori ini berisi 10 notebook yang mengikuti seluruh bab buku *Transformers in Action* karya Nicole Koenigstein (Manning, 2026). Tujuan repositori ini adalah memahami mekanisme Transformer melalui implementasi ulang, penjelasan teori, eksperimen, visualisasi, analisis hasil, dan ringkasan setiap bab. Penjelasan menggunakan bahasa Indonesia dengan istilah teknis bahasa Inggris.

## Daftar notebook dan ringkasan Chapter 1–10

| Chapter | Pokok bahasan | Implementasi dan hasil yang dapat dipelajari |
|---|---|---|
| [01 — The Need for Transformers](Chapter_01_The_Need_for_Transformers.ipynb) | RNN/LSTM, sequence-to-sequence, attention, pretraining dan perkembangan LLM. | Bab konseptual; tambahan simulasi pertumbuhan memori attention dan perubahan bobot pada kalimat negasi. |
| [02 — A Deeper Look into Transformers](Chapter_02_A_Deeper_Look_into_Transformers.ipynb) | Encoder/decoder, positional encoding, scaled dot-product attention, multihead attention, FFN, masking. | Listing 2.1–2.6; perhitungan attention, uji ekuivalensi PyTorch, mask kausal, residual dan gradien. |
| [03 — Model Families and Architecture Variants](Chapter_03_Model_Families_and_Architecture_Variants.ipynb) | Encoder-only, decoder-only, encoder–decoder, MLM, embedding, MoE. | Listing 3.1–3.9; byte-level BPE, causal mask, KV cache, MLM, cosine retrieval dan top-k expert routing. |
| [04 — Text Generation Strategies and Prompting Techniques](Chapter_04_Text_Generation_Strategies_and_Prompting_Techniques.ipynb) | Greedy, beam, top-k, nucleus/top-p, temperature, zero/few-shot, CoT dan structured output. | Listing 4.1–4.7; decoding, distribusi token, schema validasi, dan pencarian solusi Game 24. |
| [05 — Preference Alignment and Retrieval-Augmented Generation](Chapter_05_Preference_Alignment_and_Retrieval_Augmented_Generation.ipynb) | RLHF/ILQL, SFT, LoRA, DPO, GRPO, MixEval, RAG dan reranking. | Listing 5.1–5.25; reward/preference, pelatihan adapter opsional, retrieval, compression dan analisis evaluasi. |
| [06 — Multimodal Models](Chapter_06_Multimodal_Models.ipynb) | Tokenisasi image/audio/video, modality alignment, multimodal RAG, dokumen dan tabel. | Listing 6.1–6.19; patch/tubelet visual, sinyal audio, PDF, ekstraksi tabel. |
| [07 — Efficient and Specialized Small Language Models](Chapter_07_Efficient_and_Specialized_Small_Language_Models.ipynb) | SLM, ModernBERT, class imbalance, Gemma SFT, perplexity, dan translation. | Klasifikasi sentimen, penanganan ketidakseimbangan kelas, simulasi PPL dan translation; jalur model asli opsional. |
| [08 — Training and Evaluating Large Language Models](Chapter_08_Training_and_Evaluating_Large_Language_Models.ipynb) | Hyperparameter tuning, Ray Tune, W&B, LoRA, DoRA, quantization, QLoRA/QA-LoRA/LQ-LoRA. | Gradient descent, tuning, evaluasi NLI, parameter adapter, galat quantization dan perbandingan memori. |
| [09 — Optimizing and Scaling Large Language Models](Chapter_09_Optimizing_and_Scaling_Large_Language_Models.ipynb) | Pruning, distillation, sharding, KV cache, PagedAttention, vLLM, GPU tiling, FlashAttention, RoPE, YaRN, iRoPE. | Listing 9.1–9.5; uji kesetaraan numerik cache/tiled attention, simulasi sharding, distillation, blok memori dan positional interpolation. |
| [10 — Ethical and Responsible Large Language Models](Chapter_10_Ethical_and_Responsible_Large_Language_Models.ipynb) | Bias/fairness, toxicity, explainability, Captum, LIME, disclaimer, penalti logit, FMTI, guardrails dan lifecycle threats. | Listing 10.1–10.25; audit sintetis, attribution heatmap, surrogate LIME, uji input/output, redaksi privasi, dan jalur model moderasi opsional. |

## Hubungan materi antarbab

1. **Fondasi (1–3):** memahami kebutuhan Transformer, struktur internalnya dan variasi yang mendukung berbagai tugas.
2. **Kemampuan (4–6):** memanfaatkan strategi generation dan prompting, menyelaraskan preferensi, retrieval informasi, serta menangani teks dan modalitas lain.
3. **Efisiensi dan evaluasi (7–9):** memilih model kecil, mengoptimalkan training, memakai adapter/quantization dan meningkatkan efisiensi deployment.
4. **Tanggung jawab (10):** menguji bias dan risiko, menjelaskan keputusan model, menerapkan guardrails dan mengevaluasi keterbatasan secara berkelanjutan.
