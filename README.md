<h1 align="center">
  <img src="https://qxstary.github.io/FoundLine/assets/symbol.svg" width="27" alt=""> FoundLine
</h1>

<p align="center">
  <strong>Closed-Loop 3D Line Mapping with Foundation-Model Priors</strong>
</p>

<p align="center">
  <a href="https://qxstary.github.io/FoundLine/"><img src="https://img.shields.io/badge/AAAI_2027-Project_Page_%E2%86%97-b7480e?style=for-the-badge&amp;labelColor=10263f" alt="AAAI 2027 · Project Page"></a>
</p>

## Pipeline

![FoundLine pipeline from posed images and sparse SfM points to a 3D line map with recovered segments](https://qxstary.github.io/FoundLine/assets/pipeline.webp)

1. **Extract planes.** FoundLine combines depth, surface normals, SAM masks, and sparse SfM points to estimate 3D planes across views.
2. **Reconstruct lines.** Plane and depth priors provide 3D line proposals that triangulation alone can miss.
3. **Close the loop.** The initial line map helps refine the planes during joint optimization. The refined planes then guide the recovery of missing lines and their 2D observations.

## To Do

- [ ] Open-source the FoundLine implementation **before February 2027**.
