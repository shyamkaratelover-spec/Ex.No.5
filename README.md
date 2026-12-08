# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:
To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work.

### AI Tools Required:
- ChatGPT
- Python (for engineering validation)
- Jupyter Notebook / Google Colab

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project. The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness. The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

# PROJECT TITLE AND PROBLEM STATEMENT

## Project Title

**Adversarial Robustness Amplification in Convolutional Neural Networks Through Adaptive Lightweight Defense Mechanisms**

## Problem Statement

Convolutional Neural Networks (CNNs) are commonly used for image classification. However, their predictions can become incorrect when input images contain small, intentionally modified pixel values called adversarial perturbations.

This project focuses on improving CNN reliability against FGSM and PGD attacks using lightweight image-processing methods such as Gaussian denoising, JPEG compression and bit-depth reduction.

The main challenge is to identify a suitable defense technique that reduces adversarial disturbances while maintaining image quality and classification accuracy.

## Selected Engineering Scenario

An image classification system produces incorrect predictions when it receives adversarially modified images. The system requires an efficient defense mechanism that can improve prediction reliability without significantly increasing computational requirements.

The proposed approach uses three lightweight preprocessing techniques and evaluates their performance with different CNN architectures.

**Models Considered:**
- MobileNetV2
- ShuffleNetV2
- SqueezeNet

**Techniques Considered:**
- Gaussian Denoising
- JPEG Compression
- Bit-Depth Reduction

# BASE PROMPT

Improve the robustness of CNN models against adversarial attacks using lightweight image-processing techniques.

# EXPERIMENT PROCEDURE

### Step 1 – Select the Engineering Problem

Choose one genuine problem from the student's 3rd-year or final-year project.

### Step 2 – Write the Base Prompt

Write a simple prompt describing the engineering problem without using advanced prompting techniques.

### Step 3 – Apply Different Prompting Techniques

Rewrite the same problem using at least four different prompting techniques.

### Step 4 – Run Experiments with ChatGPT

Enter the base prompt and each improved prompt into ChatGPT. Record the generated responses separately and observe the differences in the solutions.

### Step 5 – Evaluate Responses

Compare the generated responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.

Analyse whether improved prompts generate more detailed and useful engineering solutions than the base prompt.

### Step 6 – Select the Best Prompt

Identify the prompting technique that produces the most suitable response and prepare a refined final prompt.

### Step 7 – Engineering Validation

Identify suitable CNN models, defense techniques and evaluation metrics to assess the proposed solution.

# APPLICATION OF DIFFERENT PROMPTING TECHNIQUES

## 1. Straightforward Prompting

**Meaning:** Giving a direct and simple instruction to the AI without assigning a special role or providing additional background information.

### PROMPT

Suggest an effective way to protect CNN-based image classification models from FGSM and PGD adversarial attacks.

Explain how Gaussian denoising, JPEG compression and bit-depth reduction can help improve classification reliability. Mention the advantages and limitations of each technique.

### ChatGPT Output

**Lightweight Defense Methods for CNN Models**

Three image-processing methods can be considered to reduce the effect of adversarial perturbations.

**1. Gaussian Denoising**
- Applies a smoothing filter to reduce unwanted image variations.
- Helps remove certain types of local noise.
- Limitation: Excessive smoothing may remove important image features.

**2. JPEG Compression**
- Compresses images by reducing less significant frequency information.
- May reduce some high-frequency disturbances.
- Limitation: Compression can affect image quality.

**3. Bit-Depth Reduction**
- Reduces the number of intensity levels used to represent pixels.
- Can remove small pixel-level variations.
- Limitation: Fine image details may be lost.

**Proposed Approach:**

1. Receive the input image.
2. Apply a selected preprocessing technique.
3. Pass the processed image to the CNN model.
4. Generate the classification result.
5. Compare the result with the original prediction.

**Conclusion:** Lightweight preprocessing methods can be evaluated to improve CNN robustness while considering their effect on image quality and accuracy.

---

## 2. Role-Based Prompting

**Meaning:** Assigning a specific professional role to the AI to obtain a response based on the knowledge and perspective of that role.

### PROMPT

Act as a computer vision engineer specializing in deep learning and image classification.

Your task is to propose a lightweight defense approach for CNN models against FGSM and PGD adversarial attacks.

Use Gaussian denoising, JPEG compression and bit-depth reduction.

Explain:
1. The purpose of each defense technique.
2. How these techniques can be integrated into a CNN pipeline.
3. Their advantages and limitations.
4. How to measure the effectiveness of the proposed approach.

Present the solution in a technical but understandable format.

### ChatGPT Output

**Proposed Defense Architecture**

A preprocessing-based defense architecture can be introduced before the CNN classification stage.

**1. Image Preprocessing**

- Gaussian denoising reduces selected local image disturbances.
- JPEG compression modifies image frequency information.
- Bit-depth reduction limits pixel intensity variations.

