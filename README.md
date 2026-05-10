# Project Init

sync uv
```bash
uv sync
```

Use uv venv as notebook interpreter.

## Data

Download from roboflow as zip in COCO format.

# Train

Used roboflow training data by using each annotated bounded box symbol as a training item. Trained via supervised fine tuning and 20 epochs. Two-stage training, one for simclr contrastive loss and one for classification head.

# Inference

The model inference takes in a symbol only image and classifies the symbol. Due to low training time, the model is underfitted

# Further Thoughts

This finetuned simclr only takes in the symbol and classifies it, rather than taking an image with many symbols and assigning labels for each symbol inside the original picture, which is the original goal.

I think we can LoRA finetune a simclr encoder that encodes necessary construction related symbols for a specific company or type of blueprint. Then plug and play the finetuned simclr encoder into a YOLO/bounding box/feature detection model that applies the simclr-based classifier to every symbol/feature it detects.

# References

1. https://github.com/AndrewAtanov/simclr-pytorch
2. https://www.geeksforgeeks.org/deep-learning/contrastive-learning-with-simclr-in-pytorch/
