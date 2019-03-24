train: VOC07 trainval + VOC12 trainval

val: VOC07 test

| date  |  user  | model |map@0.5  | config  | training time | notes  |
|---|---|---|---|---|---|---|
| 23.02.19  |  itisgrisha |ssd_mobilenet_v2_300x300 | 57.1  | [config](https://github.com/fewshotguys/sample_size/blob/master/configs/ssd_mobilenet_v2_merged_voc.config) | ~22h 15m on 2080ti | gradients' norms are growing over time |
