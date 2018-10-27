Welcome to the PopulationPredictionLSTM wiki!
# PopulationPredictionLSTM

This program is designed as a population predicting tool. The objective is to predict the net migration of a given state in the US for the next year, given that we know the net migration for the current year. The neural network used to implement is the LSTM. 

# Data

The training sample includes a time series of 50 years. Each sample contains the net migration for each state from every other state. This was done manually by copying the data from the census website (https://www.census.gov/topics/population/migration/guidance/county-to-county-migration-flows.html). 
The excel files containing the individual net migration data for a given year were all transferred to the excel file present in this repository.

Here is a sample of the data:
[[https://github.com/aaravamudan2014/PopulationPredictionLSTM/blob/master/DataSample.jpg]]


# Reason for choosing LSTM
Apart from the advantage of not having to face the vanishing gradient problem, the concept of migration can be intuitively thought to be dependent on recent history (LSTM). For example, behaviors like "local temporal migration" due to a natural calamity shows how populations diffuse in the domain of their free movement can be captured. 


# Results 

Here are some of the results obtained for different values of error rate for momentum gradient descent:

[[https://github.com/aaravamudan2014/PopulationPredictionLSTM/blob/master/ErrorRate.jpg]]

[[https://github.com/aaravamudan2014/PopulationPredictionLSTM/blob/master/ErrorRate2.jpg]]

[[https://github.com/aaravamudan2014/PopulationPredictionLSTM/blob/master/ErrorRate3.jpg]]




# References

The gradients and backprop equations were obtained from the following blog: http://blog.varunajayasiri.com/numpy_lstm.html
The application was modified frmo the word prediction in the example, and also the numerical optimization method was chagned.

The core concept of LSTM used were obtained from http://colah.github.io/posts/2015-08-Understanding-LSTMs/

This blog again refers to the original paper that defined the architecture of the LSTM cells: http://www.bioinf.jku.at/publications/older/2604.pdf
