
# Multimodal Chinese Sarcasm Dataset (MCSD 1.0) 😜

We introduce the MCSD dataset, a well-curated collection of annotated stand-up comedy videos. We propose a framework that balances sarcasm’s inherent ambiguity with interpretative diversity, implementing a sarcasm-first approach and subset re-annotation to streamline the process. We standardize the collection and annotation pipeline to ensure reproducibility and support high-quality dataset creation.🤖💡

You can download the full dataset by filling in the google form, we will reply you within 1 working day. 


## 1. Dataset Overview 🧐

The dataset contains:
- **10.57 hours** ⏳ of stand-up comedy videos in Mandarin Chinese 🇨🇳🗣️.
- Multimodal data 🎥, including: **video**🎬, **audio** 🔊, and **text✏️** and the aligned transcriptions.
- A balanced set of **sarcasm and non-sarcasm** instances.


### 1.1 Data Statistics 


| Metric                  | Value        |
|-------------------------|--------------|
| **Avg. length (token)**  | 41.45        |
| **Avg. duration (s)**    | 14.07        |
| **Total duration (h)**   | 10.57        |
| **Total video segments** | 2705         |
| **No. of sarcasm**       | 1350         |
| **No. of non-sarcasm**   | 1355         |
 

### 1.2 Key Features:

- **Multimodal Complexity**: Combines spoken words with nonverbal cues (e.g., facial expressions, body language, prosody) to capture sarcasm. See the example below:

<img src="https://github.com/x-y-g/MCSD/blob/main/multimodal_exp.png" alt="Example of multimodal sarcasm" width="350" height="200"/>
[[253.mp4|https://github.com/x-y-g/MCSD/blob/main/253.mp4]]

- **Contextual Dependency**: Each video includes this context which is essential to comprehend sarcasm. See the example below:

<img src="https://github.com/x-y-g/MCSD/blob/main/context.png" alt="Example of context dependency" width="500" height="200"/>


- **Diverse Speakers**: Features **139 speakers** with different comedic and speaking styles. The example below shows the top 20 speakers.

<img src="https://github.com/x-y-g/MCSD/blob/main/speakers.png" alt="Speaker distribution" width="320" height="250"/>


## 2. Data Curation Pipeline 🛠️

The creation of **MCSD 1.0** involved the following stages:
- ### **2.1 [[Data collection]]**
- ### **2.2 [[Annotation guidelines]]**
- ### **2.3 [[Re-annotation instructions]]**
graph TD;
    A[Start: Re-Annotation Process] -->|Step 1| B[Revisit Sarcasm Definition (<5 min)]
    B -->|Step 2| C[Re-Annotate Batch 1 (66 Utterances) (<15 min)]


## 3. Ethical Considerations 🤝

Ensuring ethical practices in data collection, annotation, and usage is crucial for our dataset. The following ethical guidelines were observed during the creation of this dataset:

- **Fair use**: To ensure compliance with fair use guidelines for YouTube data in research, we utilized the YouTube Data API ( https://developers.google.com/youtube/v3/getting-started/?target=_blank) to access the videos.

- **Cultural sensitivity**: Given that the dataset includes Mandarin Chinese stand-up comedy, we’ve made efforts to ensure the content is representative of cultural diversity and that sensitive topics are handled appropriately.

- **Ethical approval**: The research and dataset creation process have been reviewed and approved by an ethical committee to ensure compliance with established ethical regulations in EU.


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




