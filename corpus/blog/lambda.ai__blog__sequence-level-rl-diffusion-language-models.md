# Sequence-level RL for diffusion language models

Source: https://lambda.com/blog/sequence-level-rl-diffusion-language-models

Skip to main content

# Sequence-level RL for diffusion language models

 November 25, 2026

 • 3 min read

Diffusion large language models (dLLMs) are emerging as a promising alternative to traditional autoregressive LLMs. Unlike autoregressive models, which generate text one token at a time, diffusion models iteratively refine sequences through a denoising process, offering the potential for parallel generation and more flexible decoding.

However, most existing reinforcement learning (RL) methods are designed for autoregressive models, making them challenging to adapt effectively to the distinct generation process of diffusion LLMs.

In the collaborative paper Principled RL for Diffusion LLMs Emerges from a Sequence-Level Perspective, accepted to ICLR 2026, researchers from Lambda, Stanford University, Renmin University of China, and Tsinghua University introduce ELBO-based Sequence-level Policy Optimization (ESPO), a principled RL framework designed specifically for diffusion language models.

ESPO delivers substantial improvements across planning, mathematical reasoning, and coding benchmarks while promoting stable and effective training.

### Rethinking reinforcement learning for diffusion LLMs

Traditional RL methods for language models, such as Group Relative Policy Optimization (GRPO), typically rely on token-level probability estimates. While well suited to autoregressive generation, these approaches do not naturally align with diffusion models, which iteratively predict and refine tokens across an entire sequence.

ESPO addresses this mismatch through three key innovations:

- Sequence-level policy optimization treats the entire generated sequence as a single action, aligning optimization with diffusion generation.

- ELBO-based likelihood estimation uses the Evidence Lower Bound (ELBO) to approximate sequence-level likelihoods without relying on heuristic token-level probabilities.

- Stable policy updates rely on sequence-length normalization and a robust quadratic KL estimator to improve training stability.

Together, these techniques provide a principled and practical approach to reinforcement learning for non-autoregressive language models.

### Experimental results: major gains in planning and reasoning

ESPO is evaluated on two open-source diffusion language models, LLaDA-8B-Instruct and Dream-7B-Instruct, across mathematical reasoning, coding, and planning benchmarks, including GSM8K, MATH, HumanEval, MBPP, Countdown, and Sudoku.

ESPO consistently outperforms existing diffusion RL approaches, including token-level GRPO and weighted policy optimization, with particularly substantial improvements on planning tasks.

For LLaDA-8B-Instruct, ESPO improves the average Countdown score from the base model's 18.7 to 81.0 and Sudoku from 15.7 to 86.0. Similar improvements are observed on Dream-7B-Instruct, where Countdown increases from the base model's 11.2 to 66.8 and Sudoku from 8.5 to 71.8.

Beyond planning, ESPO also improves mathematical reasoning and coding performance. On LLaDA, the average GSM8K score increases from the base model's 75.9 to 82.0, while MBPP improves from 37.8 to 45.4. Notably, although ESPO is trained with a generation length of 256 tokens, its performance gains extend to both shorter and longer generation lengths, demonstrating generalization beyond the training configuration.

Training dynamics and ablation studies further demonstrate the advantages of sequence-level optimization. Unlike token-level alternatives that exhibit unstable training or stagnation, ESPO achieves stable convergence and consistently higher rewards, highlighting the effectiveness of ELBO-based sequence-level optimization and robust KL regularization.

Overall, these findings demonstrate that sequence-level reinforcement learning can substantially improve diffusion LLM performance, particularly on complex planning and reasoning tasks that require global consistency across generated sequences.

### Advancing the next generation of language models

ESPO demonstrates that effective reinforcement learning for diffusion LLMs requires objectives aligned with their underlying generation process.

By shifting from token-level to sequence-level optimization, ESPO establishes a promising direction for improving reasoning, planning, and training stability in non-autoregressive language models.

At Lambda, we are committed to advancing frontier AI through algorithmic innovation, academic collaboration, and high-performance GPU infrastructure. This research reflects our continued efforts to support the next generation of capable AI models.

Paper: arxiv.org/abs/2512.03759
Code: github.com/ML-GSAI/ESPO
Authors: Jingyang Ou, Jiaqi Han, Minkai Xu, Shaoxuan Xu, Jianwen Xie, Stefano Ermon, Yi Wu, Chongxuan Li
Credits: Renmin University of China, Stanford University, Lambda, Tsinghua University

## AUTHORED BY

 Jianwen Xie

## SHARE ARTICLE

## SUBSCRIBE TO THE BLOG
