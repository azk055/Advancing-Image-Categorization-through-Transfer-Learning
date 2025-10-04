## Readme for the Deep Learning Project 

The code for a deep learning project utilising the ResNet-152 model for transfer learning, the Mini-ImageNet dataset, and the EuroSAT dataset is available in this repository.

## Setting Up the Dataset

1. Select the Mini-ImageNet Dataset:
   - [Google Drive](https://drive.google.com/file/d/1wjrm-xWrr-Dp34gon-TQX3QOR1SKmq4B/view?usp=drive_link) is where the Mini-ImageNet dataset was obtained.
   - Use the given code to extract the dataset.
   - Data augmentation was used to construct train, validate, and test datasets.
   - For simplicity train data set is split into train, validate and test dataset. 

2. **EuroSAT Dataset:** 
   - [Google Drive] (https://drive.google.com/file/d/1hlbzbHImg7WlnEScxq4Xz_66Xm20uEbI/view?usp=drive_link) is where the EuroSAT dataset was obtained.
   - Sort the pictures into 5 groups by applying the given code.

## Training Models

1. **ResNet-152 Transfer Learning:**
   - The Mini-ImageNet dataset was utilised for transfer learning with pre-trained ResNet-152.
   - The number of classes changed in the final fully connected layer.
   - Learning rate scheduler and AdamW optimizer were employed in the training process.

2. **Optimisation Using EuroSAT Dataset:**
   - Loading and training the previously trained model on the EuroSAT dataset was the process of fine-tuning.
   - The outcomes were averaged after several runs were completed.

## Application

1. **Training:** - The Jupyter notebook {Deep Learning Project Final.ipynb} contains the training code.
   - To train the model, according to the instructions in the notebook.

2. **Evaluation:** - The notebook contains evaluation using the EuroSAT and Mini-ImageNet datasets.

3. **Loading Saved Model:** - Use `torch.load('resnet152_full_model.pth')` to load the trained model.

4. **Testing on EuroSAT Categories:** - Use the code in the notebook to test on five arranged categories from the EuroSAT dataset. The notebook contains the test results for these categories.

## Extra Information

- For deep learning tasks, PyTorch is used in the code.
- Before executing the code, make sure that the necessary dependencies are installed.