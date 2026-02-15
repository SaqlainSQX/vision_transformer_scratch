# 🤖 Vision Transformer (ViT) for MNIST

A lightweight implementation of the Vision Transformer architecture in PyTorch, specifically tuned for the $28 \times 28$ MNIST handwritten digit dataset. This model achieves **~93.3% accuracy** by treating images as sequences of patches.

---

## 🎨 Architecture Visual (Canvas)

GitHub renders the code below into a live architecture diagram:

```mermaid
graph TD
    %% Input Stage
    Input[Input Image: 28x28 Grayscale] --> Patches[Patch Embedding: Conv2d 7x7]
    Patches --> Flatten[Flatten to 16 Patches]
    
    %% Sequence Preparation
    Flatten --> Tokens[Add CLS Token + Positional Embedding]
    
    %% Transformer Stack
    subgraph Transformer_Encoder [Transformer Stack: 4 Blocks]
        direction TB
        Block1[Transformer Block 1] --> Block2[Transformer Block 2]
        Block2 --> Block3[Transformer Block 3]
        Block3 --> Block4[Transformer Block 4]
    end
    
    Tokens --> Transformer_Encoder
    
    %% Head Stage
    Transformer_Encoder --> CLSOut[Extract CLS Token Output]
    CLSOut --> LN[Layer Norm]
    LN --> MLP[MLP Head: Linear Layer]
    MLP --> Output[Output: 10 Class Probabilities]

    %% Styling
    style Input fill:#6366f1,color:#fff,stroke:#333
    style Output fill:#10b981,color:#fff,stroke:#333
    style Transformer_Encoder fill:#f8fafc,stroke:#94a3b8,stroke-dasharray: 5 5
