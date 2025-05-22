
# Multimodal Chinese Sarcasm Dataset (MCSD 1.0) 😜

We introduce MCSD, containing 10.57 hours of video (aligned with post-edited error-free transcriptions). The dataset achieved a Fleiss’ kappa of 0.74 (unweighted) and 0.79 (annotation certainty-weighted). Validation using a SVM achieves a 76.64% F1-score. Our standardized annotation pipeline can be used to replicate the dataset curation in other languages.🤖💡

<br><br> 

## 1. Dataset Overview 🧐

The dataset contains:
- **10.57 hours** ⏳ of stand-up comedy videos in Mandarin Chinese 🇨🇳🗣️.
- Multimodal data 🎥, including: **video**🎬, **audio** 🔊, and **text✏️** and the aligned transcriptions.
- A balanced set of **sarcasm and non-sarcasm** instances.

You can download the full dataset by filling in the [Google form](https://docs.google.com/forms/d/e/1FAIpQLSfXSNX8yu6_6ckJ74FVFjdkCKZddIIxpNPvBYurIxcmJL4wTw/viewform?usp=sharing).

<br><br> 

### 1.1 Data Statistics 

| Metric                  | Value        |
|-------------------------|--------------|
| **Avg. length (token)**  | 41.45        |
| **Avg. duration (s)**    | 14.07        |
| **Total duration (h)**   | 10.57        |
| **Total video segments** | 2705         |
| **No. of sarcasm**       | 1350         |
| **No. of non-sarcasm**   | 1355         |
 
<br><br> 

Comparison with existing publicly available multimodal sarcasm detection datasets:

| Dataset                           | Year | Source                                                        | Language     | Modality     | Label                                                                                  | Size                                                 | IAA Score (Sarcasm)           |
|-----------------------------------|------|----------------------------------------------------------------|--------------|--------------|----------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|
| [MUStARD](https://github.com/soujanyaporia/MUStARD) (Castro et al., 2019)     | 2019 | TV series (Friends, The Golden Girls, Sarcasmaholics, MELD)    | English      | T, A, V      | Sarcasm, non-sarcasm                                                                   | 3.68 h; 690 utterances (~5.22s), context ~14s        | 0.59, Cohen’s Kappa           |
| [SEmoji MUStARD](https://github.com/GussailRaat/ACL2020-SE-MUStARD-for-Multimodal-Sarcasm-Detection) (Chauhan et al., 2020) | 2020 | MUStARD                                                        | English      | T, A, V      | Sarcasm, non-sarcasm, sentiment, emotions (e.g., disgust, happy, anger, etc.)         | 3.68 h                                              | -                             |
| [SEEmoji MUStARD](https://docs.google.com/forms/d/e/1FAIpQLScEFtQ2mCkmaISf5w4YXjIoBV8W-1wISSW8r1WbnIPIuW40iA/viewform?pli=1) (Chauhan et al., 2022) | 2022 | MUStARD                                                        | English      | T, A, V, Emoji | Sarcasm, non-sarcasm, sentiment, emotions, emojis                                      | 3.68 h                                              | -                             |
| [MUStARD++](https://github.com/cfiltnlp/MUStARD_Plus_Plus) (Ray et al., 2022)      | 2022 | MUStARD, MELD                                                  | English      | T, A, V      | Sarcasm, sarcasm sub-types, sentiment, emotion, valence/arousal                       | 7.36 h                                              | 0.595, Cohen’s Kappa          |
| [MaSaC](https://github.com/LCS2-IIITD/MSH-COMICS) (Bedi et al., 2023)         | 2023 | TV series (Sarabhai vs. Sarabhai)                              | Hindi-English| T, A, V      | Sarcasm, non-sarcasm, humorous, non-humorous                                           | 15,576 samples                                       | 0.681, Cohen’s Kappa          |
| **Our dataset**         | **2025** |  **Talk Show Gala (脱口秀大会)**                              | **Mandarin Chinese**| **T, A, V**      | **Sarcasm, non-sarcasm**                                           | **10.57 h**                                       | **0.74 (unweighted) and 0.79 (certainty-weighted), Fleiss’ kappa**       |

<br><br> 

### 1.2 Key Features:

- **Multimodal Complexity**: Combines spoken words with nonverbal cues (e.g., facial expressions, body language, prosody) to capture sarcasm. See the example below:

<img src="https://github.com/x-y-g/MCSD/blob/main/multimodal_exp.png" alt="Example of multimodal sarcasm" width="350" height="200"/>
[[sample_multimodal_sarcasm.mp4|https://github.com/x-y-g/MCSD/blob/main/253.mp4]]

<br>

- **Contextual Dependency**: Each video includes this context which is essential to comprehend sarcasm. See the example below:

<img src="https://github.com/x-y-g/MCSD/blob/main/context.png" alt="Example of context dependency" width="560" height="200"/>

<br>

- **Diverse Speakers**: Features **139 speakers** with different comedic and speaking styles. The example below shows the top 20 speakers.

<img src="https://github.com/x-y-g/MCSD/blob/main/speakers.png" alt="Speaker distribution" width="320" height="250"/>

<br><br> 

## Data Curation Pipeline 🛠️
We provide our annotation pipeline below, which can be used as a framework to curate datasets in other languages🌐.

### **2.1 Data collection** 

_The source of the dataset is of significant importance as it reflects nuanced facets of sarcasm. Diverse sources, such as social media dialogues, public debates could potentially offer a broader spectrum of sarcasm nuances._
Ethical considerations should be addressed at this phase. 

<br> 

### **2.2 Annotation process**  

- ### 2.2.1 Annotation guidelines

_Considering the cultural variability in interpreting sarcasm, it is encouraged to provide annotators with comprehensive guidelines. These guidelines should not constrain interpretations but offer a broad framework for understanding sarcasm across diverse cultural and linguistic contexts._

To address this, we developed a guideline that includes: (a) sarcasm definition and characteristics, (b) examples of sarcastic and non-sarcastic expressions, and (c) self-testing cases.

The following document was used to **define sarcasm** for annotators:

[download English](https://github.com/x-y-g/MCSD/blob/main/definition_EN.pdf) [download Chinese](https://github.com/x-y-g/MCSD/blob/main/definition_CN.pdf)

To maintain quality and consistency, we employed annotators with linguistics background and provided them with training before annotation, we held weekly meetings to review examples and address ambiguous cases through discussion, progressively refining alignment. 

Here are samples of ambiguous cases that we resolved in discussion:

[ambiguous1](https://github.com/x-y-g/MCSD/blob/main/141.mp4)

`Transcript: 关键是，他还在那儿啊，跑得快的拍个灯。跑不动的，换个人，这是什么能量守候，把我们的动能全转化成他的无能。`
`(ENG: The key is, he's still standing there. Those who can run, tap the light. If you can't, get someone else. What kind of energy guarding is this? Turning all our energy into his incompetence.)`

`The speaker’s statement was initially perceived as sarcastic due to its rhetorical and metaphorical phrasing. Upon closer analysis, the group agreed that the speaker is delivering a literal critique rather than implying a contrasting meaning, which is a key characteristic of sarcasm.`

<br> 

[ambiguous2](https://github.com/x-y-g/MCSD/blob/main/846.mp4)

`Transcript: 我大学专业是水产养殖。现在讲脱口秀，一直没告诉家里这个事，直到前几天，我妹妹偷带我爸妈过来看我演出，他们才知道我学的是水产养殖。`
`(ENG: My major in college was aquaculture. Now I do stand-up comedy. I never told my family about it—until a few days ago, when my sister secretly brought my parents to watch my performance. That’s when they found out I majored in aquaculture.)`

`This utterance may initially seem sarcastic due to its self-deprecating tone and contrast between “aquaculture” and “stand-up comedy.” However, the punchline lies in the unexpected twist that the family only now discovered the speaker’s academic background, not in verbal irony or contradiction between literal and intended meaning.

<br> 

- ### 2.2.2 Annotation tools

Unlike prior work that performs segmentation and annotation across the entire dataset, our **sarcasm-first strategy** prioritizes sarcastic utterances. Then, each is paired with a nearby non-sarcastic segment to maintain balance (speaker, and label).
The tool [LosslessCut](https://github.com/mifi/lossless-cut?tab=readme-ov-file) was applied to conduct segmentation & annotation simultaneously. 

The following document was shared with annotator for annotation instruction:

[download English](https://github.com/x-y-g/MCSD/blob/main/annotation_guideline_EN.pdf) [download Chinese](https://github.com/x-y-g/MCSD/blob/main/annotation_guidlines_CN.pdf)

<br> 

### **2.3 Inner-annotator agreement**  

To assess the reliability of our dataset, we employed a subset re-annotation process, and calculated agreement using Fleiss' Kappa.
To implement, we first extracted re-annotated samples from each annotator's work (Use Random sampling to ensure balanced representation of sarcastic and non-sarcastic utterances), then each annotator re-annotated the subset from the other two without seeing original labels. We view sarcasm as a spectrum (from strong to mild) and use a multi-tier approach, where annotators indicate their certainty (Very certain = 2, Somewhat certain = 1). After re-annotation, we calculated IAA using Fleiss' Kappa. 

The following document was shared with annotators for the re-annotation process:

[download English](https://github.com/x-y-g/MCSD/blob/main/reannotation_guidline_EN.pdf) [download Chinese](https://github.com/x-y-g/MCSD/blob/main/reannotation_guidline_CN.pdf)

<br><br> 

## 3. Ethical Considerations 🤝

Ensuring ethical practices in data collection, annotation, and usage is crucial for our dataset. The following ethical guidelines were observed during the creation of this dataset:

- **Fair use**: To ensure compliance with fair use guidelines for YouTube data in research, we utilized the YouTube Data API ( https://developers.google.com/youtube/v3/getting-started/?target=_blank) to access the videos.

- **Ethical approval**: The research and dataset creation process have been reviewed and approved by the institution ethical committee to ensure compliance with established ethical regulations.

<br><br> 

## 4. License 

Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)

You are free to:

- Share — copy and redistribute the material in any medium, format, or medium
- Adapt — remix, transform, and build upon the material for any purpose, even commercially.

Under the following terms:
- Attribution — You must give appropriate credit, provide a link to the license, and indicate if changes were made. You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use.
- ShareAlike — If you remix, transform, or build upon the material, you must distribute your contributions under the same license as the original.

No additional restrictions — You may not apply legal terms or technological measures that legally restrict others from doing anything the license permits.

Full license available at: https://creativecommons.org/licenses/by-sa/4.0/legalcode

***




