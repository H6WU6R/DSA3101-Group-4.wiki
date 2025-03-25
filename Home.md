Welcome to the DSA3101-Project-3 wiki!

# Project Overview:
- Objective: 
- Problem Statement:
- Industry Context: 
- Why It’s a Problem: 

# Answers to the 10 Business Questions: 

### **Business Question A1: How can we segment customers effectively based on their banking behaviour adn preferences? Identify key segments with distinct behaviours.**

**Data and analysis**: I used the ‘Predict Conversion in Digital Marketing Dataset’ to segment customers based on features including demographic, market-specific, engagement related and historical features. To better segment them, categorical variables were encoded, and PCA was applied for dimensionality reduction. I choose K-means as my model to do segmentation, and select the best number of PCA components and number of clusters.

**Key Insight**: Using silhouette score as the evaluation metric, customers were segmented into 6 groups.  The segmentation revealed distinct customer groups with different information and performances. For example, some clusters show low digital engagement compared to others.

**Business Impact**: This segmentation allows business to analyse underlying customers behaviours based on their distinct features, and therefore provide more personalized banking services, and customer engagement strategies to improve customer satisfaction.



### **Business Question A2: What factors are most strongly correlated with customer engagement in marketing campaigns?** 

**Data and Analysis:** Using the Predict Conversion in Digital Marketing dataset, I developed a classification pipeline to model customer engagement, measured by the Conversion target. After preprocessing—cleaning, encoding categorical features, and standardizing numerical ones—I trained five models: Logistic Regression, SVM, Random Forest, Gradient Boosting, and XGBoost. Hyperparameter tuning was performed using GridSearchCV, and model performance was evaluated using accuracy, ROC-AUC, confusion matrices, and classification reports. Feature importance was assessed via tree-based feature importances and linear model coefficients.

**Key Insight:** PagesPerVisit, TimeOnSite, and ClickThroughRate consistently ranked among the top predictors across all models. EmailClicks and AdSpend showed strong influence, especially in XGBoost. Historical factors like PreviousPurchases also contributed meaningfully.

**Business Impact:** Customers with deeper website engagement and email interaction are far more likely to convert. Targeting these segments can significantly improve marketing efficiency.



### **Business Question A3: How do customer behaviors vary across different segments?**

**Data and Analysis:** Customers were segmented using behavioral metrics from product usage, transaction history, and digital engagement. Techniques like ANOVA and correlation checks identified key patterns in purchase behavior, engagement depth, and revenue contribution.

**Key Insight:** Segment 0 and Segment 4 emerged as high-value groups with strong purchase frequency, high CLV, and active engagement, making them ideal for upselling and loyalty programs. Segments 2 and 3 show balanced performance with room to grow through targeted promotions. Segments 1 and 5 contribute the least, showing low engagement and conversion.

**Business Impact:** Marketing efforts should focus on Segment 0 and Segment 4 with personalized offers, premium product pushes, and loyalty rewards. Segments 2 and 3 should be nurtured with promotions to increase value. Spending on Segments 1 and 5 should be minimized, using re-engagement campaigns or considering cost-saving exits. Enhancing email content to drive clicks rather than opens will improve digital conversion.


A4:




A5:



### **Business Question B1: How can we predict individual customer preferences and needs for marketing purposes?** 

**Data and Analysis:** We integrate purchase history, demographics, and credit profiles to derive nine financial product categories. Composite binary labels that indicate customer interest are generated using predefined rules that reflects joint effects of relevant features. We then employ LightFM, a recommendation model that jointly learns user and product representations, to capture complex customer-product relationships and output the top three financial products most aligned with each customer's needs.  

**Key Insight:** Leveraging user–item interactions offers better approach than relying on individual features. The complex interplay between transactional behavior and demographic characteristics reflects accurate real-life customer needs, enables more personalized recommendations.   

**Business Impact:** With more effective marketing campaigns, the bank can move beyond one-size-fits-all strategies to deliver timely, relevant offers—driving higher engagement and conversion rates. This targeted approach reduces marketing costs, boosts ROI, and strengthens customer satisfaction and loyalty in a competitive financial landscape.



### **Business Question B2: What strategies can we implement to optimize marketing campaigns in real-time?**

**Data and Analysis:** We utilized user behavioral data and historical preferences to design a multi-armed bandit system, like Thompson sampling that adjusts marketing-specific variables from a static decision. Campaign effectiveness varies significantly across customer segments, with engagement metrics like website visits and click-through-rates being strong predictors of conversion probability.

**Key Insight:** A self-adapting method is becoming more essential to understand customers better over a once-and-for-all model. The bandit algorithms learn which parameters (offers, timing, messaging) work best for specific customer segments through continuous feedback loops. The nature of capturing individual needs contributes to more personalized customer experiences and higher conversion rates.

**Business Impact:** Implementing this real-time optimization system will transform static, inefficient marketing campaigns into dynamic, personalized interactions. This addresses the fundamental pain point of wasted marketing budget and missed opportunities from delayed insights. The bank can achieve higher ROI by continuously capturing and adapting to customer preferences, ultimately leading to increased revenue and customer satisfaction.



### **Business Question B3: How can we measure and maximize the return on investment (ROI) for personalized marketing efforts?**

**Data and Analysis:** We analyzed a dataset with marketing costs and customer transaction history, demographics, and engagement metrics to predict customer lifetime value via predictive modeling. Key variables include customer tenure length, recency of purchase, frequency of purchase, and monetary value. We applied the Negative Binomial Distribution (NBD) and Gamma-Gamma model to estimate customer lifetime value. The ROI of a campaign will be revenue generated (in terms of customer spendings) minus cost of acquiring a customer.

**Key Insight:** We have discovered a way to segment customers into various categories based on their predicted future spending potential, and thus the ROI generated by converting them. Some categories include: Loyal Customers with High Purchase, Champions, Potential Loyalists, Recently Converted Customers, Regulars, At Risk, Lost, ranked by their potential CLV.

**Business Impact:** Banks can divert marketing resources more wisely across various groups to optimise the ROI of campaigns. Banks can also apply this framework via A/B testing to pick the most cost-effective campaign strategy.



B4:




B5:




# Insights and Business Impact: 

Segmentation: We used the K-means clustering model to segment customers based on personal information and engagement with digital campaigns. Our analysis uncovered distinct customer behaviors through different segments, enabling revenue growth (high-value targeting), cost savings (resource reallocation), and digital engagement boosts (personalized experiences).

# Recommendations: 


# Conclusion and Next Steps: 
