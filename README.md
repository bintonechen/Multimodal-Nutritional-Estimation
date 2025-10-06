# Beyond Text: How Images Compensate for Missing Quantitative Data in Multimodal Nutritional Estimation

This project investigates how food images can compensate for missing per-ingredient mass data in nutritional estimation tasks. 
Three parallel pipelines, text-only, image-only, and multimodal, are implemented using domain-specific mod- els: DistilBERT for text and ResNet18 for images. 
This study also explores various multimodal fusion architectures to identify the most effective strategy to combine data modalities.

The workflow includes:

- Data preprocessing

- Model training/fine-tuning with text input

- Model training/fine-tuning with image input

- Multimodal model training and evaluation using various fusion techniques with both text and image inputs

---

## ⚠️ Critical Setup Step

Before running anything, please follow these steps:

1. **Download the raw dataset** from the following link:  
   👉 https://drive.google.com/file/d/1zHtD3L7wq-oViWDrso1sV-XxZumewCED/view?usp=drive_link

2. **Replace** the empty `raw_data/` folder inside the project directory with the downloaded folder.

This folder contains all necessary metadata and images required for preprocessing and model training.

---

## Project Structure
- **`raw_data/`**: Contains raw data from the Nutrition5K dataset (CSV metadata + PNG images).

- **`processed_data/`**: Stores preprocessed data and normalised labels for training.

- **`requirements.txt`**: Lists all Python dependencies.

- **`Notebooks`**:
  - `data_preprocessing.ipynb`: Prepares and processes the raw data.
  - `estimation_with_text_input.ipynb`: Runs the text-based pipeline using DistilBERT.
  - `estimation_with_images.ipynb`: Runs the image-based pipeline using ResNet18.
  - `modular_multimodal.ipynb`: Runs multimodal experiments combining text and image data using various fusion strategies.

## How to Reproduce the Results
1. **Set up the environment**:
   ```bash
   pip install -r requirements.txt
   ```
2. **Run `data_preprocessing.ipynb`**:
   - Loads raw data from `raw_data/` 
   - Generates four text variants and scales nutrition labels 
   - Saves processed data in `processed_data/`

3. **Run `destimation_with_text_input.ipynb`**:
   - Fine-tunes DistilBERT for nutrition estimation using only text input 
   - Compares performance across text variants and fine-tuning strategies

4. **Run `estimation_with_images.ipynb`**:
   - Fine-tunes ResNet18 on RGB food images 
   - Explores performance based on dataset size and fine-tuning configurations

5. **Run `modular_multimodal.ipynb`**:
   - Combines text and image inputs using different fusion techniques: early, late, attention-based, and gated fusion 
   - Evaluates various multimodal architectural strategies 
