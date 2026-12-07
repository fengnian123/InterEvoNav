---
license: cc-by-nc-sa-4.0
library_name: peft
base_model: InternRobotics/InternVLA-N1-DualVLN
tags:
  - vision-language-navigation
  - embodied-ai
  - qwen2.5-vl
  - interevonav
  - lora
---

# InterEvoNav

InterEvoNav is a vision-language navigation model for interactive embodied agents. Built on the Qwen2.5-VL-based InternVLA-N1 DualVLN backbone, it combines visual understanding, language-guided planning, navigation control, and experience-driven improvement in one deployable package.

## Highlights

- Complete 16.77 GB base weights for direct offline deployment.
- Sixteen portable SafeTensors shards, each below 1.2 GB, for broad hosting compatibility.
- OpenI-ready 200 MB transport chunks with one-command model assembly and checksum verification.
- InterEvoNav `checkpoint-0040` LoRA adapter for the released navigation policy.
- Supports instruction-following navigation, recovery from reached states, user intervention, and persistent experience updates.
- Versioned policy and experience workflow with verification, compatibility checks, retention, and rollback.
- Designed for Habitat and InternNav embodied-navigation pipelines.

## Package layout

```text
InterEvoNav/
├── model-00001-of-00016.safetensors.part-000
├── model-00001-of-00016.safetensors.part-001
├── model-00001-of-00016.safetensors.part-002
├── ...
├── model-00016-of-00016.safetensors.part-000
├── model.safetensors.index.json
├── config.json
├── tokenizer_config.json
├── model_manifest.json
└── adapter/
    ├── adapter_model.safetensors
    └── adapter_config.json
```

The root directory contains the complete InternVLA-N1-DualVLN base model in OpenI-friendly transport chunks. The `adapter/` directory contains the InterEvoNav policy adapter.

## Assemble the model on OpenI

Clone the repository with Git LFS, then run the included assembly command:

```bash
git lfs install
git clone https://openi.pcl.ac.cn/mingjian/InterEvoNav.git
cd InterEvoNav
bash assemble_weights.sh
```

The script produces the sixteen standard SafeTensors shards expected by `model.safetensors.index.json` and verifies every assembled file against `SHA256SUMS`.

## Model configuration

| Item | Value |
|---|---|
| Backbone | InternVLA-N1-DualVLN / Qwen2.5-VL |
| Model type | Vision-language navigation |
| Weight format | SafeTensors |
| Base weights | 16,767,077,782 bytes |
| Adapter | LoRA, rank 16, alpha 32 |
| Adapter checkpoint | `checkpoint-0040` |
| Framework | PyTorch, Transformers, PEFT, InternNav |

## Quick start

Install the InterEvoNav framework and InternNav runtime from the project repository, then point the model configuration to this directory and the adapter configuration to `adapter/`.

```bash
git clone https://github.com/fengnian123/InterEvoNav.git
cd InterEvoNav
python -m pip install -e framework
```

Use these local paths in an InternNav-compatible runner:

```text
base_model: /path/to/InterEvoNav-Qwen2.5-VL
adapter:    /path/to/InterEvoNav-Qwen2.5-VL/adapter
```

## Integrity

- Adapter weights SHA-256: `e974db24b58d537282679201c9dead5e2497be249a2aba70ae9b2e0cb0735583`
- Adapter config SHA-256: `bc505c1bd1ef92aa05a6e8f69812bd22adbf65f575acfe9657c5a814320e30d3`
- Base config SHA-256: `1fb077026fda624941d0bd7f426a567c7fc8e8ef187face2293da5e68910aa0a`
- Base index SHA-256: `da61b859ff81b93a63960d63acf17ec7396f38e8e334ef834e768e80c10119e4`

## Resources

- InterEvoNav code: https://github.com/fengnian123/InterEvoNav
- InternNav: https://github.com/InternRobotics/InternNav
- Base model: https://huggingface.co/InternRobotics/InternVLA-N1-DualVLN

## License

The model weights are released under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International license. See [LICENSE.md](LICENSE.md).
