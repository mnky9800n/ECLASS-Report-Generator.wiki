# Confidence intervals

Likert-scale data is considered ordinal but mapped onto a chi-squared distribution we can calculate confidence intervals using the following equation:

    
Response% +/- ConfidenceInterval = ![equation](http://i.imgur.com/zs4kg0p.png)
        
where:
    
n_i = number of respondents choosing the i-th level
    
n = ![](http://i.imgur.com/JubAW79.jpg) , i.e. the total number of responses to the question
    
k = maximum Likert scale levels (in our case, 3 after data is condensed)
    
B = upper (alpha / k) 100th percentile of the chisquare distribution
with 1 degree of freedom. (in this case 95%)
        
##EXAMPLE:
Sample Question: "When doing a physics experiment, I don't think much 
about sources of systematic error. What do YOU think?"
    
Data:
-----
Strongly Agree    : 95
Agree             : 218
Neutral           : 196
Disagree          : 86
Strongly Disagree : 27
N/A               : 11
    
for 6 scale likert scale (Strongly Agree to Strongly Disagree + N/A)
95% Confidence Interval, alpha=0.05, k=6:
    
Using R:
> qchisq(0.05/6,1, lower.tail=FALSE)
[1] 6.960401
            
NOTE, in R:
    
lower.tail logical; if TRUE (default), probabilities are P[X ≤ x], 
otherwise, P[X > x].

    
But since this is Python:
    
In [1]: import scipy.stats as stats

In [2]: stats.chi2.ppf(1-0.05/6,1)
Out[2]: 6.96040144105298
    
NOTE, in Python:
    
There is no 'lower.tail' to switch the range of the probability, thus
we do '1-0.05/6'. (remember that 6 is just the number of Likert options
in this example).
    
Confidence Interval for percent saying "Strongly Agree":
    
StronglyAgree% +/- CI = (95 + 6.96/2) / (633 + 6.96) +/- sqrt( (6.96**2/4 + 6.96 * 95 * (1 - 95/633)) / (633 + 6.96)**2 )
StronglyAgree% +/- CI = 0.154 +/- 0.037
    
Sources:
[1] slide 13-14, [http://faculty.nps.edu/rdfricke/OA4109/Lecture%209-1%20--%20Introduction%20to%20Survey%20Analysis.pdf](http://faculty.nps.edu/rdfricke/OA4109/Lecture%209-1%20--%20Introduction%20to%20Survey%20Analysis.pdf)
[2] Accepted response, 
[http://stackoverflow.com/questions/18070299/is-there-a-python-equivalent-of-rs-qchisq-function](http://stackoverflow.com/questions/18070299/is-there-a-python-equivalent-of-rs-qchisq-function)
[3] scipy documentation, [http://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.chi2.html](http://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.chi2.html)
[4] R documentation, [https://stat.ethz.ch/R-manual/R-patched/library/stats/html/Chisquare.html](https://stat.ethz.ch/R-manual/R-patched/library/stats/html/Chisquare.html)