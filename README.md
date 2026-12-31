<a id="readme-top"></a>

<!-- PROJECT HEADER -->
<div align="center">
  <h3 align="center">LEGO Brick Classifier</h3>

  <p align="center">
    Finds LEGO bricks in photos and identifies their size with classical computer vision
    <br />
    <a href="#about-the-project"><strong>Explore the Documentation »</strong></a>
    <br />
    <br />
    <a href="https://github.com/belarminooO/lego-brick-classifier/issues">Report Bug</a>
    ·
    <a href="https://github.com/belarminooO/lego-brick-classifier/issues">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
        <li><a href="#features--key-highlights">Features & Key Highlights</a></li>
      </ul>
    </li>
    <li><a href="#processing-pipeline">Processing Pipeline</a></li>
    <li><a href="#lessons-learned">Lessons Learned</a></li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation--running-locally">Installation & Running Locally</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

---

<!-- ABOUT THE PROJECT -->
## About The Project

**LEGO Brick Classifier** looks at a photo of LEGO bricks and says which ones are 2x2, 2x4, 2x6 or 2x8. It works with bricks of different colours, at any angle, and it marks the objects that are not one of these bricks.

The interesting part is that there is no machine learning and no training data. The solution uses classical computer vision: a colour mask removes the background, morphological operations clean the mask, and the proportions of each object reveal its type. Every decision can be explained and measured.

The project was developed from scratch in **2025** for the *Image and Vision Processing (Processamento de Imagem e Visão)* course at **[ISEL (Instituto Superior de Engenharia de Lisboa)](https://www.isel.pt/)**, in collaboration with **Miguel Ferreira**.

<div align="center">
  <img src="preview/pipeline.png" alt="From the mask to the classified bricks" width="800">
  <br>
  <em>From the mask to the classified bricks</em>
</div>

> [!NOTE]
> The notebook is written in Portuguese.

### Built With

* ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
* ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
* ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
* ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
* ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

### Features & Key Highlights

**Background Removal:** a colour mask separates the bricks from the blue background. The limits were chosen with the help of a histogram.

<div align="center">
  <img src="preview/histogram.png" alt="Colour histogram used to choose the mask limits" width="640">
  <br>
  <em>Colour histogram used to choose the mask limits</em>
</div>

**Clean Shapes:** closing, opening, erosion and dilation remove the reflections of the studs and separate bricks that are very close.

**Rotation Independent:** the minimum-area rectangle measures a brick at any angle.

**Rejects Other Shapes:** objects that do not fill their rectangle, or have different proportions, are marked as undefined.

<div align="center">
  <img src="preview/result-0.jpg" alt="Mixed bricks: each object receives its type" width="640">
  <br>
  <em>Mixed bricks: each object receives its type</em>
</div>

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="preview/result-5.jpg" alt="Connected bricks" width="390"><br><em>Connected bricks</em></td>
      <td align="center"><img src="preview/result-10.jpg" alt="2x4 bricks" width="390"><br><em>2x4 bricks</em></td>
    </tr>
  </table>
</div>

**Results:** 58 objects were found in 14 photos: 47 received a brick size and 11 were marked as undefined.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- PROCESSING PIPELINE -->
## Processing Pipeline

```mermaid
flowchart LR
    A[Photo] --> B[Colour mask]
    B --> C[Morphology: close, open, erode, dilate]
    C --> D[Contours]
    D --> E[Minimum-area rectangle]
    E --> F{Fills at least 89%?}
    F -- no --> U[Undefined]
    F -- yes --> G[Compare the proportions]
```

| Brick | Accepted length / width |
| --- | --- |
| 2x2 | 1.00 to 1.07 |
| 2x4 | 1.80 to 2.44 |
| 2x6 | 3.15 to 3.57 |
| 2x8 | 4.24 to 4.86 |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- LESSONS LEARNED -->
## Lessons Learned

* **Morphology order matters:** closing fills the reflections on the studs before noise is removed.
* **Proportions are robust:** the ratio does not depend on the distance to the camera.
* **Limits of the method:** connected bricks can be seen as one longer brick.
* **Explainable decisions:** when a brick receives the wrong type, it is possible to see the exact step and value that caused it.
* **Good photos save code:** a plain background with a colour that no brick has makes the rest of the work much simpler.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

* Python 3.10 or later
* Jupyter Notebook

### Installation & Running Locally

1. Clone the repository
   ```bash
   git clone https://github.com/belarminooO/lego-brick-classifier.git
   cd lego-brick-classifier
   ```
2. Install the packages
   ```bash
   pip install notebook opencv-python numpy matplotlib
   ```
3. Open the notebook
   ```bash
   jupyter notebook TP1.ipynb
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- USAGE -->
## Usage

Run all the cells of `TP1.ipynb`. The photos are read from `imagens/` and the masks, isolated bricks and classified images are saved in `resultados/`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- CONTACT -->
## Contact

Belarmino Sacate

<img src="https://skillicons.dev/icons?i=linkedin" width="20" alt="LinkedIn"/> [LinkedIn Profile](https://www.linkedin.com/in/belarmino-sacate-1b830037b/)

<img src="https://skillicons.dev/icons?i=gmail" width="20" alt="Email"/> [belarmino.s.bs@gmail.com](mailto:belarmino.s.bs@gmail.com)

Project Link: [https://github.com/belarminooO/lego-brick-classifier](https://github.com/belarminooO/lego-brick-classifier)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [ISEL (Instituto Superior de Engenharia de Lisboa)](https://www.isel.pt/)
* [OpenCV documentation](https://docs.opencv.org/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
