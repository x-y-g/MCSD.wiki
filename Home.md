
# Multimodal Chinese Sarcasm Dataset (MCSD 1.0)
📌 **DOI:** [10.34894/A0NLTQ](https://doi.org/10.34894/A0NLTQ)

This repository introduces MCSD, containing 10.57 hours of video (aligned with post-edited error-free transcriptions). The dataset achieved a Fleiss’ kappa of 0.74 (unweighted) and 0.79 (annotation certainty-weighted). Validation using a SVM achieves a 76.64% F1-score. The standardized annotation pipeline can be used to replicate the dataset curation in other languages (see `Section 2.2 Annotation process` below).🤖💡

<img src="https://github.com/x-y-g/MCSD/blob/main/image_sar.png" width="576" height="384"/>
<br><br> 

## 1. Dataset Overview 🧐

The dataset contains:
- **10.57 hours** ⏳ of stand-up comedy videos in Mandarin Chinese 🇨🇳🗣️.
- Multimodal data 🎥, including: **video**🎬, **audio** 🔊, and **text✏️** and the aligned transcriptions.
- A balanced set of **sarcasm and non-sarcasm** instances.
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
| **MCSD**         | **2025** |  **Talk Show Gala (脱口秀大会)**                              | **Mandarin Chinese**| **T, A, V**      | **Sarcasm, non-sarcasm**                                           | **10.57 h**                                       | **0.74 (unweighted) and 0.79 (certainty-weighted), Fleiss’ kappa**       |
<br><br> 

### 1.2 Key Features:

- **Multimodal Complexity**: Combines spoken words with nonverbal cues (e.g., facial expressions, body language, prosody) to capture sarcasm.
Below is an example of sarcasm expressed through multimodal cues.<br>
<img src="https://github.com/x-y-g/MCSD/blob/main/multimodal_example.png" width="360"/>
<br>

- **Contextual Dependency**: Each video includes this context which is essential to comprehend sarcasm.<br>
<img src="https://github.com/x-y-g/MCSD/blob/main/context.png" width="400"/>
<br>

- **Diverse Speakers**: Features **139 speakers** with different comedic and speaking styles.
Utterance distribution for the top 10 speakers. Overall, 139 speakers are included, each contributing a balanced number of sarcastic and non-sarcastic instances.<br>
<img src="https://github.com/x-y-g/MCSD/blob/main/speaker_example.png" width="360"/>
<br><br> 

## Data Curation Pipeline 🛠️

This pipeline outlines our annotation process and can serve as a framework for curating sarcasm datasets in other languages and domains.🌐

---

### **2.1 Data collection** 

The source of the dataset plays a crucial role, as it reflects the nuanced and culturally grounded expressions of sarcasm. While our current dataset is based on stand-up comedy, other diverse sources such as social media dialogues and public debates may offer broader sarcasm varieties.

--- 

### **2.2 Annotation Process**

#### 🔹 2.2.1 Annotation Guidelines

Given the cultural and contextual variability in sarcasm interpretation, we developed a comprehensive annotation guideline to ensure annotator consistency without constraining their interpretative flexibility.

Our guideline includes:
- (a) A working definition and key features of sarcasm  
- (b) Annotated examples of sarcastic and non-sarcastic utterances  
- (c) Self-evaluation exercises to calibrate annotator understanding  

📄 **Download definitions:**  
[English](https://github.com/x-y-g/MCSD/blob/main/definition_EN.pdf) | [Chinese](https://github.com/x-y-g/MCSD/blob/main/definition_CN.pdf)

To ensure quality, annotators with a background in linguistics were selected and trained. We conducted weekly review meetings to resolve ambiguous cases collaboratively and improve label alignment over time.

#### 💬 Examples of Ambiguous Cases

Here are two examples where annotation labels were finalized through discussion:

---

**[ambiguous1 (video)](https://github.com/x-y-g/MCSD/blob/main/141.mp4)**  
`Transcript:`  
_关键是，他还在那儿啊，跑得快的拍个灯。跑不动的，换个人，这是什么能量守候，把我们的动能全转化成他的无能。_  
(ENG:_The key is, he's still standing there. Those who can run, tap the light. If you can't, get someone else. What kind of energy guarding is this? Turning all our energy into his incompetence._)

Analysis:
Initially labeled as sarcastic due to rhetorical and metaphorical cues. After discussion, annotators agreed the speaker was making a literal critique rather than expressing irony.  
✅ Final label: `non-sarcastic`

---

**[ambiguous2 (video)](https://github.com/x-y-g/MCSD/blob/main/846.mp4)**  
`Transcript:`  
_我大学专业是水产养殖。现在讲脱口秀，一直没告诉家里这个事，直到前几天，我妹妹偷带我爸妈过来看我演出，他们才知道我学的是水产养殖。_  
(ENG:_My major in college was aquaculture. Now I do stand-up comedy. I never told my family—until a few days ago, when my sister secretly brought my parents to my show. That’s when they found out I majored in aquaculture._)

Analysis:
Though self-deprecating, the humor lies in the reveal, not in irony. Annotators agreed it is a humorous anecdote, not sarcasm.  
✅ Final label:`non-sarcastic`

---

#### 🛠️ 2.2.2 Annotation Tools

Unlike prior work that performs segmentation and annotation across an entire corpus, our **sarcasm-first strategy** prioritizes sarcastic utterances. Each sarcastic clip is paired with a nearby non-sarcastic segment to ensure label and speaker balance.

We used [LosslessCut](https://github.com/mifi/lossless-cut?tab=readme-ov-file) to perform segmentation and annotation simultaneously.

📄 **Download annotation instruction document:**  
[English](https://github.com/x-y-g/MCSD/blob/main/annotation_guideline_EN.pdf) | [Chinese](https://github.com/x-y-g/MCSD/blob/main/annotation_guidlines_CN.pdf)

---

### **2.3 Inter-Annotator Agreement (IAA)**

To assess annotation reliability, we used a **subset re-annotation strategy** and calculated agreement using Fleiss' Kappa.

Process overview:
1. Randomly sample 10–20% of each annotator’s labeled data (balanced across sarcastic and non-sarcastic classes).
2. Each annotator re-annotates the other’s samples without access to original labels.
3. Annotators also indicate certainty levels:  
   - `Very certain = 2`  
   - `Somewhat certain = 1`
4. Final agreement scores:  
   - Unweighted Fleiss’ Kappa: `0.74`  
   - Certainty-weighted Fleiss’ Kappa: `0.79`

📄 **Download re-annotation guideline:**  
[English](https://github.com/x-y-g/MCSD/blob/main/reannotation_guidline_EN.pdf) | [Chinese](https://github.com/x-y-g/MCSD/blob/main/reannotation_guidline_CN.pdf)

<br>

## 3. Ethical Considerations 🤝

Ensuring ethical practices in data collection, annotation, and usage is crucial for our dataset. The following ethical guidelines were observed during the creation of this dataset:

- **Fair use**: We ensure compliance with fair use guidelines for YouTube data in research. We have joint the [YouTube Researcher Program](https://research.youtube/) and are eligible to use YouTube data in research.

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
<br><br> 

## 📚 Citation 
### Related Paper
X. Gao, B. X. Wang, M. Zhang, S. Huang, Z. Li, S. Nayak, and M. Coler, “A Multimodal Chinese Dataset for Cross-lingual Sarcasm Detection,” in Proc. Interspeech 2025, Rotterdam, The Netherlands, Aug. 17–21, 2025 (in press).

### Dataset
Gao, Xiyuan; Bruce Xiao Wang; Meiling Zhang; Shuming Huang; Zhu Li; Shekhar Nayak; Matt Coler, 2025, "MCSD 1.0 - Multimodal Chinese Sarcasm Dataset", https://doi.org/10.34894/A0NLTQ, DataverseNL, V1



