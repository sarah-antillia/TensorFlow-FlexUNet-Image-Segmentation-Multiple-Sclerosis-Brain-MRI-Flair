<h2>TensorFlow-FlexUNet-Image-Segmentation-Multiple-Sclerosis-Brain-MRI-Flair (2025/08/25)</h2>

This is the first experiment of Image Segmentation for Multiple-Sclerosis-Brain-MRI-Flair, 
 based on our 
 <a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
<b>TensorFlowFlexUNet (TensorFlow Flexible UNet Image Segmentation Model for Multiclass)</b></a>
, and a 512x512 pixels 
<a href="https://drive.google.com/file/d/1SRRKX-n5rqvJqslYOvSlvS-jmjlIWQwI/view?usp=sharing">
<b>Augmented-Multiple-Sclerosis-Brain-MRI-PNG-Flair-ImageMask-Dataset.zip</b></a>.
which was derived by us from 
<br><br>
<a href="https://data.mendeley.com/datasets/8bctsm8jz7/1">
<b>
Brain MRI Dataset of Multiple Sclerosis with Consensus Manual Lesion Segmentation and Patient Meta Information
</b>
</a>
<br>
<br>

On the derivation of the augmented dataset, please refer to our repository  
<a href="https://github.com/sarah-antillia/ImageMask-Dataset-Multiple-Sclerosis-Brain-MRI">
ImageMask-Dataset-Multiple-Sclerosis-Brain-MRI
</a>.
<br>
Please see also our experiment for a singleclass segmentation model.
<a href="https://github.com/sarah-antillia/Tensorflow-Image-Segmentation-Multiple-Sclerosis-Brain-MRI-Flair">
Tensorflow-Image-Segmentation-Multiple-Sclerosis-Brain-MRI-Flair
</a>
<br>
<br>
As demonstrated in <a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-STARE-Retinal-Vessel">
TensorFlow-FlexUNet-Image-Segmentation-STARE-Retinal-Vessel</a> ,
 our Multiclass TensorFlowFlexUNet, which uses categorized masks, can also be applied to 
single-class image segmentation models. 
This is because it inherently treats the background as one category and your single-class mask data as 
a second category. In essence, your single-class segmentation model will operate with two categorized classes within our Multiclass UNet framework.
<br>
<br>
<b>Acutual Image Segmentation for 512x512 pixels Multiple-Sclerosis-Brain-MRI-Flair images</b><br>

As shown below, the inferred masks predicted by our segmentation model trained on the 
PNG dataset appear similar to the ground truth masks.
<br>
<table>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/images/105006.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/masks/105006.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test_output/105006.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/images/125022.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/masks/125022.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test_output/125022.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/images/135017.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/masks/135017.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test_output/135017.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>1. Dataset Citation</h3>
The orginal dataset used here has been taken from 
<a href="https://data.mendeley.com/datasets/8bctsm8jz7/1">
Brain MRI Dataset of Multiple Sclerosis with Consensus Manual Lesion Segmentation and Patient Meta Information 
</a>
<br>
Published: 31 March 2022|Version 1|DOI:10.17632/c
<br>
<br>
<b>Contributor:</b>Ali M Muslim
<br>
<br>
<b>Description</b><br>
Magnetic resonance imaging (MRI) provides a significant key to diagnose and monitor the progression of 
Multiple Sclerosis (MS) disease. Manual MS-Lesion segmentation, Expanded Disability Status Scale (EDSS) 
and patient’s meta information can provide a gold standard for research in terms of automated MS-lesion 
quantification, automated EDSS prediction and identification of the correlation between MS-lesion and patient disability.
 In this dataset, we provide a novel multi-sequence MRI dataset of 60 MS patients with consensus manual 
 lesion segmentation, EDSS, general patient information and clinical information. On this dataset, 
 three radiologists and neurologist experts segmented and validated the manual MS-lesion segmentation 
 for three MRI sequences T1-weighted, T2-weighted and fluid-attenuated inversion recovery (FLAIR). 
 The dataset can be used to study the relationship between MS-lesion, EDSS and patient clinical 
 information. Furthermore, it also can be used to development of automated MS-lesion segmentation, 
 patient disability prediction using MRI and correlation analysis between patient disability and MRI 
 brain abnormalities include MS lesion location, size, number and type. 
<br>
<br>
<b>Licence</b> 
<a href="https://creativecommons.org/licenses/by/4.0/legalcode">
CC BY 4.0<br>
</a>
<br>
<br>
<h3>
<a id="2">
2 Multiple-Sclerosis-Brain-MRI-Flair ImageMask Dataset
</a>
</h3>
 If you would like to train this Multiple-Sclerosis-Brain-MRI-Flair Segmentation model by yourself,
 please download the dataset from the google drive  
