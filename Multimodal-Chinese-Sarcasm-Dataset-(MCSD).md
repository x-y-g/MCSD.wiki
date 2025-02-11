# Multimodal Chinese Sarcasm Dataset (MCSD 1.0) 😜

We introduce the MCSD dataset, a well-curated collection of annotated stand-up comedy videos. We propose a framework that balances sarcasm’s inherent ambiguity with interpretative diversity, implementing a sarcasm-first approach and subset re-annotation to streamline the process. We standardize the collection and annotation pipeline to ensure reproducibility and support high-quality dataset creation.🤖💡


## Dataset Overview 🧐

The dataset contains:
- **10.57 hours** ⏳ of stand-up comedy videos in Mandarin Chinese 🇨🇳🗣️.
- Multimodal data 🎥, including: **video**🎬, **audio** 🔊, and **text✏️** and the aligned transcriptions.
- A balanced set of **sarcasm and non-sarcasm** instances.

### Data statistics 📊


| Metric                  | Value        |
|-------------------------|--------------|
| **Avg. length (token)**  | 41.45        |
| **Avg. duration (s)**    | 14.07        |
| **Total duration (h)**   | 10.57        |
| **Total video segments** | 2705         |
| **No. of sarcasm**       | 1350         |
| **No. of non-sarcasm**   | 1355         |
 

### Key Features:
- **Multimodal Complexity**: Combines spoken words with nonverbal cues (e.g., facial expressions, body language, prosody) to capture sarcasm. See the example below:

<img src="https://github.com/x-y-g/MCSD/blob/main/multimodal_exp.png" alt="Example of multimodal sarcasm" width="300" height="300"/>


- **Contextual Dependency**: Each video includes this context which is essential to comprehend sarcasm. See the example below:

![Example of context dependency](https://github.com/x-y-g/MCSD/blob/main/context.png)
<img src="https://github.com/x-y-g/MCSD/blob/main/context.png" alt="Example of context dependency" width="300" height="400"/>


- **Diverse Speakers**: Features **139 speakers** with different comedic and speaking styles. The example below shows the top 20 speakers.

<img src="https://github.com/x-y-g/MCSD/blob/main/speakers.png" alt="Speaker distribution" width="400" height="400"/>

## Data Curation Pipeline 🛠️

The creation of **MCSD 1.0** involved the following stages:
- **[Data Collection](#data-collection)**: A brief overview of the data collection process.
- **[Annotation Guidelines](#annotation-guidelines)**: How the data was annotated for sarcasm recognition.
- **[Annotation Tools and Strategy](#annotation-tools-and-strategy)**: The tools and strategies used to label data.
- **[Re-annotation Instructions](#re-annotation-instructions)**: How the data was re-annotated for quality control.


Each section is linked to more detailed instructions, giving you a deeper understanding of the process behind the dataset. 🧑‍💻