**2. CNN Integration**

The processed images can be supplied to MobileNetV2, ShuffleNetV2 and SqueezeNet for classification.

**3. Performance Evaluation**

The proposed defense can be assessed using:
- Classification accuracy.
- Adversarial accuracy.
- Processing time.
- Memory consumption.

**4. Limitations**

Different attacks may respond differently to preprocessing. Some defense techniques may also reduce the accuracy of clean images.

**Conclusion:** A computer vision system should evaluate all three techniques and select the method that provides a suitable balance between robustness and computational efficiency.

---

## 3. Context-Based Prompting

**Meaning:** Providing detailed background information about the project so that the AI can generate a solution that matches the actual engineering requirements.

### PROMPT

I am working on an engineering project titled "Adversarial Robustness Amplification in Convolutional Neural Networks Through Adaptive Lightweight Defense Mechanisms".

The project focuses on protecting image classification models against FGSM and PGD adversarial attacks.

The CNN architectures considered are MobileNetV2, ShuffleNetV2 and SqueezeNet. The defense methods are Gaussian denoising, JPEG compression and bit-depth reduction.

Suggest a project-specific adaptive defense framework.

Your response should include:

1. Overall system architecture.
2. Working procedure of the three defense methods.
3. A method for comparing their performance.
4. Evaluation metrics for CNN models.
5. Possible limitations and improvements.

Use clear technical explanations and present the solution in an organized format.

### ChatGPT Output

**Project-Specific Adaptive Defense Framework**

The proposed framework uses image preprocessing techniques to reduce selected adversarial disturbances before passing images to the CNN classification models.

**1. System Architecture**

Input Image → Adversarial Image → Defense Selection → Image Preprocessing → CNN Model → Classification Output

**2. Defense Selection**

| Image Characteristics | Technique |
|---|---|
| Local image noise | Gaussian denoising |
| High-frequency disturbances | JPEG compression |
| Small pixel variations | Bit-depth reduction |

The framework can compare the performance of each technique on validation data and choose a suitable method based on measured results.

**3. CNN Model Integration**

The selected image is passed through one of the following models:

- MobileNetV2
- ShuffleNetV2
- SqueezeNet

**4. Evaluation Metrics**

- Clean Accuracy: Measures performance on original images.
- Adversarial Accuracy: Measures performance on attacked images.
- Robustness: Measures the model's ability to maintain correct predictions under attack.
- Inference Time: Measures processing speed.
- Memory Usage: Measures computational requirements.

**5. Limitations and Improvements**

- Preprocessing may remove useful image details.
- Different attacks may require different defense methods.
- Defense selection must be evaluated using unseen test data.
- Combining multiple techniques may increase processing time.

**Conclusion:** A project-specific defense framework allows the three preprocessing techniques to be compared systematically and helps identify a suitable solution for the selected CNN models.

---

## 4. Step-by-Step Prompting

**Meaning:** Dividing a complex engineering task into smaller, ordered instructions so that the AI produces a structured solution.

### PROMPT

Act as a machine learning project assistant.

Explain how to develop and evaluate a lightweight defense system for CNN models against adversarial attacks.

Follow these steps:

**Step 1:** Explain the problem caused by adversarial images.

**Step 2:** Describe FGSM and PGD attacks.

**Step 3:** Explain Gaussian denoising, JPEG compression and bit-depth reduction.

**Step 4:** Show how the defense techniques can be connected with CNN models.

**Step 5:** Describe the testing procedure.

**Step 6:** List the evaluation metrics and expected observations.

Use simple technical language and numbered headings.

### ChatGPT Output

**Development of a Lightweight CNN Defense System**

**Step 1 – Problem Identification**

CNN models may produce incorrect classifications when input images contain adversarial perturbations. Therefore, preprocessing methods can be evaluated to improve their reliability.

**Step 2 – Understanding the Attacks**

- FGSM: Generates adversarial examples using gradient information in a single update.
- PGD: Generates adversarial examples through repeated gradient-based updates.

**Step 3 – Applying Defense Techniques**

- Gaussian denoising: Smooths image variations.
- JPEG compression: Reduces certain frequency components.
- Bit-depth reduction: Reduces pixel intensity levels.

**Step 4 – CNN Integration**

The processed images are supplied to MobileNetV2, ShuffleNetV2 and SqueezeNet for classification.

**Step 5 – Testing Procedure**

1. Prepare original test images.
2. Generate FGSM and PGD adversarial examples.
3. Apply each defense technique separately.
4. Test the resulting images using the CNN models.
5. Record and compare the predictions.

**Step 6 – Evaluation**

Use clean accuracy, adversarial accuracy, inference time and memory usage to compare performance.

**Expected Observation:** Different defense techniques may produce different results depending on the CNN architecture and attack strength. The best technique should be selected based on experimental measurements.