<a href="https://drive.google.com/file/d/1SRRKX-n5rqvJqslYOvSlvS-jmjlIWQwI/view?usp=sharing">
Augmented-Multiple-Sclerosis-Brain-MRI-PNG-Flair-ImageMask-Dataset.zip</a>.
<br>
, expand the downloaded ImageMaskDataset and put it under <b>./dataset</b> folder to be
<pre>
./dataset
└─Multiple-Sclerosis-Brain-MRI-Flair
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
        ├─images
        └─masks
</pre>
<br>
<b>Multiple-Sclerosis-Brain-MRI-Flair Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/Multiple-Sclerosis-Brain-MRI-Flair_Statistics.png" width="512" height="auto"><br>
<br>

As shown above, the number of images of train and valid datasets is large enough to use for a training set of our segmentation model.
<br>
<br>
<b>Train_images_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_masks_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<h3>
3 Train TensorFlowFlexUNet Model
</h3>
 We trained Multiple-Sclerosis-Brain-MRI-Flair TensorFlowFlexUNet Model by using the following
<a href="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
, which simply runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>

<b>Model parameters</b><br>
Defined a small <b>base_filters = 16 </b> and large <b>base_kernels = (9,9)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large num_layers (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
;You may specify your own UNet class derived from our TensorFlowFlexModel
model         = "TensorFlowFlexUNet"
generator     =  False
image_width    = 512
image_height   = 512
image_channels = 3
num_classes    = 2

base_filters   = 16
base_kernels   = (9,9)
num_layers     = 8
dropout_rate   = 0.04
dilation       = (1,1)
</pre>
<b>Learning rate</b><br>
Defined a very small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>
<b>Loss and metrics functions</b><br>
Specified "categorical_crossentropy" and <a href="./src/dice_coef_multiclass.py">"dice_coef_multiclass"</a>.<br>
<pre>
[model]
loss           = "categorical_crossentropy"
metrics        = ["dice_coef_multiclass"]
</pre>
<b>Dataset class</b><br>
Specifed <a href="./src/ImageCategorizedMaskDataset.py">ImageCategorizedMaskDataset</a> class.<br>
<pre>
[dataset]
class_name    = "ImageCategorizedMaskDataset"
</pre>
<br>
<b>Learning rate reducer callback</b><br>
Enabled learing_rate_reducer callback, and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.4
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with patience parameter.
<pre>
[train]
patience      = 10
</pre>

<b>RGB Color map</b><br>
rgb color map dict for Multiple-Sclerosis-Brain-MRI-Flair 1+1 classes.<br>
<pre>
[mask]
mask_file_format = ".png"
; RGB colors     Multiple-Sclerosis-Brain-MRI-Flair;white     
rgb_map = {(0,0,0):0,(255,255,255):1,}
</pre>

<b>Epoch change inference callback</b><br>
Enabled <a href="./src/EpochChangeInferencer.py">epoch_change_infer callback (EpochChangeInferencer.py) </a></b>.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
num_infer_images         = 6
</pre>

By using this callback, on every epoch_change, the inference procedure can be called
 for 6 images in <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> <br> 

<b>Epoch_change_inference output at starting (epoch 1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middlepoint (epoch 20,21,22)</b><br>
<img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/asset/epoch_change_infer_at_middlepoint.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (epoch 42,43,44)</b><br>
<img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>
<br>
In this experiment, the training process was terminated at epoch 44.<br><br>
<img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/asset/train_console_output_at_epoch44.png" width="920" height="auto"><br>
<br>

<a href="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/eval/train_metrics.png" width="520" height="auto"><br>

<br>
<a href="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/eval/train_losses.png" width="520" height="auto"><br>

<br>

<h3>
4 Evaluation
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair</b> folder,<br>
and run the following bat file to evaluate TensorFlowFlexUNet model for Multiple-Sclerosis-Brain-MRI-Flair.<br>
<pre>
./2.evaluate.bat
</pre>
This bat file simply runs the following command.
<pre>
python ../../../src/TensorFlowFlexUNetEvaluator.py ./train_eval_infer_aug.config
</pre>

Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/asset/evaluate_console_output_at_epoch44.png" width="920" height="auto">
<br><br>

<a href="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_crossentropy) to this Multiple-Sclerosis-Brain-MRI-Flair/test dataset was very low and dice_coef_multiclass 
very high as shown below.
<br>
<pre>
categorical_crossentropy,0.0035
dice_coef_multiclass,0.9987
</pre>
<br>

<h3>
5 Inference
</h3>
Please move <b>./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair</b> folder<br>
,and run the following bat file to infer segmentation regions for images by the Trained-TensorFlowFlexUNet model for Multiple-Sclerosis-Brain-MRI-Flair.<br>
<pre>
./3.infer.bat
</pre>
This simply runs the following command.
<pre>
python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer_aug.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/asset/mini_test_masks.png" width="1024" height="auto"><br>

<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks of 512x512 pixels</b><br>
<table>
<tr>
<th>Image</th>
<th>Mask (ground_truth)</th>
<th>Inferred-mask</th>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/images/105008.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/masks/105008.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test_output/105008.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/images/109010.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/masks/109010.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test_output/109010.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/images/111017.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/masks/111017.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test_output/111017.png" width="320" height="auto"></td>
</tr>



<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/images/125022.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/masks/125022.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test_output/125022.png" width="320" height="auto"></td>
</tr>



<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/images/134009.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/masks/134009.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test_output/134009.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/images/135017.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test/masks/135017.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multiple-Sclerosis-Brain-MRI-Flair/mini_test_output/135017.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>


<h3>
References
</h3>
<b>1. Brain MRI dataset of multiple sclerosis with consensus manual lesion segmentation and patient meta information</b><br>
Ali M. Muslim, Syamsiah Mashohor, Gheyath Al Gawwam, Rozi Mahmud, Marsyita binti Hanafi,<br>
Osama Alnuaimi, Raad Josephine, Abdullah Dhaifallah Almutairi<br>
https://doi.org/10.1016/j.dib.2022.108139<br>

<a href="https://www.sciencedirect.com/science/article/pii/S235234092200347X">https://www.sciencedirect.com/science/article/pii/S235234092200347X</a>
<br>
<br>
<b>2. Multiple Sclerosis Lesion Segmentation in Brain MRI Using Inception Modules Embedded in a Convolutional Neural Network</b><br>
Shahab U. Ansari, Kamran Javed, Saeed Mian Qaisar, Rashad Jillani, Usman Haider<br>
First published: 04 August 2021 https://doi.org/10.1155/2021/4138137<br>
<a href="https://onlinelibrary.wiley.com/doi/10.1155/2021/4138137?msockid=3ec756cfd5d167d7342f47c9d4de66ff">https://onlinelibrary.wiley.com/doi/10.1155/2021/4138137?msockid=3ec756cfd5d167d7342f47c9d4de66ff</a>
<br>
<br>
<b>3. Multiple Sclerosis Lesions Segmentation Using Attention-Based CNNs in FLAIR Images</b><br>
Mehdi Sadeghibakhi, Hamidreza Pourreza, and Hamidreza Mahyar<br>
<a href="https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9191687/">https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9191687/</a>
<br>
<br>
<b>4. Improving automated multiple sclerosis lesion segmentation with a cascaded 3D convolutional neural network approach</b><br>
Sergi Valverde, Mariano Cabezas, Eloy Roura, Sandra González-Villà, Deborah Pareto, Joan C. Vilanova,<br> 
Lluís Ramió-Torrentà, Àlex Rovira, Arnau Oliver, Xavier Lladó<br>
<a href="https://www.sciencedirect.com/science/article/pii/S1053811917303270">https://www.sciencedirect.com/science/article/pii/S1053811917303270</a>
<br>
<br>
<b>5. Boosting multiple sclerosis lesion segmentation through attention mechanism</b><br>
SAlessia Rondinella, Elena Crispino, Francesco Guarnera, Oliver Giudice, Alessandro Ortis, Giulia Russo, <br>
Clara Di Lorenzo, Davide Maimone, Francesco Pappalardo, Sebastiano Battiato<br>
https://doi.org/10.1016/j.compbiomed.2023.107021<br>
<a href="https://www.sciencedirect.com/science/article/pii/S0010482523004869?via%3Dihub">https://www.sciencedirect.com/science/article/pii/S0010482523004869?via%3Dihub</a>
<br>
<br>
<b>6. New multiple sclerosis lesion segmentation and detection using pre-activation U-Net</b><br>
Pooya Ashtari, Berardino Barile, Sabine Van Huffel,Dominique Sappey-Marinier<br>
<a href="https://www.frontiersin.org/journals/neuroscience/articles/10.3389/fnins.2022.975862/full">
https://www.frontiersin.org/journals/neuroscience/articles/10.3389/fnins.2022.975862/full</a>
<br>
<br>
<b>7. Tensorflow-Image-Segmentation-Multiple-Sclerosis-Brain-MRI-Flair</b><br>
Toshiyuki Arai @antillia.com<br>
<a href="https://github.com/sarah-antillia/Tensorflow-Image-Segmentation-Multiple-Sclerosis-Brain-MRI-Flair">
https://github.com/sarah-antillia/Tensorflow-Image-Segmentation-Multiple-Sclerosis-Brain-MRI-Flair
</a>
<br>


