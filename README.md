# Vision Transformer using pytorch for MNIST dataset digit classification

**Architecture**:
![sion-transformer-architecture](https://github.com/user-attachments/assets/6559d1ba-e4e4-482c-819e-afc0d557b358)



In the notebook, I tried implementing a mini Vision transformer and trained it on the MNIST dataset.  
The transformer design: 4 Transformer blocks, 4 Attention heads, Embedding dimension of 20. MLP part of transformer block projects the 20 dimensional embeddings into 64 dimensions and then back again to 20 dimensions.


## requirements 

- torch
- torchvision
- matplotlib
