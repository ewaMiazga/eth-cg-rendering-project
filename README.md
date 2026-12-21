# Beneath the Surface: a physically based renderer project

Final project of the **Computer Graphics** course at **ETH Zurich** (autumn 2026). I extended the educational
[Nori](https://wjakob.github.io/nori/) path tracer with subsurface scattering, hair, environment lighting and more, and
used it to render a portrait inspired by the hand-painted film *The Peasants* (*Chłopi*, 2023). The image placed
**2nd in the course's rendering competition**.

**[Read the full report](https://ewamiazga.github.io/eth-cg-rendering-project/report/)**: every feature with its theory,
implementation details, validation and comparison images.

<p align="center">
  <img src="report/images/overview/final_render.png" alt="Final render: Jagna in a Polish cottage room" width="640">
</p>
<p align="center"><em>Final image: 1920 × 1880, 3072 samples per pixel, 13.5 h on 48 cores of the Euler cluster, 10.8 M triangles.</em></p>

## Inspiration

<img src="report/images/overview/chlopi_painted_frame.png" alt="A painted frame of the film Chłopi" width="320" align="right">

*The Peasants* follows Jagna, a girl bound by the expectations of her village. The film was first shot with actors, and
then almost all of its 40,000 frames were painted in oil. The theme of the competition was *Beneath the Surface*: the
story under the paint, and the light under the skin.

<br clear="right">

## What I implemented

**Graded features**

| Feature | In short |
|---|---|
| **Subsurface scattering** | separable BSSRDF with a **photon beam diffusion** profile, tabulated per colour channel, sampled with probe rays and multiple importance sampling; validated against a Monte Carlo random walk, a χ² test and pbrt-v4 |
| **Depth of field** | thin-lens camera model |
| **Images as textures** | any material parameter (colour, roughness, metallic, normals) can come from an image |
| **Intel Open Image Denoise** | denoising with albedo and normal passes |
| **Bump and normal mapping** | surface detail without extra geometry |
| **Rendering on the Euler cluster** | batch rendering on ETH's HPC cluster |
| **Modelling meshes** | eyes, eyelashes, eyebrows and 60,000 hair strands modelled in Blender |

**Extensions**

| Feature | In short |
|---|---|
| **Environment mapping** | HDR sky emitter, importance sampled by brightness |
| **Simplified Principled BSDF** | diffuse base + GGX specular with metallic and roughness maps |
| **Hair BSDF** | Marschner's model with the energy-conserving improvements of d'Eon and Chiang, hair coloured by melanin |
| **Other** | a mix BSDF with a mask for the eyes, and a cornea that lets shadow rays through |

## A few results

| Diffuse skin | Subsurface scattering |
|---|---|
| <img src="report/images/subsurface_scattering/face_diffuse.png" width="300"> | <img src="report/images/subsurface_scattering/face_sss.png" width="300"> |

| Hair BSDF | Principled BSDF |
|---|---|
| <img src="report/images/extensions/hair_demo.png" width="300"> | <img src="report/images/extensions/principled_demo.png" width="300"> |

## About this repository

This repository contains only the report (`report/`) and its style files (`resources/`). The renderer source code stays
in the course's GitLab, as the course framework is not mine to publish. The report is a [Markdeep](https://casual-effects.com/markdeep/)
page; open `report/index.html` in a browser, or use the link above.

The Nori framework is by Wenzel Jakob. Third-party models, textures and the film still are credited in the report's
*References* section.
