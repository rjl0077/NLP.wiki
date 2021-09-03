ICE 1 assignment
Robert Linhart

Team Members:
Rafael Alves Moreira,
Kevin Raj,
Alejandro Munoz

Questions:
1:
In every language there are words that are used to form sentences that aren’t the subject, verb, or possible object. The stop words are effectively the words that glue the relevant information together. They won’t stop NLP from working but they are effectively noise that also takes up processing power. 
Here are plots of the most common words from the SpaceX wiki. The first has the stop words and the second has the stop words removed
![Figure 1](https://i.imgur.com/392NVdT.png)

![Figure 2](https://i.imgur.com/zFP9ug7.png)

2:
After removing the English stop words (along with some high freq numbers and the months), we can see in figure 2 that we are looking at something related to SpaceX that also contains company information. Without removing the stop words, in figure 1, its less clear what the text was about. You can still see SpaceX and Launch were present, but the text could have been just an article about a particular SpaceX launch that happened recently for example. 
Figure 2 shows way more relevant information to make estimates off of. 

3: Yes, you can show other visualizations for this data. Nltk.FreqDist() also has the tabulate function (as shown) to build a table. It is possible to use this data to make any other kind of chart from pie,bar, word cloud, etc but would require using something other than NLTK, such as MatPlotLib etc. 




