# AutoFigure Demo

Interactive demo showcasing the AutoFigure concept from the ICLR 2026 paper.

## About AutoFigure

**Paper:** [AutoFigure: Generating and Refining Publication-Ready Scientific Illustrations](https://arxiv.org/abs/2602.03828)  
**Authors:** Minjun Zhu, Zhen Lin, Yixuan Weng, Panzhong Lu, Qiujie Xie, Yifan Wei, Sifan Liu, Qiyao Sun, Yue Zhang  
**Published:** ICLR 2026

### Key Contributions

1. **FigureBench**: First large-scale benchmark for text-to-scientific-illustration with 3,300 high-quality pairs
2. **AutoFigure**: Agentic framework that engages in extensive thinking, recombination, and validation before rendering
3. Outperforms all baselines in producing publication-ready scientific illustrations

### How It Works

AutoFigure uses a multi-stage agentic process:

1. **Extract Concepts** - Identify key entities, relationships, and structure from scientific text
2. **Plan Layout** - Determine optimal visual arrangement based on content type
3. **Validate Structure** - Ensure completeness and logical coherence
4. **Render Figure** - Generate publication-ready illustration

## This Demo

This is a simplified interactive demonstration of the AutoFigure concept. It:

- Takes scientific text as input
- Simulates the agentic thinking process
- Generates an SVG-based concept diagram

**Note:** This demo uses heuristic-based extraction for demonstration purposes. The real AutoFigure uses sophisticated ML models.

## Live Demo

🔗 [https://defalt-praxis.github.io/autofigure-demo/](https://defalt-praxis.github.io/autofigure-demo/)

## Related Links

- 📄 [arXiv Paper](https://arxiv.org/abs/2602.03828)
- 💻 [Official Implementation](https://github.com/ResearAI/AutoFigure)
- 🤗 [HuggingFace Space](https://huggingface.co/spaces/ResearAI/AutoFigure)

## License

MIT License - Demo by [PRAX](https://github.com/defalt-praxis)
