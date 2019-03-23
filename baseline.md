train: VOC07 trainval + VOC12 trainval

val: VOC07 test

| date  |  user  | map@0.5  | config | notes  |
|---|---|---|---|---|
| 23.02.19  |  itisgrisha | 57.1  | [config](https://github.com/fewshotguys/sample_size/blob/master/configs/ssd_mobilenet_v2_merged_voc.config) | ssd_mobilenet_v2 with moving average, 200k, lr=4e-5, mult by 0.3 every 50k  |
