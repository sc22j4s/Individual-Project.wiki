# Individual Project - Cadenza Challenge Task 1

## Dataset Processing

Regarding the objectives states in the project outline, the first thing needed to be done was to analyse the different features of the training dataset. This is accomplished by introducing a new column to the table - "characteristics", containing a dictionary of tags which are distributed across all songs in the dataset. The project will later use this to infer any relationships between the outcomes of scores with similar features to each other.

The specific dataset categorisation can be found in 'tags.py'.

## Model prototyping

For clarity, the implementation of the 'Music Enhancer' component can be decomposed into five key stages:

* Demixing
* Applying linear gains
* Remixing to stereo
* Amplification
* Output

## Model evaluation

