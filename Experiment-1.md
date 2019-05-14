# models trained without 1 class

All models must be trained for 60k iteration using this [config](https://github.com/fewshotguys/sample_size/blob/master/configs/ssd_resnet50_v1_fpn_retina_voc.config)

| Absent class | User | Config | Checkpoint | Notes |
|--------------|------|--------|------------|-------|
|   Aeroplane  | itisgrisha |   [config](https://github.com/fewshotguys/sample_size/blob/master/configs/experiment_1/det_wo_aeroplane.config)     |  [ydisk](https://yadi.sk/d/fDwbkmmIZm7bRw/experiment_1_models/aeroplane)          |   trained for 70k iterations; map is averaged over all (20) class (so it is biased downwards)   |
|     Bicycle  | itisgrisha |    [config](https://github.com/fewshotguys/sample_size/blob/master/configs/experiment_1/det_wo_bicycle.config)    |    [ydisk](https://yadi.sk/d/fDwbkmmIZm7bRw/experiment_1_models/bicycle)         |   trained for 70k iterations; map is averaged over all (20) class (so it is biased downwards)    |
|        Bird  | itisgrisha |    [config](https://github.com/fewshotguys/sample_size/blob/master/configs/experiment_1/det_wo_bird.config)    |       [ydisk](https://yadi.sk/d/fDwbkmmIZm7bRw/experiment_1_models/bird)      |    trained for 70k iterations; map is averaged over all (20) class (so it is biased downwards)   |
|      Boat    | itisgrisha |    [config](https://github.com/fewshotguys/sample_size/blob/master/configs/experiment_1/det_wo_boat.config)    |     [ydisk](https://yadi.sk/d/fDwbkmmIZm7bRw/experiment_1_models/boat)        |    trained for 70k iterations; map is averaged over all (20) class (so it is biased downwards)   |
|     Bottle   | antoshqa |   [config](https://github.com/fewshotguys/sample_size/blob/master/configs/experiment_1/ssd_resnet50_v1_fpn_retina_wo_bottle.conf)     | [yadisk](https://yadi.sk/d/K7iNYlcEAYi_0A)           |   trained for 70k iterations; map is averaged over all (20) class (so it is biased downwards)    |
|     Bus      | antoshqa |   [config](https://github.com/fewshotguys/sample_size/blob/master/configs/experiment_1/ssd_resnet50_v1_fpn_retina_wo_bus.conf)     |    [yadisk](https://yadi.sk/d/9IMOASEhrF161Q)        |   trained for 70k iterations; map is averaged over all (20) class (so it is biased downwards)    |
|       Car    | antoshqa |   [config](https://github.com/fewshotguys/sample_size/blob/master/configs/experiment_1/ssd_resnet50_v1_fpn_retina_wo_car.conf)     |     [yadisk](https://yadi.sk/d/-i_IRu46beTkew)       |   trained for 70k iterations; map is averaged over all (20) class (so it is biased downwards)    |
|     Cat      | antoshqa |   [config](https://github.com/fewshotguys/sample_size/blob/master/configs/experiment_1/ssd_resnet50_v1_fpn_retina_wo_cat.conf)     |      [yadisk](https://yadi.sk/d/uePuTVCQL83-Bw)      |   trained for 70k iterations; map is averaged over all (20) class (so it is biased downwards)    |
|   Chair      | KSKovalev |        |            |       |
|      Cow     | KSKovalev |        |            |       |
| Dining table | KSKovalev |        |            |       |
|      Dog     | KSKovalev |        |            |       |
|    Horse     | kirillMouraviev | [config](https://github.com/fewshotguys/sample_size/blob/master/configs/experiment_1/ssd_resnet50_v1_fpn_retina_voc_wo_horse.config) | [ydisk](https://yadi.sk/d/1bc73FkXAJLS4Q/ssd_retina_resnet50_wo_horse) | trained for 100k iterations; map is averaged over all (20) class (so it is biased downwards) |
| motorbike    | kirillMouraviev | [config](https://github.com/fewshotguys/sample_size/blob/master/configs/experiment_1/ssd_resnet50_v1_fpn_retina_voc_wo_motorbike.config) | [ydisk](https://yadi.sk/d/1bc73FkXAJLS4Q/ssd_retina_resnet50_wo_motorbike) | trained for 100k iterations; map is averaged over all (20) class (so it is biased downwards) |
|    Person    | kirillMouraviev | [config](https://github.com/fewshotguys/sample_size/blob/master/configs/experiment_1/ssd_resnet50_v1_fpn_retina_voc_wo_person.config) | [ydisk](https://yadi.sk/d/1bc73FkXAJLS4Q/ssd_retina_resnet50_wo_person) | trained for 100k iterations; map is averaged over all (20) class (so it is biased downwards) |
| potted plant | kirillMouraviev | [config](https://github.com/fewshotguys/sample_size/blob/master/configs/experiment_1/ssd_resnet50_v1_fpn_retina_voc_wo_pottedplant.config) | [ydisk](https://yadi.sk/d/1bc73FkXAJLS4Q/ssd_retina_resnet50_wo_pottedplant) | trained for 100k iterations; map is averaged over all (20) class (so it is biased downwards) |
|    Sheep     |      |        |            |       |
|     Sofa     |      |        |            |       |
|     Train    |      |        |            |       |
|   Tvmonitor  |      |        |            |       |