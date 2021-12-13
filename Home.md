Welcome to the Graduation-Project-chatbot- wiki!

# This repository is STW(Share the worry) chatbot practice repository
* This includes all process about NLP with chatbot, 
* It also includes, seq2seq model, seq2seq model with attention and Transformer based model

+And we upload the Dataset.xlsx(Korean Q & A communication for chatbot)
###  The dataset: "Dataset.xlsx"
* It includes our collected dataset from AIHUB, songys/Chatbot data, created data by our team, and refined the data
* It' number is  309321, very huge dataset.
* When you need not enough datasets for chatbot, you can use it by our datsets.
-we get data from other repository: https://github.com/songys/Chatbot_data

# Datset part of it
![image](https://user-images.githubusercontent.com/74089524/145760574-0a093a75-6505-4a0f-9496-99c76f659494.png)


### We write it by pytorch and tensorflow in repsoitory

1. The practice about NLP: processing.ipynb
2. The chabot based on transformer: chatbot.ipynb
3. The emotion classification model: BadmemoryClassification.ipynb 

### The progress
* We build the model with tflite format, pb format, h5 format. 
* But we haven't deployed with server yet.
* We will deploy the server 

## Seq2seq model output:

![image](https://user-images.githubusercontent.com/74089524/145762145-9414f767-a1ae-43d7-a214-e6950284d81b.png)

## Seq2seq with attention output: 

![image](https://user-images.githubusercontent.com/74089524/145762294-4e20dd91-3827-400f-980d-4cc2cc60b9b4.png)

## Transformer model output:

![image](https://user-images.githubusercontent.com/74089524/145762411-b267da36-a1e2-4967-9131-5603a938c703.png)

### Bad memory classification  train output:

![image](https://user-images.githubusercontent.com/74089524/145762513-57083f36-f1e8-4bd8-9945-a66a5a00aa36.png)

## Bad memory classification output:
* Input: "아 오늘 너무 놀랏어...이건 무서워...  "
* Output: 

![image](https://user-images.githubusercontent.com/74089524/145762657-3e00c33e-d00d-4921-aba0-395984e67baa.png)

The related repository:
1. Application repository: https://github.com/parksubin1313/STW
2. API SERVER repository:  https://github.com/jaehyuck521/STW-server
1. 