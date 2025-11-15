
# Web-scraping---Social-Media-Analytics-using-Apify
Social Media Analytics: Project done  using Python, Apify, and analytics tools to conduct sentiment and social network analysis on Instagram data. The study benchmarked Adidas Malaysia against Nike and delivered actionable recommendations for mobile optimization and influencer strategy.

###  Purpose of the Project
The primary goal of this project was to perform a comprehensive web and social media analysis of Adidas' presence in Malaysia to generate data-driven recommendations for improving the brand's digital strategy and e-commerce engagement.
The study specifically analyzed Adidas' social media presence using Instagram data.

It involved comparing Adidas' digital performance against its competitor, Nike.

<img width="670" height="379" alt="image" src="https://github.com/user-attachments/assets/a56bcd26-c926-42e1-ad24-66daadd8db7b" />

The analysis focused on audience engagement, identifying key themes, sentiment trends, and demographic insights through a combination of sentiment and social network analysis.

<img width="903" height="439" alt="image" src="https://github.com/user-attachments/assets/f3bd2304-1efe-474d-b424-bc6c5b92b53a" />


### Tools and Technologies Used
A variety of analytics and programming tools were employed throughout the project lifecycle:

##### Data Collection and Preprocessing

1. Apify (Web Scraping Tool): Used to scrape Instagram comments from the Adidas Malaysia page.



2. Python (Pandas Library): Utilized for data cleaning, preprocessing the raw data (2,776 rows) for analysis, and handling missing values.

##### Web Analytics

SimilarWeb: Employed to compare essential website performance metrics between adidas.com and nike.com, such as monthly visits, bounce rate, and visit duration.


Semrush: Used to examine Search Engine Optimisation (SEO) data in Malaysia, specifically for keyword research and visibility analysis.

<img width="910" height="266" alt="image" src="https://github.com/user-attachments/assets/79ac95fb-35a2-48ca-be55-5cce09836aac" />


Google PageSpeed Insights: Used to evaluate mobile page performance, including page load speed, SEO, and accessibility for both Adidas and Nike websites.

##### Social Media Analysis

Python (Graph Construction): Used to build a directed, two-mode social network graph linking commenter usernames to post captions and mentioned users.

<img width="975" height="740" alt="image" src="https://github.com/user-attachments/assets/25c32651-e13e-408d-b121-279594bb67b9" />


SentimentIntensity Analyzer & TextBlob: Used for classifying comments into positive, neutral, or negative sentiment categories.


langdetect library & Google Translate: Used to detect the language of comments and translate non-English text (e.g., Indonesian, Malay, Chinese, Tamil) into English for sentiment analysis.

Matplotlib and Seaborn: Used for visualizing sentiment trends and post volume over time.

<img width="822" height="408" alt="image" src="https://github.com/user-attachments/assets/8c3e15dc-6525-4c35-be93-6531e72b0df9" />


### Key Findings and Lessons Learnt

The project yielded several insights and actionable recommendations, which serve as the main lessons learnt:

##### Strategic Recommendations

Optimise Mobile Performance: A critical area for improvement was Adidas' mobile page performance, which showed challenges related to Cumulative Layout Shift (CLS) and slow rendering speeds when compared to Nike. Solutions include optimizing images, removing unused JavaScript, and implementing Accelerated Mobile Pages (AMP).

Strengthen Influencer Relationships: Building strong relationships with influencers and actively targeting long-tail SEO keywords were identified as key strategies to enhance digital performance and user experience.

Replicate Successful Content: Posts that demonstrated a high in-degree value (attracting significant interaction) should be analyzed and replicated using similar visuals or language styles to maximize user interaction.

##### Social Network Insights

Identify Ideal Collaborators: Social Network Analysis metrics provide a data-driven way to identify potential collaborators.

The In-degree metric helps identify currently popular users (frequently mentioned) who could be invited to brand events or featured in posts to boost engagement and event visibility.

Betweenness centrality identifies users who act as bridges, connecting different communities, making them ideal for amplifying the brand's message reach.

Positive Sentiment is Dominant: Sentiment analysis revealed that Positive sentiment remained dominant, surpassing 60% in most observed quarters, indicating a generally favorable audience perception.

<img width="822" height="408" alt="image" src="https://github.com/user-attachments/assets/47a09d03-4cbb-42eb-9682-d68e01b18ddd" />


Information Sources are Key: Demographic analysis of commenters showed that the most common user category was "Information Source" (858 users), suggesting a dominant one-to-many communication style where users prefer sharing content broadly.
