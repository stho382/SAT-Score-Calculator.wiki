The second part of this model is the interactive user dashboard.

The dashboard consists of:
* 2 dropdowns which list the practice tests you can compare against
* 2 box and whisker plots comparing the two practice tests.
* Another dropdown below the graph to select the section scores the user wants to view:

  *  The options available in this dropdown are: Reading, Writing, Math with no calculator, math with calculator and Overall score.
  *  For example, the user can compare the practice test 10 reading scores against the practice test 8 reading scores or the practice test 8 overall scores against the practice 10 overall scores.
  *  In this case, there is no data for practice test 8 in the database, so an error message will pop up when the user selects it and will only display the results for practice test 10
  *  The box and whisker plot will alternate according to the option the user selects in order for them to compare the two practice test section scores

![](https://github.com/stho382/SAT-Score-Calculator/blob/master/wiki_photos/Dashboard_1.png)

* Next to the graphs, is the score summary table, where all the medians and the interquartile ranges (IQR) of each practice test section are displayed. The reason I used the median instead of the mean of the practice test section scores is that as any statistician would say, the mean would shift if there are any outlier test scores present. The mean would give a more inaccurate representation of the average score for each practice test section. On the other hand, since the median does not shift with the outlier, it would be more accurate to use as the average of the scores for each practice test section. The IQR for each practice test is an indicator for the spread of the data – the higher the IQR, the higher the variation between the data for that practice test’s section.

* Underneath the score summary table is another set of cells showing the collective average, the Maximum and the Minimum overall score

* Finally, there are two bands below the set of cells, displaying the percentage of the tests for which the user has passed the benchmark for. This percentage is calculated using the number of times the user has taken the practice tests they are comparing.
