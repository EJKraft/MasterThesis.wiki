# Helper.py

This page summarizes each function contained in the Helper.py script.

## Data Preparation Functions

### `constructDataFrames(filenames)`

This loads all data given in `filenames` and returns a 2d list of data frames containing the data and the labels. In the data frame containing the data features such as emotions, affect, level of interest and arousal-valence are stored. Furthermore the labels and further information such as filenames (containing the ID to the speaker) are stored. 

### `meltData(data, char_feature, type)`

This function is mostly used to prepare data for seaborn plots, which need to have a melted data frame. For this, char_feature has to be given either 'Sex', 'Academic Status' or 'Age' so that the data is melted accordingly. Furthermore the type such as 'Emotion' has to be given, so that the columns can be named accordingly.

### `calcFrequencyTable(data, voice_feature, char_feature)`

Calculates a frequency table for chi2 test. Thereby for each row the id of the cell with the maximum value is searched and counted as a frequency. This is done for all samples in data. The table is a J x K table, where K is the number of features in emotion, affect, level of interest and arousal-valence and J is the number of catecorigal groups, for sex and academic status J = 2 and for age J = 3.

## Plotting Functions

### `catPlot(data, type, char_feature, kind)`

Uses seaborns `catplot()` function to plot data. The type is a string either being 'Emotion', 'Affect' or 'Level of Interst' which is used for the title of the plot. The char_feature is either 'Age', 'Sex' or 'Academic Status' and is used as hue. The kind parameter is the same kind parameter as for the seaborn `catplot()` function. Uses the Helper function `meltData()` for data preparation for plotting.

### `boxPlot(data, char_feature, type)`

Uses the Helper function `meltData()` for data preparation and seaborn's `boxplot()` for plotting. Data is the data to be plotted, char_feature is either 'Age', 'Sex' or 'Academic Status' which are used as plot title and hue.

### `boxPlots(data, char_feature, types)`

Calls the above `boxPlot()` in a for loop, so that multiple boxPlots can be drawn using one line of code. Data is an array containing the three data sets for emotion, affect and level of interest and types is also an array containing 'Emotion', 'Affect' and 'Level of Interest'. 

### `distPlots(data, features, type)`

Uses seaborn's `kdeplot()` to plot the distribution of a value. Using the labels to iterate over each value in the data frame a kde plot for each value is created. So features are the labels, e.g. if we want to draw kde plots of the values in the emotion data frame, we call distPlots(df_emotion, emotion_label, 0). The integer value resembles emotion, so 0 = emotion, 1 = affect, and 2 = level of interest. Using integer values in this case results in less typo errors, but is not the python way to go.

## Statistics Functions

### `cohen_d(data1, data2)`

Calculates cohen's d between two given data sets (data1 and data2). Prints and returns the result.

### `correlation(data1, data2)`

Calculates the correlation between data1 and data2 and prints and returns the result.

### `correlations(dataset, data, label)`

Calculates the correlation between a panda Series and a panda DataFrame Object in a for loop, in which the a series is chosen from the DataFrame which is then used to calculate correlation and cohen's d using the above mentioned functions. It returns a 2d list `[correlations, cohen_d]` containing the results.

### `chi2(data, char_feature, type, shouldPrint = False)`

Calculates the statmodels `chi2_contingency()` for a given data frame (= data). Furthermore char_feature is again a string either being 'Sex', 'Academic Status' or 'Age'. type is number coded to emotion (=0), affect (=1), arousal-valence (=2) and level of interest (=3). The Helper function `calcFrequencyTable()` is used to create a frequency table of a data frame containing values between 0 and 1.

Using the frequency table chi2 statistics are computed. Furthermore the standardized residuals are calculated using the statsmodels Table parameter `Table.standardized_resids`. Together with the chi2 statistics the residuals and the frequency table are returned in a python list [chi2, fre_table, residuals].

### `chi2_post_hoc(fre_table, method, shouldPrint = False, calculateResiduals = False)`

Using the returned frequency table of the above function `chi2()`, which is used as input in the post-hoc funtion, a chi2 post-hoc analysis is conducted. For this, all combinations are created and then tested using the `chi2_contingency()` function of statsmodels. For correction the statsmodels `multipletests()` is used. The parameter method resembles the method parameter of the `multipletests()` function where e.g. 'bonferroni' can be entered. If wanted the residuals are calculated for each combination for further analysis. The function returns either a 3d list [reject_list, corrected_p_vals, combinations] if no residuals are wished or a 4d list containing additional residuals.

### `logReg(data, voice_feature, char_feature, specificVoiceF)`

Calculates logsitic Regression using the statsmodels `logit()` function. It calculates a 2d regression predicting the char_feature ('Sex', 'Academic Status') using one feature of a dataFrame, e.g. anger in the emotion dataFrame. It fits the model and returns it.

### `multiLogReg(data, voice_feature, char_feature, prohibitWarning = False)`

Calculates multivariate logistic regression using the statsmodels `logit()` function. In comparison to the function above, it predicts the char_feature not only using one, but all features of a dataFrame. The model is trained by an additive formula, e.g. 'Sex' ~ 'feat1' + ... + 'featN'. The prohibitWarning parameter prohibits the raise_on_perfect_prediction error to occur, which occurs e.g. if too few data is present. The function returns the trained model.