## About Me

I’m **KAI**, a Computer Engineering undergraduate at **HKUST** with an extended major in Artificial Intelligence. I’m interested in 3D human motion reconstruction and how wearable sensors might help when a camera loses sight of a joint.

## Hoopproly ⭐

One jump shot feels effortless. The next feels off, and I can’t always tell what changed. I started Hoopproly after learning I’d been favouring one leg without realising it. Could 3D replay help players spot subtle changes like that early and train more safely?

[**Explore Project ↗**](https://ai-geniuskai.github.io/hoopproly-showcase/)

<a href="https://ai-geniuskai.github.io/hoopproly-showcase/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/frame-105.png">
    <img src="./assets/frame-105.gif" width="896" alt="Stephen Curry after landing at frame 105. The footage stays still while a virtual camera circles the estimated 3D skeleton and body. Open the interactive replay.">
  </picture>
</a>

*Frame 105 · Stephen Curry after landing. Both 3D views share one pose estimate. Only the virtual camera moves.*

I built an iOS app to record a shot and track the player. In my macOS viewer, I can compare the footage with a 3D skeleton and body model frame by frame. Next, I’d like to test how reliably a single camera can pick up changes in hip and knee flexion between shots.

## Research Experience

### TRACS · Data selection for time-series pretraining

**Accepted at ICLR 2027** · *Second author*

I designed matched controls and ablation studies to test whether the choice of time series affected performance at a fixed training budget. I wrote and optimised the sampling code, then replayed sampling sequences and counted tokens to check how much data each model saw.

### DIDA · Data augmentation for small tabular datasets

*Second author*

DIDA uses SHAP feature importance and Shapley values for individual training examples to guide data augmentation. I implemented the baselines and analysed ablation results to see how much each signal contributed.

## Competitions

- **Ranking.** I placed **37th of 579** on the public leaderboard for the 2025 Kaggle FlightRank competition.

## Tools for students

- **GraduChecker** extracts degree requirements from programme PDFs so students can check their course plans against the original rules.
- **TodoHelper** turns screenshots and text into editable tasks on iOS and the web.
