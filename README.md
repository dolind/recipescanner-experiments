# Experiments for the recipescanner
This repo hosts experimental code, mainly jupyter notebooks, in which features for the mealplanner app, 
former recipescanner are developed


currently these are

- thumbnail optimizer: how to find the best thumbnail
- text or image: should we run expensive OCR or just do a thumbnail
- how to detect multiple recipes on one page
- 
## Thumbnail Optimizer

Contains code from https://github.com/xuebinqin/U-2-Net/: `u2net.py` and extracts from https://github.com/LAION-AI/aesthetic-predictor.
Model weights: https://drive.google.com/file/d/1ao1ovG1Qtx4b7EoskHXmi2E9rp5CHLcZ/view?usp=sharing


Blog article can be found [here](www.storymelange.com/posts/projects/recipescanner/thumbnail_optimization.html)


## Text or Image
Uses [Doclayout-YOLO](https://github.com/opendatalab/DocLayout-YOLO)

Blog articles are [here](www.storymelange.com/posts/projects/recipescanner/text_or_image_page.html) 
and [here](www.storymelange.com/posts/projects/recipescanner/text_or_image_pt2.html)

## Page Segmentation

Blog article is [here](www.storymelange.com/posts/projects/recipescanner/page_segmentation.html) 