# Computer Vision Datasets

---

## Image Classification

| Dataset | Classes | Images | Use Case | Link |
|---------|---------|--------|----------|------|
| ⭐ MNIST | 10 (digits) | 70K | Learning CNNs, baselines | `keras.datasets.mnist` |
| ⭐ Fashion-MNIST | 10 (clothing) | 70K | Harder MNIST alternative | `keras.datasets.fashion_mnist` |
| ⭐ CIFAR-10 | 10 | 60K | CNN benchmarking | `keras.datasets.cifar10` |
| CIFAR-100 | 100 | 60K | Fine-grained classification | `keras.datasets.cifar100` |
| ⭐ ImageNet (ILSVRC) | 1000 | 1.2M | Pre-training, transfer learning | [image-net.org](https://www.image-net.org/) |
| Tiny ImageNet | 200 | 100K | ImageNet subset for experimentation | Stanford course dataset |
| STL-10 | 10 | 13K | Semi-supervised learning | [cs.stanford.edu/~acoates/stl10](https://cs.stanford.edu/~acoates/stl10/) |
| Caltech-101 | 101 | 9K | Transfer learning target | Caltech |
| Oxford Flowers-102 | 102 | 8K | Fine-grained classification | Oxford |

---

## Object Detection and Segmentation

| Dataset | Task | Images | Annotations | Link |
|---------|------|--------|------------|------|
| ⭐ COCO (Common Objects in Context) | Detection + Segmentation | 330K | 80 classes | [cocodataset.org](https://cocodataset.org/) |
| Pascal VOC | Detection + Segmentation | 11K | 20 classes | [host.robots.ox.ac.uk/pascal/VOC](http://host.robots.ox.ac.uk/pascal/VOC/) |
| ⭐ Open Images | Detection + Segmentation | 9M | 600 classes | [storage.googleapis.com/openimages](https://storage.googleapis.com/openimages/web/index.html) |
| Cityscapes | Urban scene segmentation | 25K | Street scenes | [cityscapes-dataset.com](https://www.cityscapes-dataset.com/) |
| KITTI | Autonomous driving | 15K | 3D boxes, lanes | [cvlibs.net/datasets/kitti](http://www.cvlibs.net/datasets/kitti/) |

---

## Face and Pose

| Dataset | Task | Size | Link |
|---------|------|------|------|
| CelebA | Face attributes | 200K | HuggingFace |
| LFW (Labeled Faces in the Wild) | Face verification | 13K | [vis-www.cs.umass.edu/lfw](http://vis-www.cs.umass.edu/lfw/) |
| COCO Keypoints | Human pose | 150K | cocodataset.org |

---

## Medical Imaging

| Dataset | Task | Modality | Link |
|---------|------|---------|------|
| ⭐ Chest X-Ray (NIH) | 14 disease classification | X-ray | Kaggle |
| CheXpert | Chest X-ray pathology | X-ray | Stanford |
| ISIC 2019 | Skin lesion classification | Dermoscopy | ISIC |
| BraTS | Brain tumour segmentation | MRI | [synapse.org](https://www.synapse.org/) |
| DRIVE | Retinal blood vessel segmentation | Fundus | [drive.grand-challenge.org](https://drive.grand-challenge.org/) |

---

## Datasets Platforms for CV

| Platform | Description | Link |
|----------|-------------|------|
| ⭐ Roboflow | Dataset management, annotation, augmentation, YOLO export | [roboflow.com](https://roboflow.com/) |
| HuggingFace Datasets | Many CV datasets via `load_dataset` | [huggingface.co/datasets](https://huggingface.co/datasets) |
| Kaggle | CV competitions with datasets | [kaggle.com](https://kaggle.com) |
| Papers With Code | Benchmark datasets with SOTA | [paperswithcode.com/datasets](https://paperswithcode.com/datasets) |
