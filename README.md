# DATA & AI 5 Deep Learning Project Team 6

## Team Members
- Filipe Guimaraes
- Nathan van Nieuwstadt
- Gaëlle Clement

## Project Description
Our project uses CNN's to predict emotions from images. We used the FER2013 dataset, which contains 48x48 pixel grayscale images of faces, labeled with 7 different emotions. 
We used two different CNN's to predict the emotions, one developed by Gaëlle and one by Filipe.

## Notebooks

##### Data Preprocessing & Augmentation
In [this notebook](./Data%20Preprocessing%20and%20Augmentation/preprocessing.ipynb) you can find the steps we took to preprocess the data, so we could use it in our CNN's.


##### Model Development Elle & Model Development Filipe
In these notebooks, [Gaëlle's](./Model%20Devlopment%20and%20Training%20Elle/model_development_elle.ipynb) and [Filipe's](./Model%20Development%20and%20Training%20Filipe/model_development.ipynb), you can find two different versions of the CNN's, they were both developed by the same person, but
Filipe adjusted hyperparameters in his version that didn't work for Gaëlle's version, so she decided to add her model 
and the hyperparamters that worked for her as well to make sure.

The **evaluation** of the models can be found at the **bottom of these two notebooks**, respectively each for the CNN model above.