# Applying NLP for topic modelling in a real-life context  


## 1. Introduction
The PureGym Group, founded in 2008, is one of the world’s largest value-based fitness operators, serving approximately two million members across around 600 
gym locations, particularly in the United Kingdom, Denmark, and Switzerland. Operating within an increasingly competitive fitness industry, PureGym 
differentiates itself through a customer-centric value proposition that emphasises 
affordability, flexible memberships, high-quality facilities, and 24-hour access. 
This study aims to extract actionable insights from customer review data to better 
understand customer sentiment, key themes influencing member experiences, and factors that shape customer behaviour within PureGym’s value-based model. 
To achieve this aim, the study applies data science and natural language processing techniques, including sentiment analysis and topic modelling, to 
systematically analyse large-scale textual feedback from both review sites, Trustpilot and Google. These methods enable the identification of recurring 
topics, sentiment patterns, and areas of strength or improvement, supporting evidence-based decision-making aligned with PureGym’s customer-centric 
strategy and organisational mission.  

## 2 Dataset 
## 2.1 Project dataset 
This study used two real-world datasets comprising twelve months of customer review data from Google reviews and Trustpilot, which were utilised. The Google reviews dataset contains 23,250 individual customer reviews (7 features), while the Trustpilot dataset comprises 16,673 reviews (15 features). Each dataset includes information on gym location, review date, review score, and textual 
review content, providing a substantial corpus of structured and unstructured data for analysis. 

## 3. Methods 
## 3.1.  Description of the Methodologies Used for Analysis
This study applied a multi-method text analytics approach to analyse negative customer reviews collected from Google Reviews and Trustpilot. The datasets 
were cleaned, filtered for negative sentiment, and merged into a single corpus. Text preprocessing techniques, including tokenisation, stopword removal, and lemmatisation, were applied to standardise the data and reduce noise. Topic modelling was conducted using both classical and transformer-based methods. Latent Dirichlet Allocation (LDA) was implemented using Gensim to identify probabilistic latent themes, supported by visualisation through pyLDAvis. 
In parallel, BERTopic was employed to generate semantically coherent topics. Emotion analysis was performed using a BERT-based emotion classification model to identify dominant emotional drivers, with a focused analysis on anger related reviews. Additionally, a LLM (Falcon-7B-Instruct) was used to extract key topics from individual reviews and to generate actionable insights from aggregated themes. 

## 4. Experiments and Results  
## 4.1. Conducting initial data investigation 
## 4.1.1 Google overall review  
The reviews show the most frequently used words through both a histogram and a word cloud. The findings highlight that the most common terms, such as gym, equipment, great, staff, clean, and friendly, reflect positive experiences centred around the quality of facilities, helpful staff, cleanliness, and overall satisfaction Figure. 
![Screenshot](Google_review_histogram_and_word_cloud.png)


## 4.1.2 Google negative review  
The visualisations indicate that most negative feedback centres around poor 
maintenance of equipment and facilities, cleanliness issues, staff performance, 
and overall management or crowding concerns. While the gym is frequently 
mentioned, the tone of these mentions reflects dissatisfaction with the quality of 
experience and service Figure.
![Screenshot](Google_negative_review_histogram_and_word_cloud.png)

## 4.1.3 Trustpilot overall review  
Both visualisations reveal that Trustpilot reviews for the gym are largely positive, 
emphasising satisfaction with the equipment, staff friendliness, cleanliness, and 
overall gym experience. The frequent appearance of positive descriptors like 
“great” and “good” suggests that users generally have a favourable opinion. 
Figure. 
![Screenshot](Trustpilot_review_histogram_and_word_cloud.png)

## 4.1.4 Trustpilot negative review  
The overwhelmingly negative reviews centre around the gym’s equipment, 
consistently described as broken and unreliable. Staff responsiveness is also a 
major concern, with complaints about unhelpful personnel and scheduling issues. 
Frequent mentions of “gym” and “machines” highlight significant operational 
problems, indicating a need for immediate attention and improvements to 
member satisfaction Figure. 
![Screenshot](Trustpilot_review_histogram_and_word_cloud_.png)

