# 🔬 Cancer Stage Classification & Automated Medical Report Generation

⚠️ GPU Required: This system utilizes a CNN (VGG16) for image classification and a LLaMA model for medical guidance — GPU acceleration is recommended for efficient processing.

📌 Overview

This repository provides two Python scripts for classifying cancer stages from images and generating medical reports using machine-learning and NLP models:

🧪 Script 1 — Training & Prediction (CLI Version)

Trains a VGG16-based CNN to classify cancer stage images into:

Begin, Early, Pre, Post

Supports single or batch predictions

Generates medical advice using LLaMA-3B

Creates PDF reports with predictions + advice

Runs without a UI

🖥️ Script 2 — Streamlit Web Application

Loads the trained model

Allows image upload & batch processing

Displays predictions with visualization

Generates downloadable PDF medical reports

✨ Key Features
Feature	Description
🖼️ Image Classification	Fine-tuned VGG16 model detects cancer progression stage
🎛️ Data Augmentation	Random flips, rotations, brightness changes for robustness
🤖 Medical Advice	AI-generated guidance via LLaMA-3B model
📄 PDF Reports	Clear documentation of results & recommendations
📂 Batch Support	Predict multiple images at once

# 🛠️ Requirements

Python 3.8+  

TensorFlow 2.x  

PyTorch (for LLaMA)  

Transformers (HuggingFace)  

NumPy, Matplotlib  

FPDF (PDF Export)  

# 📂 Directory Setup  

Organize your dataset as:

dataset/  
 ├── begin/  
 ├── early/  
 ├── pre/  
 ├── post/  


Supported formats: .jpg, .jpeg, .png

# 🔧 Installation & Setup
git clone <your-repo-link>
cd <your-project>

🧠 Download Required Models
CNN Model (Pre-trained)


# LLaMA-3B Model

Option 1 — Load from HuggingFace:

from transformers import AutoTokenizer, AutoModelForCausalLM

tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.2-3B-Instruct")
model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-3.2-3B-Instruct")


Option 2 — Local Download
(Drive folder link: insert your link here)



# 📊 Output
During Training:

Saved Models:

best_model.h5 — best validation accuracy

cancer_stage_classifier_vgg16_final.h5 — final trained model

Training logs with metrics

Prediction:

Console: stage prediction + confidence score + medical advice

Visualization: plotted results with labels

Generated PDF medical report

# ⚖️ Disclaimer

This project is educational and not a substitute for professional medical diagnosis.
Use responsibly and perform additional validation for clinical applications.
