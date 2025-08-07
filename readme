## HEASSNet:Multi-Tasks Learning of Height Estimation and Semantic Segmentation from Optical Remote Sensing Images

Optical for segmentation and height estimation

<br />

 本篇README.md面向HEASSNet使用者

## Datasets
├─Train set <br />
&nbsp;&nbsp;  ├─opt <br />
&nbsp;&nbsp;  ├─lbl_ss <br />
&nbsp;&nbsp;  ├─lbl_he <br />
├─Val set <br />
&nbsp;&nbsp;  ├─opt <br />
&nbsp;&nbsp;  ├─lbl_ss <br />
&nbsp;&nbsp;  ├─lbl_he <br />
├─Test set <br />
&nbsp;&nbsp;  ├─opt <br />
&nbsp;&nbsp;  ├─lbl_ss <br />
&nbsp;&nbsp;  ├─lbl_he <br />

## Getting Started
#### Train
    python train.py --train_data_root train_path --val_data_root val_path --model_path weight_path --base_lr 0.001 --batch_size 16
#### Predict
    python predict.py --test_data_root test_path --model_path weight_path 
不同数据集需要修改脚本中的类别数量和是否统计背景
## Requirments

* python, cv2, numpy, PIL
* pytorch, tensorboardX
