# Mask & Species Classifier

## What is the model classifying?
This model classifies whether a face is wearing a mask correctly, incorrectly, not wearing a mask, or detects if the subject is a human or a gorilla. It also includes a "None" class for empty background.

## What dataset are you using?
I used images collected from open-source datasets and curated samples. Each class contains thousands of images to improve accuracy.

## Name
Tianshun Wu

## What are the classes in the model?
1. with_mask  
2. without_mask  
3. mask_weared_incorrect  
4. Human  
5. Gorilla  
6. None  

## How many examples per class did you use?
- with_mask: 2994 images  
- without_mask: 2994 images  
- mask_weared_incorrect: 2994 images  
- Human: 2994 images  
- Gorilla: 4937 images  
- None: 157 images  

## What meta-parameters did you use for training?
- Epochs: (50)  
- Batch size: (16)  
- Learning rate: (0.0101)  

https://drive.google.com/file/d/1rNDnulgolCn-mXAcYg_xL05gqGpuMg-2/view?usp=sharing (link to project.tm)

https://youtu.be/2BAiyd7KGr8 (video)
---

## Questions

**What strategies did you employ to achieve good performance?**  
I balanced the dataset across most classes, tried to use more gorilla samples to improve generalization, and added a “None” class to reduce false positives.

**Under what circumstances did the model fail? Why?**  
There will be errors in identifying whether a person is wearing a mask properly, probably because it is impossible to accurately identify the two differences.

**Which classes and class types were difficult to train? How did you overcome the issue?**  
The “mask_weared_incorrect” class is difficult to train, and the gorilla data is too different from the other classes. All I can do now is to increase the amount of data to reduce false positives.

**Was it difficult to achieve good performance while increasing the number of classes? Why?**  
Yes, because more classes mean finer distinctions, and the model must learn subtle differences (e.g., with_mask vs mask_weared_incorrect).  

**How robust is your model to changes in the environment?**  
Moderately robust. It works under normal lighting and backgrounds but performance decreases with strong shadows, unusual angles, or low resolution.  

**Were you surprised by how well the model learned certain classes?**  
Yes, the model distinguished gorillas from humans with very high accuracy, likely due to strong visual differences.  
