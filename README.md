# 3D Face Parsing and Object Segmentation
This is the official implementation of the following two papers:
- Boosting 3D Part Segmentation Performance with Parameter-free Lightweight Modules
- A Novel Deep Learning-based Approach for Facial Part Segmentation from 3D Point Cloud Data

This repo includes:
- Instruction to generate synthetic datasets of 3D faces from 2D images
- Code to collect labels (ground truths) from the [PartNeXt](https://github.com/AuthorityWang/PartNeXt) dataset
- Code of parameter-free lightweight modules for point cloud networks, such as SPUNet, PTv2, and PTv3 implemented in the [Pointcept](https://github.com/Pointcept/Pointcept) codebase

## Overview
Coming soon

## Citation
If you find this repo useful to your research, please consider citing our works:

```
@article{kihara2026lite,
    title={Boosting 3D Part Segmentation Performance with Parameter-free Lightweight Modules},
    author={Kihara, Narumi and Kimura-Nomoto, Namiko and Okawachi, Takako and Li, Guangxu and Nakamura, Norifumi and Kamiya, Tohru},
    note={In press}
}

@inproceedings{kihara2026novel,
    title={A Novel Deep Learning-Based Approach for Facial Part Segmentation from 3D Point Cloud Data},
    author={Kihara, Narumi and Kimura-Nomoto, Namiko and Okawachi, Takako and Li, Guangxu and Nakamura, Norifumi and Kamiya, Tohru},
    booktitle={Computing and Pattern Recognition},
    pages={137--145},
    year={2026}
}
```

## Acknowledgment
Our code is based on these great works: [Pointcept](https://github.com/Pointcept/Pointcept), [PartNeXt](https://github.com/AuthorityWang/PartNeXt), [3DDFA-V3](https://github.com/wang-zidu/3ddfa-v3).
