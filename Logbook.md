**Feb 23 2026**

Launched Telegram Image Collector service running 24/7 on a RP3B to recollect the crowdsourcing dataset. Told some friends to contribute in order to appear on the acknowledgments section of the TFM paper.

**Feb 25 2026**

Computed the non-redundant frames of the car perspective videos recorded during my TFG (there were three of them) using the corresponding script from [the Utilities repository](https://github.com/Carlos-Ruiz-TFM/Utilities/). Saved on MEGA. Sent to the Telegram bot.

**Feb 26 2026**

Recorded new video and computed non-redundant frames using the corresponding script from [the Utilities repository](https://github.com/Carlos-Ruiz-TFM/Utilities/). Saved on MEGA. Sent to the Telegram bot.

**March 01 2026**

Taken lots of images with Jonathan Pardo around the city center. Computed non-redundant frames using the corresponding script from [the Utilities repository](https://github.com/Carlos-Ruiz-TFM/Utilities/). Sent to the Telegram bot. With the 1154 captured images, the initial dataset is created: **images_0**. 

**March 28 2026**

Yesterday I started testing google/gemma-3-27b as a sam3 agent in order to segment the sidewalks (including sewers, the entire walkable area where people should walk on). I had to adapt the official sam repo in order to admit the Ultralytics sam implementation that consumes significant lower memory, 2060s run sam while 4090m run the MLLM. I discovered that after 100 different prompt tries, the dense Google model was able to determine that SAM3 was not able to segment correctly the pavement while other more modern models (Qwen3.5 35B A3B, Qwen3.5 122B a 10B) rapidly accepted SAM segmentation despite was not correctly performing the segmentation. This first undesired encounter has been saved to MEGA in order to include it on my thesis.
<img width="1725" height="1179" alt="Unknown" src="https://github.com/user-attachments/assets/38ae0640-6241-4143-b7ac-1df12cd8874d" />

**April 10 2026**

I created the mapillary scrapper repository for obtaining more diverse manually taken images from multiple regions of Spain (currently Madrid, Barcelona and Valencia). The idea is use my manually taken images of Valencia for splitting a test set, ensuring high quality labeling in order to fine-tune SAM and test the final models. 

**April 13 2026**

Created new Utilities scripts: **Ultralytics SAM3 Concept Experiments** and **Ultralytics SAM3 Predictor** for predicting and experimenting with concept prompts. Next steps rely on selecting the best concept prompts, fine tuning SAM using hard negative mining (and using those images as test set) and generating the dataset using the mapillary + telegram collected images. My idea is to FT SAM with at least 10 hard negative instances per class.

Carlos_Ruiz_20260224_134447_366488_photo_AgACAgQAAxkBAAIBHmmdnT21-duBoweAqHLSAAEX5KYdOAAC6wxrG_eV8VBcf3JrWBG5EQEAAwIAA3kAAzoE.jpg
Carlos_Ruiz_20260301_192001_382937_photo_AgACAgQAAxkBAAIIUWmkg0-vdwf_quSUNGiVMTzSY0oLAAKfDmsbOOohUR49s1K-mz8ZAQADAgADeQADOgQ.jpg
Carlos_Ruiz_20260224_134448_255581_photo_AgACAgQAAxkBAAIBIGmdnT2Jq4Z-rE-V_grRSjTudMtmAALtDGsb95XxUCOq8RTlzTCxAQADAgADeQADOgQ.jpg
Carlos_Ruiz_20260301_184029_928059_photo_AgACAgQAAxkBAAIGOGmkegpjbSk8TQJbff4yBJBhprjIAAJyDWsbOOohUTXSoaNfdpqQAQADAgADeQADOgQ.jpg
Carlos_Ruiz_20260301_190722_167882_photo_AgACAgQAAxkBAAIHqWmkgFaC2Cezw-yGdKvEPcPaJe7AAAJCDmsbOOohUVuiskAjOTytAQADAgADeQADOgQ.jpg
Carlos_Ruiz_20260301_192010_893439_photo_AgACAgQAAxkBAAIIfGmkg1duGnv89MwlOMoV6Oo0fGX3AAK2DmsbOOohUVcWqDWSkrXkAQADAgADeQADOgQ.jpg
Jonathan_20260224_112352_172504_photo_AgACAgQAAxkBAAOwaZ18N65FsxIWL_nv78D5snOrpOAAApoNaxsmquhQ5n3c6nnvWp4BAAMCAAN5AAM6BA.jpg
Carlos_Ruiz_20260301_184005_615567_photo_AgACAgQAAxkBAAIF9GmkefSLKJvDsSylF9NZNR8rYH1PAAJMDWsbOOohUfR-WCY9qn7CAQADAgADeQADOgQ.jpg
Carlos_Ruiz_20260301_183926_849699_photo_AgACAgQAAxkBAAIFcGmkecoJsT3mIaN2LNzd2LWc2evzAAINDWsbOOohUYgyiJ0fWJ6VAQADAgADeQADOgQ.jpg
Carlos_Ruiz_20260301_183930_036862_photo_AgACAgQAAxkBAAIFfmmkedA9feJKfNImQnm9CrrZknSIAAIRDWsbOOohUcEQzfoqhRhLAQADAgADeQADOgQ.jpg
Carlos_Ruiz_20260226_153705_443137_photo_AgACAgQAAxkBAAIEOGmgXUwieEc7TShieNp_rdXYCEf5AAI4Dmsb_ugAAVEkirVaSVqBhgEAAwIAA3kAAzoE.jpg
Carlos_Ruiz_20260225_185216_295258_photo_AgACAgQAAxkBAAID9mmfNs20n_SxQ9hFdf5RUY8Wfc50AAKqEGsb_uj4UN1HyInWhgnjAQADAgADeQADOgQ.jpg
Carlos_Ruiz_20260225_185201_973751_photo_AgACAgQAAxkBAAIDyGmfNsFvdR9nNNznCd_sJ0RwnTdzAAKQEGsb_uj4UMTBtnKR-zRqAQADAgADeQADOgQ.jpg
Carlos_Ruiz_20260225_185119_510669_photo_AgACAgQAAxkBAAIDW2mfNpMPpt1r4rLuSk60NC7mAz9mAAJdEGsb_uj4UIIrVlCi-7kSAQADAgADeQADOgQ.jpg
Carlos_Ruiz_20260224_134514_244875_photo_AgACAgQAAxkBAAIBbmmdnVhqAr8w4YirYTXZVgHTS1Q0AAITDWsb95XxULFPyca8s89dAQADAgADeQADOgQ.jpg
Carlos_Ruiz_20260224_134459_975961_photo_AgACAgQAAxkBAAIBRGmdnUsFuyU6lN7iFaEHCZ1w7wfrAAL9DGsb95XxUEYgiS1dpZBDAQADAgADeQADOgQ.jpg
Carlos_Ruiz_20260224_085726_469854_photo_AgACAgQAAxkBAAOJaZ1Z5ilCrYk59LU1q8mZ6LuhIvEAAi4Naxv3lelQzfwDtxvsLp4BAAMCAAN5AAM6BA.jpg
Carlos_Ruiz_20260224_084836_558798_photo_AgACAgQAAxkBAAOAaZ1X1KzAbtQHbVPh9zVPz2qLGh4AAisNaxv3lelQA7NywmZbU3gBAAMCAAN5AAM6BA.jpg
Carlos_Ruiz_20260223_221827_953557_photo_AgACAgQAAxkBAAN4aZzEI0BLSMXVXVZ6H9qp3NiLjFgAAhgMaxtOM-hQkODNptqiRewBAAMCAAN5AAM6BA.jpg