This project, following the CRISP-DM process model, aims to enhance business insights and predictive capabilities for Millennium BCP in banking operations by predicting 
business process conclusions.

We began with a clear definition of data mining objectives to maintain focus. Key steps included meticulous data preprocessing, addressing issues such as missing values, 
outliers, and time inconsistencies. This preparation was essential for building accurate predictive models.

To predict business process outcomes, assumptions were made about various paths and potential errors. We utilized prefix extraction to capture the state of processes at 
multiple points in time, enabling the system to handle requests with numerous activities. This predictive approach aligns with the digitalization efforts that banks are 
currently pursuing.

Three machine learning models were employed: XGBoost, CatBoost, and LSTM. The models were evaluated using metrics like AUC, Accuracy, and F1-scores. CatBoost with 
frequency-based encoding was the model with the best results, achieving a weighted average AUC score of 0.8311, effectively capturing relevant information for prediction tasks.
Before real-world implementation, the model was thoroughly evaluated to ensure alignment with business objectives, considering metrics such as engagement and retention rates, 
market share growth, and operational efficiency.
