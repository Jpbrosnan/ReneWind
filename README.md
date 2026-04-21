# Project Viewing Options
  1. The best and easiest way to view this project is by viewing the HTML file. If the HTML file isn't rendering in browser, download it and open it.
  2. The 2nd option is to press the '.' key when the repository is open in the browser. This will open the github.dev editor in read-only mode which allows you to view the .ipynb notebook.
  3. The last, more complicated, way of viewing this project is by running the .ipynb notebook yourself. I do not recommend this option if you do not have experience with Jupyter notebooks. First, download the .ipynb file and it's required data file(s) then upload them to Google Colab, and run the notebook. Check to make sure the data file(s) are uploaded into the correct directory on Google Colab or it will not run correctly. Depending on the project, the runtime type might have to be changed.

# ReneWind

### Problem Statement

Build and tune classification models to predict wind turbine generator failures using sensor data. The goal is to enable predictive maintenance, reduce costly breakdowns, and optimize repair, replacement, and inspection decisions.

### Business Context

Renewable energy sources play an increasingly important role in the global energy mix, as the effort to reduce the environmental impact of energy production increases.

Out of all the renewable energy alternatives, wind energy is one of the most developed technologies worldwide. The U.S Department of Energy has put together a guide to achieving operational efficiency using predictive maintenance practices.

Predictive maintenance uses sensor information and analysis methods to measure and predict degradation and future component capability. The idea behind predictive maintenance is that failure patterns are predictable and if component failure can be predicted accurately and the component is replaced before it fails, the costs of operation and maintenance will be much lower.

The sensors fitted across different machines involved in the process of energy generation collect data related to various environmental factors (temperature, humidity, wind speed, etc.) and additional features related to various parts of the wind turbine (gearbox, tower, blades, break, etc.).

### Objective

“ReneWind” is a company working on improving the machinery/processes involved in the production of wind energy using machine learning and has collected data of generator failure of wind turbines using sensors. They have shared a ciphered version of the data, as the data collected through sensors is confidential (the type of data collected varies with companies). Data has 40 predictors, 20000 observations in the training set and 5000 in the test set.

The objective is to build various classification models, tune them, and find the best one that will help identify failures so that the generators could be repaired before failing/breaking to reduce the overall maintenance cost.
The nature of predictions made by the classification model will translate as follows:

- True positives (TP) are failures correctly predicted by the model. These will result in repairing costs.
- False negatives (FN) are real failures where there is no detection by the model. These will result in replacement costs.
- False positives (FP) are detections where there is no failure. These will result in inspection costs.

It is given that the cost of repairing a generator is much less than the cost of replacing it, and the cost of inspection is less than the cost of repair.

“1” in the target variables should be considered as “failure” and “0” represents “No failure”.

### Data Description

The data provided is a transformed version of the original data which was collected using sensors.

- Train.csv - To be used for training and tuning of models.
- Test.csv - To be used only for testing the performance of the final best model.

Both the datasets consist of 40 predictor variables and 1 target variable.
