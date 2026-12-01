GlucoSense AI – Diabetes Risk Predictor



Live application: https://diabetics-predictionn.vercel.app/
Project overview


GlucoSense AI is an educational machine-learning web application that demonstrates a binary classification workflow for estimating diabetes risk from health-related measurements. The live website identifies its model as Logistic Regression, says it is trained live in the browser, and describes a dataset of 700 synthetic patients, split into 560 training records and 140 test records.

The website also presents a glucose-versus-BMI risk map while holding other inputs at their average values.
Dataset included in this package
diabetes_synthetic_dataset_700.csv is a separately generated educational dataset containing 700 synthetic rows. It follows a commonly used diabetes-prediction table layout:
Column	Description
Pregnancies	Number of pregnancies
Glucose	Glucose measurement (mg/dL)
BloodPressure	Diastolic blood pressure (mm Hg)
SkinThickness	Triceps skin-fold thickness (mm)
Insulin	2-hour serum insulin (µU/mL)
BMI	Body Mass Index (kg/m²)
DiabetesPedigreeFunction	Family-history-related numeric indicator
Age	Age in years
Outcome	Synthetic class label: 0 = no diabetes, 1 = diabetes


Important dataset distinction: The live website explicitly says its 700 training examples are synthetic. The CSV in this package is a newly generated, illustrative 700-row dataset, not a download of the website's private in-browser data and not a verified clinical dataset. The exact slider feature list and generated records used by the deployed app cannot be confirmed from the public page alone. Compare the column names with the application's source code before claiming this CSV is the exact file used by the deployed model.
Machine-learning workflow
1. Generate or load labelled example records.
2. Separate input features from the binary target label.
3. Split the records into training and testing sets (the website describes 560 training and 140 testing records).
4. Train a Logistic Regression classifier in the browser.
5. Use the trained model to estimate a probability for the entered measurements.
6. Display the risk score and a glucose-versus-BMI map.
The Logistic Regression probability is commonly represented as:

p = 1 / (1 + exp(-(w0 + w1*x1 + w2*x2 + ...)))

The live website's displayed model uses this sigmoid form. Do not state specific accuracy, precision, recall, or confusion-matrix results unless you have read the actual values from a completed run of your implementation.
Project objectives
- Demonstrate a supervised machine-learning classification workflow.
- Show how numeric health measurements can be prepared as model inputs.
- Illustrate training/testing separation.
- Provide an interactive educational risk-prediction interface.
- Visualize how glucose and BMI affect model output while other inputs are held constant.
Technology
- HTML, CSS and JavaScript for the browser interface (as represented by the live site).
- Logistic Regression for binary classification.
- Vercel for deployment.
Running and inspecting
The deployed website is available at the live application URL above. For local development, clone the source repository and follow its actual project instructions. The exact repository URL was not supplied with this request, so no unverified file paths or install commands are listed here.
Medical and data-use disclaimer
This is an educational demonstration only, trained/described using synthetic data. It is not a medical device, does not provide a diagnosis, and must not be used to make health or treatment decisions. A synthetic model cannot establish a person's actual diabetes status. Anyone concerned about diabetes should consult a qualified healthcare professional and use appropriate clinical testing.