# COMPARISON OF BASE PROMPT AND IMPROVED PROMPTS

| Prompt Type | Response Quality | Technical Detail | Main Observation |
|---|---|---|---|
| Base Prompt | Basic | Limited | Gives a general solution |
| Straightforward | Good | Moderate | Explains the techniques directly |
| Role-Based | Very Good | Detailed | Provides an engineering perspective |
| Context-Based | Very Good | Project-specific | Connects the solution with project requirements |
| Step-by-Step | Very Good | Well organized | Explains the development and testing process |

# EVALUATION TABLE

The responses are evaluated using a five-point scale.

<text color="secondary" size="xs">5 = Excellent, 4 = Very Good, 3 = Good, 2 = Average, 1 = Needs Improvement.</text>

| Evaluation Criteria | Base | Straightforward | Role-Based | Context-Based | Step-by-Step |
|---|---:|---:|---:|---:|---:|
| Relevance | 3 | 4 | 5 | 5 | 5 |
| Accuracy | 3 | 4 | 4 | 4 | 4 |
| Completeness | 2 | 3 | 4 | 5 | 4 |
| Clarity | 3 | 5 | 4 | 4 | 5 |
| Feasibility | 2 | 3 | 4 | 5 | 4 |
| Usefulness | 2 | 4 | 4 | 5 | 4 |
| **Total / 30** | **15** | **23** | **25** | **28** | **26** |

# ANALYSIS AND OBSERVATIONS

1. The base prompt generated a general explanation but did not provide a detailed engineering workflow.
2. Straightforward prompting improved the response by clearly mentioning the required defense techniques.
3. Role-based prompting provided explanations from a computer vision engineering perspective.
4. Context-based prompting generated a project-oriented solution by including the CNN architectures and attack methods.
5. Step-by-step prompting produced a clear sequence for development, testing and evaluation.

**Overall Observation:**

The quality of AI-generated responses improved when the prompts included clear instructions and relevant project information. Context-based prompting provided the most complete response, while step-by-step prompting offered a better organized development procedure.

# FINAL SELECTED PROMPTING TECHNIQUE

**Selected Technique: Context-Based Prompting**

**Reason for Selection:**

Context-based prompting was selected because it provides the AI with the complete project background, including the problem, CNN architectures, adversarial attacks and defense methods. This helps generate solutions that are more relevant to the actual engineering requirements.

# REFINED / FINAL PROMPT

Act as a computer vision research assistant.

I am developing an adaptive lightweight defense framework for CNN-based image classification against FGSM and PGD adversarial attacks.

The project uses MobileNetV2, ShuffleNetV2 and SqueezeNet, with Gaussian denoising, JPEG compression and bit-depth reduction as candidate defense techniques.

Design a project-specific evaluation framework that:

1. Explains the complete system workflow.
2. Compares the three defense techniques.
3. Explains their integration with the selected CNN architectures.
4. Evaluates clean and adversarial classification accuracy.
5. Considers inference time and memory requirements.
6. Identifies limitations and possible improvements.

Present the solution using a flowchart, comparison table and clear technical explanations. Do not assume experimental results; distinguish proposed methods from verified findings.

# ENGINEERING VALIDATION

The proposed framework can be validated using Python and Google Colab.

| Parameter | Validation Method |
|---|---|
| CNN Architectures | Test MobileNetV2, ShuffleNetV2 and SqueezeNet |
| Adversarial Attacks | Generate FGSM and PGD test images |
| Defense Methods | Apply the three selected preprocessing techniques |
| Clean Accuracy | Evaluate original test images |
| Adversarial Accuracy | Evaluate attacked images |
| Defense Performance | Compare defended and undefended predictions |
| Inference Time | Measure image-processing and prediction time |
| Memory Usage | Record memory requirements |

**Validation Procedure:**

1. Select a suitable image classification dataset.
2. Load and evaluate the selected CNN models on clean images.
3. Generate adversarial test images using FGSM and PGD.
4. Apply Gaussian denoising, JPEG compression and bit-depth reduction separately.
5. Evaluate the processed images using the CNN models.
6. Compare classification accuracy, inference time and memory usage.
7. Identify the technique that provides the best balance between robustness and computational cost.

**Validation Note:** Actual performance values must be obtained by executing the experiments. The three preprocessing techniques are candidates for testing and are not guaranteed to defend against all adversarial attacks.

# Conclusion

Different prompting techniques were applied to the selected CNN adversarial robustness engineering problem using ChatGPT. The generated solutions were compared based on relevance, accuracy, completeness, clarity, feasibility and usefulness. Context-based prompting provided the most complete project-specific response, while step-by-step prompting helped organize the implementation and evaluation process. The experiment demonstrates that providing clear instructions and sufficient technical context improves the usefulness of AI-generated engineering solutions.

# RESULT: The prompt for the above said problem executed successfully
