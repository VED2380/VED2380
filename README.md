[![Vedant Agnihotri · Machine Learning Engineer at ANNAM.AI · Computer vision](./field-vision.svg)](https://vedagn18.github.io/)

<p align="center">
  <a href="https://vedagn18.github.io/"><strong>Portfolio ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://vedagn18.github.io/vedant-agnihotri.pdf"><strong>Résumé</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/vedant-agnihotri-5527381a0"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="mailto:09vedantagnihotri1@gmail.com"><strong>Email</strong></a>
</p>

I build computer vision systems for agriculture at **ANNAM.AI**. I train models to spot crop diseases in field photos and build the software people use to review, label and audit those images.

## Crop disease detection

I expanded disease classification from **7 to 61 crops**. On a held-out set of field photos, top-1 accuracy improved by **29.1 percentage points**.

[![Crop coverage grew from 7 to 61. Field test accuracy rose from 55.4% to 84.5%.](./field-tests.svg)](https://vedagn18.github.io/#disease)

[Field tests →](https://vedagn18.github.io/#disease) &nbsp; · &nbsp; [Try the app →](https://model.annam.ai/disease-detection)

## Tools I shipped

**[Data Audit](https://audit.annam.ai/)** &nbsp; `Computer vision` &nbsp; `APIs`<br>
I trained six models and built the website and APIs. Reviewers can check **500 photos** at once for crop presence, image quality and plant health. [Watch the tour →](https://vedagn18.github.io/#audit)

**[CropSense](https://vedagn18.github.io/#dashboard)** &nbsp; `Data visualization`<br>
I built a dashboard for **14.3 million uploads** across **465 crop types**. Reviewers can trace a weekly spike down to a state, a crop and the images behind it.

**[AgriClean](https://vedagn18.github.io/#agriclean)** &nbsp; `Backend`<br>
I designed a queue that keeps two people from claiming the same photo. **29 reviewers** completed **386,379 reviews** from a pool of 6.8 million images.

**[Conotation](https://www.npmjs.com/package/conotation)** &nbsp; `TypeScript` &nbsp; `React`<br>
I built one-click leaf outlines and batch review tools. [See both sides of the workflow](https://vedagn18.github.io/#annotation) or annotate your own images locally.

```sh
npm install -g conotation
conotation
```

## Code to explore

| Repository | What you can try |
| --- | --- |
| [Zucchini leaf segmentation](https://github.com/VED2380/Zucchini-Leaf-Instance-Segmentation) | Separate overlapping leaves and run the interactive leaf counter. |
| [Respiratory sound classification](https://github.com/VED2380/Respiratory-Sound-Classification) | Explore 6,898 audio samples and evaluate predictions across patients. |
| [Sign language recognition](https://github.com/VED2380/Realtime-Sign-Language-Detection-) | Train a gesture classifier and turn webcam input into text or speech. |

## Research

**[Deep Spectrogram Learning for Intelligent Classification of Respiratory Disorders](https://doi.org/10.1080/08839514.2026.2700890)**<br>
**First author** · *Applied Artificial Intelligence*, 40(1), 2026

I studied how deep learning can classify respiratory disorders from spectrograms, which show how the frequencies in a breathing sound change over time.

**Infrared image augmentation with conditional diffusion**<br>
`MMM 2027` · Accepted full paper · Second author

How do you change an object’s thermal appearance while keeping its shape intact? I wrote the training and image generation pipeline for this work at ANNAM.AI. [Research notes →](https://vedagn18.github.io/#research)

**[When should a model abstain?](https://vedagn18.github.io/#unknowns)**<br>
Across 23 comparisons, adding confidence to a distance-based rule showed no clear improvement. I kept the simpler rule.

---

**Daily tools** &nbsp; `Python` `PyTorch` `OpenCV` `TypeScript` `React` `Node.js` `SQL` `AWS`