## 4.1.5 BERTopic on merging negative reviews 
The review data highlights persistent problems with air quality, cleanliness, 
equipment, staff responsiveness, and operational inefficiencies. The sheer 
volume of negative feedback, particularly concerning equipment and facility 
issues, indicates a severe failure in delivering a satisfactory customer 
experience. Essentially, the gym is experiencing significant operational and 
service failures, resulting in widespread dissatisfaction and a deeply negative 
overall sentiment Figure. 
![Screenshot](Bar_chart_of_the_topics.png)

![Screenshot](Table_Topic_Clusters_Description.png)

## 4.1.6 Google and Trustpilot reviews for Top 30 locations 
The Word cloud highlights intense dissatisfaction with the gym’s equipment. 
Broken, dirty, and malfunctioning machines dominate the reviews, signalling a 
critical failure in core operations. This severely impacts customer experience, 
indicating a need for immediate repairs, maintenance, and potentially a re-evaluation of the gym’s offerings. Overall, the picture painted is one of a severely substandard and frustrating environment Figure.
![Screenshot](word_cloud.png)

## 4.2. Conducting emotion analysis  
## 4.2.1 Google reviews 
The emotion distribution indicates that anger is the primary driver of negative 
Google reviews, far exceeding all other emotions. This suggests that customers 
are experiencing strong frustration, likely due to recurring and unresolved 
problems such as overcrowding, equipment shortages, poor maintenance, or 
staff interactions. Sadness is the second most common emotion, reflecting 
disappointment and unmet expectations, particularly where service quality has 
declined over time. Joy also appears, likely representing mixed or sarcastic 
comments where minor positives are mentioned despite an overall negative 
experience. Fear occurs less frequently and may relate to safety or hygiene concerns. Overall, negative reviews are largely motivated by intense dissatisfaction rather than mild inconvenience Figure. 
![Screenshot](Google_emotion_histogram.png)

## 4.2.2  Trustpilot reviews
The Trustpilot negative review histogram shows that anger is the most dominant 
emotion, highlighting intense frustration, often linked to customer service, billing, 
and membership issues. Joy appears unexpectedly as the second most common 
emotion, suggesting mixed or sarcastic sentiment within otherwise negative 
reviews. Sadness reflects disappointment and unmet expectations, while fear 
indicates concerns around payments or account access. Love and surprise are 
minimal, confirming that Trustpilot negative reviews are largely driven by strong dissatisfaction with service-related experiences rather than minor inconveniences Figure 8.
![Screenshot]( Trustpilot_emotion_histogram.png)

## 4.3. Falcon-7B-Instruct model 
A subset of the negative reviews, consisting of 100 samples, was used to run the model due to computational limitations. 

## 4.3.1 Google Actionable Insights
Table: Generated actionable and Operational implications 
![Screenshot]( Generated_actionable.png)
 
## 4.3.2 Trustpilot Actionable Insights
Table: Generated actionable and Operational implications
![Screenshot]( Operational_implications.png)


## 5  Conclusion 
The studies reveal two complementary risk areas that directly affect customer 
retention, brand reputation, and revenue stability. Google-based insights 
mainly reflect operational execution failures such as overcrowding, insufficient 
or poorly maintained equipment, and ineffective peak-hour management. 
These issues reduce perceived value for money and can drive immediate 
churn, particularly among frequent gym users. 
Trustpilot insights, however, highlight systemic service and management 
weaknesses, including poor customer support, unclear membership terms, 
payment issues, and unreliable digital platforms. These problems undermine 
customer trust and increase cancellation rates, disputes, and negative word
of-mouth. 
Collectively, the findings indicate that sustained business performance 
depends on aligning operational capacity with demand while professionalising 
service delivery and digital infrastructure. Addressing both dimensions can 
improve customer lifetime value, reduce churns, and strengthen the gym’s 
competitive positioning. 

