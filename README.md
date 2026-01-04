**Speech Emotion Recognition**

This project focuses on identifying human emotions from speech audio using machine learning and deep learning techniques. The goal is to classify emotions such as **happy, sad, angry, and neutral** by analyzing audio signals and extracting meaningful features.

**Problem Statement**  
Understanding emotions from speech can improve human–computer interaction, sentiment analysis, and assistive technologies. This project aims to build a model that can automatically recognize emotions from spoken audio.

**Approach**  
- Preprocessed raw speech audio data  
- Extracted audio features such as MFCCs  
- Built and compared multiple deep learning models:  
  - Convolutional Neural Network (CNN)  
  - CNN + BiLSTM + Attention  
- Evaluated models using accuracy and performance metrics  

**Tech Stack**  
- Programming Language: Python  
- Libraries & Frameworks: NumPy, Pandas, Matplotlib, TensorFlow, Keras  
- Techniques: MFCC feature extraction, CNN, BiLSTM, Attention mechanism  

**Dataset**  
The dataset consists of labeled speech audio samples representing different emotional states. Audio files were preprocessed and segmented before feature extraction.

**Results**  
- CNN model achieved ~57% accuracy  
- CNN + BiLSTM + Attention model improved performance to ~66% accuracy  

**Future Improvements**  
- Experiment with larger and more diverse datasets  
- Apply data augmentation techniques for audio  
- Tune hyperparameters for better performance  
- Explore transformer-based architectures for speech modeling  
