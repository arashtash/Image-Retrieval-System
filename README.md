# CIFAR 10 Image Retrieval System with CNN and SIFT

This project explores techniques in image retrieval, focusing on how images can be represented, indexed, and searched efficiently based on visual similarity. It implements and compares multiple retrieval pipelines using classical feature descriptors, deep learning embeddings, similarity metrics, inverted indexing, and vector databases.

## Description

This project develops an image retrieval system using the CIFAR-10 dataset. The system takes a query image and returns the most visually similar images from a database.

Multiple retrieval approaches are implemented and compared:

1. Feature Extraction
- **SIFT (Scale-Invariant Feature Transform)**: Keypoint detection, Descriptor extraction and Visual vocabulary construction
- **CNN Feature Extraction with VGG16**: Extraction of deep feature vectors, Comparison between convolutional layer features and fully connected layers, Analysis of spatial vs. semantic information content

2. Similarity Measures Implemented and Compared
- **Cosine Simularity**
- **Euclidean Distance**

3. Inverted Index Image Retrieval
- K-Means clustering on SIFT descriptors to produce a codebook of visual words
- Mapping each image to a histogram of visual words
- Construction of an inverted index for fast lookups
- Retrieval based on shared visual words

4. Vector Database Integration (Pinecone)
- Use of Pinecone to store and retrieve VGG16 feature embeddings
- Querying top-k closest images using cosine similarity
- Evaluation using Average Precision, Mean Average Precision (mAP), and Precision–Recall curves

## Technologies and Libraries
- Python
- NumPy
- Matplotlib
- PyTorch
- Torchvision (VGG16, CIFAR-10)
- OpenCV (SIFT)
- Scikit-learn (K-Means, preprocessing)
- SciPy (cdist)
- Pinecone Vector Database

## Author
Arash Tashakori


[Website and Contact information](https://arashtash.github.io/)


## License
MIT License

Copyright (c) 2025 Arash Tashakori

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
