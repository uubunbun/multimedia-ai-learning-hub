
# Section 6 – Applications, Evaluation, and Limitations

**Author:** 陳妤恩

**Student ID:** 1120365

---

## 1. Introduction and Technical Explanation

- Accuracy and Task-Specific Evaluation Metrics:
  AI performance must be evaluated using appropriate metrics based on the specific task. Accuracy measures the proportion of correct predictions among all predictions, while Precision, Recall, and F1-score provide additional information about classification performance. For object detection and image segmentation, IoU and mAP are commonly used to evaluate localization and prediction quality. Speech recognition systems use Word Error Rate (WER) to measure transcription errors. Therefore, a single metric cannot fully represent the performance of every multimedia AI system.
  (https://scikit-learn.org/stable/modules/model_evaluation.html?utm_source)
  
- Robustness:
  Robustness refers to the ability of an AI system to maintain reliable performance under different conditions. Multimedia AI systems may encounter changes in lighting, image quality, background noise, accents, or unexpected input data. These environmental changes can affect the accuracy of image recognition, object detection, and speech recognition. To improve robustness, AI systems should be tested under various conditions rather than only using ideal testing environments. Continuous monitoring and additional testing can help identify performance problems after deployment.
  (https://www.nist.gov/itl/ai-risk-management-framework?utm_source)
  
- AI Bias:
  AI bias occurs when an AI system produces unfair or unequal results for different groups of people. One possible cause is an unbalanced or unrepresentative training dataset, which may cause the model to perform better for some groups than others. For example, facial recognition systems may show different error rates across demographic groups. Bias can affect image recognition, speech recognition, and other AI applications. To reduce bias, developers should use diverse datasets, evaluate model performance across different groups, and regularly review potential unfair outcomes.
  (https://doi.org/10.6028/NIST.SP.1270?utm_source=chatgpt.com)
  (https://pages.nist.gov/frvt/html/frvt_demographics.html?utm_source)
  
- Privacy:
  Privacy is an important concern when AI systems collect, process, and store personal information. Multimedia AI applications may use facial images, voice recordings, videos, and other sensitive data for training or prediction. If personal information is collected or processed without appropriate protection, it may lead to data leakage, unauthorized access, or misuse. Developers should apply data protection measures, limit unnecessary data collection, and obtain appropriate consent when required. Privacy protection should be considered throughout the development and deployment of AI systems.
  (https://ico.org.uk/media/for-organizations/documents/4022261/how-to-use-ai-and-personal-data.pdf?utm_source)
  (https://www.nist.gov/itl/ai-risk-management-framework?utm_source)
  
- Copyright:
  Copyright is an important legal issue in multimedia AI, especially in generative AI applications. AI models may be trained using images, videos, music, and written materials that are protected by copyright. This raises questions about whether copyrighted materials can be used for AI training and who owns the copyright of AI-generated content. The legal treatment of AI-generated works and training data may vary across countries and jurisdictions. Developers and users should consider licensing requirements, copyright permissions, and intellectual property risks when using AI-generated or training materials.
  (https://www.wipo.int/publications/en/details.jsp?id=4713&plang=EN&utm_source)
  (https://copyright.gov/AI/?utm_source)
  
- Real-World Deployments:
  Real-world deployment refers to the use of AI systems in practical environments rather than only in research or testing environments. Multimedia AI is widely applied in areas such as autonomous driving, medical imaging, facial recognition, voice assistants, and automatic speech transcription. Before deployment, AI systems should be tested to evaluate their accuracy, reliability, safety, and potential risks. After deployment, continuous monitoring is also necessary because real-world conditions may change and unexpected problems may occur. Successful deployment requires not only good model performance but also appropriate data protection, human oversight, and risk management.
  (https://www.nist.gov/itl/ai-risk-management-framework?utm_source)
  (https://www.nist.gov/publications/challenges-monitoring-deployed-ai-systems-center-ai-standards-and-innovation?utm_source)
  
- AI Failure Cases:
  AI failure cases refer to situations in which an AI system produces incorrect, unreliable, or unexpected results. For example, image recognition systems may misclassify objects when images contain unusual lighting, visual noise, or adversarial modifications. Speech recognition systems may also produce incorrect transcripts when recordings contain background noise or unfamiliar accents. These failures may result from limitations in training data, model design, or unexpected input conditions. To reduce failures, AI systems should undergo extensive testing, robustness evaluation, and continuous monitoring, with human intervention when necessary.
  (https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf?utm_source)
  (https://pages.nist.gov/frvt/html/frvt_demographics.html?utm_source)


## 2. Technical Illustration

### Multimedia AI Evaluation Workflow

The following workflow illustrates the main stages of a multimedia AI system, from input data to evaluation and improvement.

```mermaid
flowchart TD
    A["Input Data<br/>Image / Video / Audio"]
    B["Preprocessing<br/>Resize / Normalize / Noise Reduction"]
    C["AI Model<br/>Classification / Detection / Recognition / Generation"]
    D["Model Output<br/>Predictions / Generated Results"]
    E["Evaluation<br/>Accuracy / IoU / WER / FID"]
    F["Analysis and Improvement<br/>Robustness / Bias / Limitations"]

    A --> B --> C --> D --> E --> F
    F -.-> B
```
## 3. Technical Comparison

### Task-Specific Evaluation Metrics Comparison

Different AI tasks require different evaluation metrics to measure their performance. The following table compares commonly used evaluation metrics for different AI applications.

| AI Task | Evaluation Metrics | Purpose |
|---|---|---|
| Image Classification | Accuracy, Precision, Recall, F1-score | Measure classification performance |
| Object Detection | IoU, mAP | Measure object localization and detection performance |
| Image Segmentation | IoU, Dice Score | Measure pixel-level segmentation accuracy |
| Speech Recognition | WER, CER | Measure transcription errors |
| Audio Classification | Accuracy, F1-score | Measure sound classification performance |
| Image Generation | FID, CLIPScore | Evaluate image quality and text-image alignment |

## 4. Real-World Applications

### Application 1

(To be completed with citation)

### Application 2

(To be completed with citation)

## 5. Curated Learning Resources

### Resource 1

- Title:
- Author / Organization:
- Type and Year:
- DOI / URL:
- Supported Concept:
- Learning Value:

### Resource 2

- Title:
- Author / Organization:
- Type and Year:
- DOI / URL:
- Supported Concept:
- Learning Value:

### Resource 3

- Title:
- Author / Organization:
- Type and Year:
- DOI / URL:
- Supported Concept:
- Learning Value:

### Resource 4

- Title:
- Author / Organization:
- Type and Year:
- DOI / URL:
- Supported Concept:
- Learning Value:

### Resource 5

- Title:
- Author / Organization:
- Type and Year:
- DOI / URL:
- Supported Concept:
- Learning Value:

## 6. Related Learning Modules

- [Image Classification and Object Detection](section-2.md)
- [Image Segmentation and Visual Understanding](section-3.md)
- [Speech and Audio Intelligence](section-4.md)
- [Generative AI for Multimedia](section-5.md)

(Explain the conceptual relationships.)

## 7. Learning Reflection

- Key Learning Points:
- Limitation or Misconception:
- Verified Technical Claim:

(To be completed in approximately 100–150 words.)

## 8. AI and Source Use

(To be completed)

---

---

[← Previous: Section 5](section-5.md) |
[Back to Homepage](README.md)
