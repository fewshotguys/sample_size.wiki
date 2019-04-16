train: VOC07 trainval + VOC12 trainval

val: VOC07 test

| date  |  user  | model |map@0.5  | config  | training time | notes  |
|---|---|---|---|---|---|---|
| 23.02.19  |  itisgrisha |ssd_mobilenet_v2_300x300 | 57.1  | [config](https://github.com/fewshotguys/sample_size/blob/master/configs/ssd_mobilenet_v2_merged_voc.config) | ~22h 15m on 2080ti | Gradients' norms are growing over time. Eval using moving average |
| 24.02.19  |  itisgrisha | faster_rcnn_resnet_v1 | 69.8  | [config](https://github.com/fewshotguys/sample_size/blob/master/configs/faster_rcnn_resnet50_voc.config) | ~23h on 2080ti | Inputs' sizes varying from 600 to 1024 |
| 25.02.19  |  itisgrisha | ssd_resnet_v1_101_fpn_retina_640x640 | 75  | [config](https://github.com/fewshotguys/sample_size/blob/master/configs/ssd_resnet101_v1_fpn_retina_voc.conf) | ~13h on 2080Ti | |
| 31.03.19  | kirillMouraviev | ssd_resnet50_v1_fpn | 39 | [config](https://github.com/fewshotguys/sample_size/blob/master/configs/ssd_resnet50_voc_merged.config) | 40h on TeslaV100 with HDD storage | Input size 256x256; multiscale anchor generator |
| 02.04.19  | ploshkin | faster_rcnn_inception_v2 | 41 | [config](https://github.com/fewshotguys/sample_size/blob/master/configs/faster_rcnn_inception_v2.config) | ~60h on YSDA cluster (1080) | from scratch |
| 14.04.19  | antoshqa | ssd_resnet_v1_50_fpn | 79/85 | [config](https://github.com/fewshotguys/sample_size/blob/master/configs/ssd_resnet50_v1_fpn_retina_voc.config) | 16h/30h on 1080Ti | |
| 16.04.19  | KSKovalev | ssd_mobilenet_v2 | 64 | [config](https://github.com/fewshotguys/sample_size/blob/master/configs/ssd_mobilenet_v2_voc.config) | 10h 