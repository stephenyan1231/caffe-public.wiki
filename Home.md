# Introduction
This is a private forked Caffe, originally from Berkeley Vision and Learning Center.
It implements Hierarchical Deep Convolutional Neural Network (HD-CNN) [1] in feature Branch **decision-cnn.**

# Citing HD-CNN

Please cite the following paper if you find HD-CNN is helpful to your work

TO BE FILLED

# Installation
Please refer to the original installation instructions of Caffe to build up the app.

# Configuration
1. adapt script **setup.sh** and run it by doing '**. setup.sh**'

# Usage


Follow the steps below to reproduce the experiment **HD-CNN + CIFAR100-CNN** in Table 4 of paper [1]

* ${CAFFE_ROOT}/data/cifar100/**get_cifar100_float**.sh.   
Get pre-processed CIFAR100 dataset in float data type.

* ${CAFFE_ROOT}/examples/cifar100/**create_cifar100_float**.sh.  
Create a level-db database for CIFAR100 dataset

* ${CAFFE_ROOT}/examples/cifar100/**create_cifar100_float_train_train_val**.sh.  
Randomly split the training set into train_train set(40K images) and train_val set (10K images). Create level-db databases for them.

* ${CAFFE_ROOT}/examples/cifar100/**train_CNN_float_crop_full8_train_train_val**.sh.  
Train a CNN network using train_train as training set and train_val as testing set.

* ${CAFFE_ROOT}/examples/cifar100/**extract_features_multilayer_CNN_float_crop_full8_train_train_val**.sh.
Extract class probability of train_val set using the trained CNN in the last step.

* Open ${CAFFE_ROOT}/examples/cifar100/decision_CNN/python/**cifar100_CNN**.ipynb in ipython notebook and sequentially execute all cells.
Get class confusion matrix and cluster 100 classes into 5 clusters.

* ${CAFFE_ROOT}/examples/cifar100/**create_cifar100_float_clusterid_5clusters_CNN**.sh.   
Create a level-db database for pre-training the coarse category component of HD-CNN

* ${CAFFE_ROOT}/examples/cifar100/**train_CNN_float_crop_full8_clusterid_5clusters**.sh.   
Pre-train the coarse category component of HD-CNN

* ${CAFFE_ROOT}/examples/cifar100/**create_cifar100_float_cluster_confusion_mat_5clusters_CNN**.sh.   
Create level-db databases for pre-training branching fine category components of HD-CNN

* ${CAFFE_ROOT}/examples/cifar100/**finetune_CNN_float_crop_full8_5clusters_cluster_confusion_mat_v2**.sh.   
Pre-train branching fine category components of HD-CNN

* ${CAFFE_ROOT}/examples/cifar100/**finetune_from_CNN_float_crop_full8_5clusters_v2**.sh.   
Fine-tune the HD-CNN. At the end of fine-tuning, the single view testing accuracy should be around **55%**

* Open ${CAFFE_ROOT}/examples/cifar100/decision_CNN/python/**cifar100_classification**.ipynb in IPython notebook. Set _caffe_root_ based on your environment and set _model_type_ to **HDCNN_CNN** and execute all the cells sequentially. The multiview testing accuracy in the last cell which should be around **58.7%** .



Follow the steps below to reproduce the experiment **HD-CNN + CIFAR100-NIN** in Table 4 of paper [1]

* ${CAFFE_ROOT}/examples/cifar100/**train_NIN_float_crop_train_train_val**.sh.  
Train a NIN network using train_train as training set and train_val as testing set.

* ${CAFFE_ROOT}/examples/cifar100/**extract_features_multilayer_NIN_float_crop_train_train_val**.sh.
Extract class probability of train_val set using the trained CNN in the last step.

* Open ${CAFFE_ROOT}/examples/cifar100/decision_CNN/python/**cifar100_NIN**.ipynb in ipython notebook and sequentially execute all cells.
Get class confusion matrix and cluster 100 classes into 5 clusters.

* ${CAFFE_ROOT}/examples/cifar100/**create_cifar100_float_clusterid_5clusters_NIN**.sh.   
Create a level-db database for pre-training the coarse category component of HD-CNN

* ${CAFFE_ROOT}/examples/cifar100/**train_NIN_float_crop_clusterid_5clusters**.sh.   
Pre-train the coarse category component of HD-CNN


* ${CAFFE_ROOT}/examples/cifar100/**finetune_from_NIN_float_crop_fulllabel_5clusters_complete_v3.5**.sh.
Fine-tune the HD-CNN. At the end of fine-tuning, the single view testing accuracy should be around **63.9%**

* Open ${CAFFE_ROOT}/examples/cifar100/decision_CNN/python/**cifar100_classification**.ipynb in IPython notebook. Set _caffe_root_ based on your environment and set _model_type_ to **HDCNN_NIN** and execute all the cells sequentially. The multiview testing accuracy in the last cell which should be around **65.3%** .

# References
[1] HD-CNN: Hierarchical Deep Convolutional Neural Network for Image Classification. 

# Contributors
[Zhicheng Yan](https://sites.google.com/site/homepagezhichengyan/), Vignesh Jagadeesh, Robinson Piramuthu, Wei Di, Dennis Decoste