<h1 align="center">
  <img src="https://qxstary.github.io/FoundLine/assets/symbol.svg" width="24" alt=""> FoundLine: Closed-Loop 3D Line Mapping<br>
  with Foundation-Model Priors [AAAI 2027]
</h1>

<p align="center">
  <a href="https://qxstary.github.io/FoundLine/"><img src="https://img.shields.io/badge/Project_Page-Website-26845b?logo=googlechrome&amp;logoColor=white" alt="Project Page"></a>
</p>

## Pipeline

![FoundLine pipeline from posed images and sparse SfM points to a 3D line map with recovered segments](https://qxstary.github.io/FoundLine/assets/pipeline.webp)

1. **Extract planes.** FoundLine combines depth, surface normals, SAM masks, and sparse SfM points to estimate 3D planes across views.
2. **Reconstruct lines.** Plane and depth priors provide 3D line proposals that triangulation alone can miss.
3. **Close the loop.** The initial line map helps refine the planes during joint optimization. The refined planes then guide the recovery of missing lines and their 2D observations.

## To Do

- [ ] Open-source the FoundLine implementation **before February 2027**.
