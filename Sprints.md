# 26.02 -- 05.03
* Создать github  - @itisgrisha 
* Обеспечить доступ на сервера - @dudevil @Norok 
* Определиться с TF vs PyTorch (до вечера 27.02)
* Запустить на выбранном фреймворке Mask-RCNN обучаться на MS-COCO
* Почитать статьи:
* * https://arxiv.org/abs/1703.06870
* * https://arxiv.org/abs/1708.02002
* * http://openaccess.thecvf.com/content_ECCV_2018/papers/Ankan_Bansal_Zero-Shot_Object_Detection_ECCV_2018_paper.pdf

# 05.03 -- 12.03
* Обеспечить доступ на сервера - @dudevil @Norok
* @everyone -- Запустить бейзлайн из репозитория (обучить на coco)
* Сделать доклад по темам к 12.03:
* * @kirillMouraviev -- [mask-RCNN](https://arxiv.org/abs/1703.06870)
* * @antoshqa -- [ZSD](http://openaccess.thecvf.com/content_ECCV_2018/papers/Ankan_Bansal_Zero-Shot_Object_Detection_ECCV_2018_paper.pdf)
* * @itisgrisha -- обзор по теме "влияние размера выборки на качество обученного детектора"
* * @ploshkin -- [DSSD](https://arxiv.org/abs/1701.06659)

# 12.03 -- 19.03
* Посмотреть пересечение классов mscoco и pascal -- @kirillMouraviev (mask-rcnn) @antoshka (DSSD)
* Обучить mask-rcnn на pascal на шадовском сервере и зарепортить время -- @ploshkin @kde97
* Взять сетку, обученную на mscoco и посмотреть, как она работает на pascal (с классами, которых нет в COCO) -- @kirillMouraviev (mask-rcnn) @antoshqa (DSSD)

# 19.03 -- 26.03
* Обеспечить доступ на сервера - @dudevil @Norok
* Все: Обучить какой-нибудь бейзлайн на Pascal VOC07+12 train/val, зарепортить результаты на VOC07 test [тут](https://github.com/fewshotguys/sample_size/wiki/baseline).
* Подготовить рассказ по статьям:
* * @kde97: [RepMet](https://arxiv.org/pdf/1806.04728.pdf)
* * @itisgrisha: [Китайцы](https://pdfs.semanticscholar.org/04bd/29ec1ae0b64367ec37ddde51a0d8f8b7f670.pdf?_ga=2.149768374.1420359785.1553282787-468758109.1551040800)

# 9.04 -- 13.04
* 13.04 выставим оценки по первому этапу, критерий достижения: обученный бейзлайн с результатами занесёнными на вики
* Подготовить tf-record'ы для leave-one-out классов (п 4.1 с картинки). Кто сделает, расшарьте в чатике. Если до выходных никто не успеет, сделает @ploshkin
![](http://paul7.net/i/2019.04.09/0007678c/photo_2019-04-09_17-19-49.jpg)
* На подготовленных данных обучить бейзлайн выкинув один класс

# 16.04 -- 23.04

* Каждый должен взять по 3-5 классов и на каждом обучить модель, которая этот класс не видела (классы лежат тут: https://yadi.sk/d/Cw5lIzy7PA9a1Q)
* Нужно подготовить код\рекорды для обучение сеток на новом классе (предусмотреть возможность брать только k картинок для обучения)