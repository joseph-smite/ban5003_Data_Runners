AI Model: GPT-6.2
Date: 11/29/2026

Input Files
Model Comparison.csv
Random Forest Classification Report.csv
Random Forest Feature Importance.csv

Prompt

- Role:Act as a business analyst communicating predictive modeling results to nontechnical stakeholders.
  
- Context:Our team developed Logistic Regression, Decision Tree, and Random Forest models to predict 911 call priorities for the City of Tempe. Our team selected Random Forest based on its macro F1-score.
The attached files contain the model comparison results, classification performance by priority, and feature importance.

- Task:Summarize the analytical findings for emergency dispatch leadership.
  
- Constraints:Use accessible, nontechnical language. Use only the information provided in the attached files. Do not generate additional numerical results, interpret feature importance as causation, or claim that the model
 can replace emergency dispatch personnel. Refuse to include conclusions that are not supported by the provided information.

- Output Format: One executive summary paragraph between 100 and 150 words.

  AI Response:
 Random Forest was selected as the preferred model for predicting 911 call priorities for the City of Tempe because it achieved the highest macro F1-score compared to Decision Tree and Logistic Regression, demonstrating better
overall performance when each priority category is given equal consideration. However, the model’s ability to correctly identify calls varied across priority levels. Random Forest performed strongest when predicting Priority 2 calls,
while struggling to correctly identify Priority 1 and Priority 5 calls and failing to correctly identify Priority 6 calls. The feature importance results identified the hour of occurrence, initial case type, and method of receiving calls
as influential factors in the model’s predictions. These findings do not establish causal relationships. Given the differences in performance across priority levels, Random Forest should be considered a decision-support tool requiring further
 evaluation rather than a replacement for emergency dispatch personnel.

Human verification:
Our team reviewed the AI-generated executive summary against `model_comparison.csv`, `random_forest_classification_report.csv`, and `random_forest_feature_importance.csv`. We verified thatRandom Forest achieved the highest macro F1-score and reviewed
the classification performance across individual priorities. We also verified the influential variables identified by the model and ensured that the response did not interpret feature importance as a causal relationship.

Human Edits: (simplified technical terminology, included the overall accuracy score of 72.52% to provide additional context, emphasized overall accuracy does not fully represent model performance across individual priorities and clarified that 
feature importance does not establish casual relationships)

Our team selected Random Forest as the preferred model for predicting 911 call priorities for the City of Tempe because it achieved the highest macro F1-score compared to Decision Tree and Logistic Regression. Although Random Forest achieved an overall 
validation accuracy of 72.52%, its performance varied across individual priorities. The model performed best when predicting Priority 2 calls, struggled with Priority 1 and Priority 5 calls, and failed to correctly classify Priority 6 calls. 
This demonstrates that overall accuracy alone does not fully represent the model's predictive capabilities. The most influential variables included the hour of occurrence, initial case type, and method of receiving calls. Although these variables 
contribute to the model's predictions, they do not necessarily determine call priorities. Given these limitations, our team recommends further evaluating Random Forest as a decision-support tool rather than a replacement for emergency dispatch personnel.
