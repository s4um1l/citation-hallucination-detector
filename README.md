# Citation Hallucination Detector

Mechanistic analysis of confidence formation in LLMs to detect fabricated citations.

## Key Finding

| Model | n | AUC | p-value |
|-------|---|-----|---------|
| Llama-3-8B | 95 | 0.68 | 0.007 ✅ |

## Notebooks

1. `01_mechanistic_analysis.ipynb` - Logit Lens + Noise Injection
2. `02_engineering_detector.ipynb` - Building the detector
3. `03_scaling_validation.ipynb` - Statistical validation

## Blog Post

[Read the full writeup](https://www.saumilsrivastava.ai/blog/debugging-hallucinations-a-mechanistic-investigation-into-model-confidence)

## Future Work

- [ ] Package as reusable Python library
- [ ] Test on more model architectures
- [ ] Fine-tune detection thresholds