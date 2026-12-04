# Making LLMs forget what they shouldn’t know

Source: https://lambda.com/blog/llm-unlearning-data-retrieval

Skip to main content

# Making LLMs forget what they shouldn’t know

 December 1, 2026

 • 3 min read

Say a deployed model starts repeating something it shouldn't: a private detail, a copyrighted passage, instructions it was never meant to give. The fix sounds simple. Make the model forget that one thing and leave everything else alone.

That's machine unlearning, and it's become part of how teams keep models safe after release. Most methods work the same way. You give the optimizer a forget set (the data behind the bad behavior) and a retain set (the knowledge to protect), and it adjusts the weights until the first fades and the second holds.

In practice, those sets rarely exist. Unlearning usually starts with a single bad output, and the data that caused it is buried somewhere in billions of training tokens.

In a paper accepted at ICLR 2026, researchers from Rice University, Rochester Institute of Technology, Stevens Institute of Technology, and Lambda tackle that missing step. Their method, RASLIK, starts from the bad output and retrieves the forget and retain data for you.

## Retrieval shapes how well a model forgets

Every unlearning run trades forgetting against retention. Push harder to erase the target, and the model loses some of what it should keep. Protect more, and the target lingers. The authors call a retrieval method a data Pareto improvement when it moves that trade-off in your favor: more forgetting at the same retention cost, or more retention at the same level of forgetting.

Seen that way, the data you feed the optimizer matters as much as the optimizer itself.

## How RASLIK finds the data

RASLIK (Randomized Antipodal Search on Linearized Influence Kernel) works from gradients.

- It computes the gradient of the undesired output.

- It compresses each training example's gradient into a small sketch using random projections. Comparing two sketches gives an unbiased estimate of how closely the full gradients align, at a fraction of the memory.

- It searches in both directions at once. Examples that line up with the bad output become forget candidates. Because the projection is linear, flipping the sign of the query's sketch points the search the opposite way (the "antipodal" part), and the examples that line up there become retain candidates.

- It smooths out hard cutoffs. Examples sitting right at a threshold stop flipping in and out of a set from one run to the next, which lowers selection variance.

## What the results show

The team tested RASLIK on OLMo-2 7B and Pythia-2.8B, two open models with public training data, so they could check exactly what each model had seen. They paired it with two gradient-ascent unlearning methods and compared it with random selection, BM25, embedding similarity, and oracle sampling, which draws straight from the labeled target data.

- Achieved a strong balance between forgetting and retention on OLMo-2 7B (retain score 0.555), outperforming several baselines.

- Achieved a better balance between forgetting and retention than oracle sampling in some settings on the Virtual-Alpaca dataset.

- Cut retrieval time to 42 seconds on a 52,000-example set, compared with 6,480 seconds for the full, unsketched gradient comparison (more than 150× faster).

- Shrank sketch memory by up to 128×.

It doesn't win every metric. Oracle sampling still forgets slightly better in some settings, and text-based retrieval like BM25 runs faster. Still, RASLIK lands close to, and sometimes past, a baseline that already knows the answer, starting from nothing but one bad output.

## Why it matters for AI safety

Unlearning is how teams respond when a deployed model says something harmful or exposes data it shouldn't. Without a reliable way to find the right data, it stays a lab exercise. RASLIK addresses this gap by efficiently identifying relevant training data from observed model outputs, making LLM unlearning more practical and scalable.

Most experiments ran on a single GPU, with Lambda providing the compute.

Paper: arxiv.org/abs/2604.16591
Authors: Ziwen Liu, Huawei Lin, Yide Ran, Denghui Zhang, Jianwen Xie, Chuan Li, Weijie Zhao, Zhaozhuo Xu
Credits: Rice University, Rochester Institute of Technology, Stevens Institute of Technology, Lambda

## AUTHORED BY

 Jianwen Xie

## SHARE ARTICLE

## SUBSCRIBE TO THE BLOG
