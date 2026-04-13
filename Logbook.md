**Feb 23 2026**

Launched Telegram Image Collector service running 24/7 on a RP3B to recollect the crowdsourcing dataset. Told some friends to contribute in order to appear on the acknowledgments section of the TFM paper.

**Feb 25 2026**

Computed the non-redundant frames of the car perspective videos recorded during my TFG (there were three of them) using the corresponding script from [the Utilities repository](https://github.com/Carlos-Ruiz-TFM/Utilities/). Saved on MEGA. Sent to the Telegram bot.

**Feb 26 2026**

Recorded new video and computed non-redundant frames using the corresponding script from [the Utilities repository](https://github.com/Carlos-Ruiz-TFM/Utilities/). Saved on MEGA. Sent to the Telegram bot.

**March 01 2026**

Taken lots of images with Jonathan Pardo around the city center. Computed non-redundant frames using the corresponding script from [the Utilities repository](https://github.com/Carlos-Ruiz-TFM/Utilities/). Sent to the Telegram bot. With the 1154 captured images, the initial dataset is created: **initial_dataset**. 

**March 28 2026**

Yesterday I started testing google/gemma-3-27b as a sam3 agent in order to segment the sidewalks (including sewers, the entire walkable area where people should walk on). I had to adapt the official sam repo in order to admit the Ultralytics sam implementation that consumes significant lower memory, 2060s run sam while 4090m run the MLLM. I discovered that after 100 different prompt tries, the dense Google model was able to determine that SAM3 was not able to segment correctly the pavement while other more modern models (Qwen3.5 35B A3B, Qwen3.5 122B a 10B) rapidly accepted SAM segmentation despite was not correctly performing the segmentation. This first undesired encounter has been saved to MEGA in order to include it on my thesis.
<img width="1725" height="1179" alt="Unknown" src="https://github.com/user-attachments/assets/38ae0640-6241-4143-b7ac-1df12cd8874d" />

**April 10 2026**

I created the mapillary scrapper repository for obtaining more diverse manually taken images from multiple regions of Spain (currently Madrid, Barcelona and Valencia). The idea is use my manually taken images of Valencia for splitting a test set, ensuring high quality labeling in order to fine-tune SAM and test the final models. 

**April 13 2026**

Created new Utilities scripts: **Ultralytics SAM3 Concept Experiments** and **Ultralytics SAM3 Predictor** for predicting and experimenting with concept prompts. Next steps rely on selecting the best concept prompts, fine tuning SAM using hard negative mining (and using those images as test set) and generating the dataset using the mapillary + telegram collected images. My idea is to FT SAM with at least 10 hard negative instances per class.

POSITIVE:

Carlos_Ruiz_20260224_134447_366488_photo_AgACAgQAAxkBAAIBHmmdnT21-duBoweAqHLSAAEX5KYdOAAC6wxrG_eV8VBcf3JrWBG5EQEAAwIAA3kAAzoE.jpg
Carlos_Ruiz_20260301_192001_382937_photo_AgACAgQAAxkBAAIIUWmkg0-vdwf_quSUNGiVMTzSY0oLAAKfDmsbOOohUR49s1K-mz8ZAQADAgADeQADOgQ.jpg
Carlos_Ruiz_20260224_134448_255581_photo_AgACAgQAAxkBAAIBIGmdnT2Jq4Z-rE-V_grRSjTudMtmAALtDGsb95XxUCOq8RTlzTCxAQADAgADeQADOgQ.jpg
Carlos_Ruiz_20260301_184029_928059_photo_AgACAgQAAxkBAAIGOGmkegpjbSk8TQJbff4yBJBhprjIAAJyDWsbOOohUTXSoaNfdpqQAQADAgADeQADOgQ.jpg
Carlos_Ruiz_20260301_190722_167882_photo_AgACAgQAAxkBAAIHqWmkgFaC2Cezw-yGdKvEPcPaJe7AAAJCDmsbOOohUVuiskAjOTytAQADAgADeQADOgQ.jpg