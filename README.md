# Statistical Methods<br>
**Meeranath Sai Salendra**<br>

---

## Reflection

### What I learned across the modules

When I started this course I thought of statistics and machine learning as two separate things. After working through the seven projects, I see them as one path. Each module built on the one before it. In Project 1 I started with the basics: mean, median, trimmed mean, weighted mean and the different measures of spread like standard deviation, IQR and MAD. It seemed simple at first, but it taught me that the "average" can mean very different things depending on outliers and on how the data is weighted. That idea kept coming back in later modules.

Projects 2 and 3 changed how I think about uncertainty. Bootstrapping was eye opening for me. I took a sample of only 20 incomes, resampled it 1,000 times, and got a standard error and a 90% confidence interval without using any formula. In the A/B pricing test in Project 3, the permutation test gave a p-value of about 0.67. Price B looked a little different from Price A, but the difference could easily be random chance. That was a good lesson: a number that looks different is not automatically a real difference.

From Project 4 onwards the focus moved to modeling. With the King County housing data I saw how adding predictors improved R² from about 0.48 to 0.54, and I also saw strange things like the Bedrooms coefficient turning negative. At first that confused me. Then I understood that when square footage is held constant, more bedrooms just means smaller rooms. Regression diagnostics like the partial residual plot showed me that a model can look fine on paper and still underpredict expensive houses.

The biggest lesson for me came in Project 5: **accuracy is not enough**. My Naive Bayes model had 81% accuracy, but its recall for defaults was 0%, because it just predicted "paid off" for everyone. With class weighting, logistic regression caught about 61% of the defaults, even though accuracy dropped to 60%. Since then I always ask what the business actually cares about before choosing a metric. Project 6 took this further with Random Forest and XGBoost, out-of-bag error, hyperparameter tuning, feature importance and comparing models with AUC and recall.

Finally, Project 7 introduced unsupervised learning. The difference between supervised and unsupervised learning became clear here. Until then I always had a target variable to predict. With PCA and K-Means there is no "right answer", so the analyst has to decide how many clusters make sense and what they mean. That needs more judgment than I expected.

### Skills I developed

- **Data preprocessing:** handling missing values, encoding target variables, one-hot encoding categorical features, and standardizing numeric features.
- **Applying statistical concepts:** central tendency and variability, sampling distributions, bootstrapping, hypothesis testing, p-values and significance levels.
- **Modeling:** simple and multiple linear regression, Naive Bayes, logistic regression with odds ratios, Random Forest, XGBoost, PCA and K-Means.
- **Model tuning and evaluation:** GridSearchCV, cross-validation, OOB error, ROC curves, AUC, recall, precision, and dealing with imbalanced data.
- **Visualization:** boxplots, histograms with density plots, QQ plots, residual plots, ROC curves, loss curves, scree plots, elbow plots and cluster scatter plots.
- **Programming:** I am much more comfortable now with pandas, NumPy, scikit-learn, statsmodels, seaborn and matplotlib in Google Colab.

### How these projects prepare me for real-world data science

The datasets we used, like loan defaults, house sales and A/B price testing, are close to the kind of problems companies actually work on. I learned that real data is usually imbalanced and messy, and that the most "accurate" model is not always the most useful one. In the loan default projects, missing a defaulter costs much more than wrongly flagging a good borrower, so recall mattered more than accuracy. Thinking about the cost of different mistakes is something I will carry into any real project.

I also learned to explain my results, not just produce them. Writing out what an odds ratio of 1.22 means for renters, or why a model is underpredicting large houses, is the kind of communication a manager or a client would actually need. Finally, comparing models on interpretability versus performance, like Random Forest versus XGBoost, prepared me for the tradeoffs that come up when a model has to be explained to someone who is not technical.

### How the use of AI was helpful and not helpful for my learning

**Where it helped with the coursework:** AI was really useful as a coding assistant. When I got stuck on syntax errors, library warnings or formatting output, it saved me a lot of time. It also helped me get started on each assignment by breaking the instructions into steps, so I did not spend hours staring at a blank notebook.

**How it affected my understanding:** for some concepts it was like having a tutor available at any time. When I didn't understand why the bedrooms coefficient was negative, or what an odds ratio actually means, I could ask again and again in different ways until it made sense to me. I think this helped my understanding of topics like bootstrapping, permutation tests and class imbalance more than just reading the chapter once.

**Where it hindered my learning:** honestly, there were times when it made things too easy. The code AI gave me would run without errors, so I assumed it was correct. But running without errors doesn't mean the logic or the input data is right, and I realized I need to check things myself more carefully. Sometimes it also suggested choices, like picking a number of clusters "because it usually works well", that I should have justified from my own results. I also noticed that when I let AI write a big block of code at once, I didn't remember it as well as code I struggled through myself. Going forward, I want to use AI to check and explain my work, not to do the first draft for me.

---

## AI Statement

I used Generative AI tools throughout these projects as a support tool, not as a replacement for my own work. I mainly used it to understand the approach for each assignment, correct syntax and debug errors, rewrite messy code into a cleaner format, and get suggestions for better ways to implement an algorithm. I also used it to explain statistical concepts I was unsure about, and to help me interpret the outputs and plots my code produced. The final analysis, interpretations and conclusions in each notebook are my own, and I reviewed the AI suggestions before using them in my work.

---

## Projects completed in this course<br>

- Project 1: Exploratory Data Analysis <br>
- Project 2: Data and Sampling Distributions <br>
- Project 3: Statistical Experiments and Significance Testing <br>
- Project 4: Regression and Prediction <br>
- Project 5: Classification <br>
- Project 6: Statistical Machine Learning <br>
- Project 7: Unsupervised Learning <br>

## Link to the Project Notebooks<br>

[Link to Project on Google Drive](https://drive.google.com/drive/folders/1u9OrbfM2OzkjsPjjiDGnm1jz0GtLWDm5?usp=sharing)
