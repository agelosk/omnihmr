# OmniHMR: Non-parametric Human Mesh Recovery across Ages and Anatomies
### [Project Page](https://agelosk.github.io/omnihmr/) | [Paper](https://arxiv.org/abs/2612.13981)

[Agelos Kratimenos](https://agelosk.github.io/)<sup>1</sup>,
[Georgios Chatzichristodoulou](https://scholar.google.com/citations?user=QkMD1BkAAAAJ&hl=en)<sup>2</sup>,
[Yufu Wang](https://yufu-wang.github.io/)<sup>1</sup>,
[Petros Maragos](https://robotics.ntua.gr/members/maragos/)<sup>3,4</sup>,
[Kostas Daniilidis](https://www.cis.upenn.edu/~kostas/)<sup>1,2</sup>  
<sup>1</sup>University of Pennsylvania &nbsp; <sup>2</sup>Robotics Institute, Athena RC &nbsp;
<sup>3</sup>HERON – Hellenic Robotics Center of Excellence &nbsp; <sup>4</sup>National Technical University of Athens

<img src='imgs/teaser.jpg'/>

OmniHMR recovers a 3D human mesh from a single image for infants, children, adults and people with
limb loss. Instead of regressing a body model's parameters, it predicts mesh vertices directly. A
shared vertex representation lets infant, child and adult body models supervise one network
without restricting it to any one model's shape space, and a missing limb is represented by
omitting its vertices. The network first localises the vertices and detects missing limbs in the
image, then combines these predictions with image features to estimate metric 3D geometry.
Additional training data covers infants, young children and people with limb loss, who are
underrepresented in existing datasets.

## Code

Coming soon.
