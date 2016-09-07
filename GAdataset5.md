The features of this dataset are completely artificial and are not to be interpreted as representative of a real clinical study, but they have been assigned names for a more intuitive understanding.

Features:
* Age; continuous, uniform distribution from 20 to 80 years.
* Gender; binary (male = 1), p(male)=0.5.
* Smoker; continuous, from 0 to 30 cigarettes per day; p(0 = non smoker) = 0.6; remaining 40% is uniformly distributed.
* Systolic blood pressure; continuous, normal (mu = 130, sigma = 25).
* Diabetes; binary (diabetes = 1), p(diabetes) = 0.2.
* Daily exercise; categorical (none = 0, light = 1, intense = 2), uniformly distributed.

The listed features have the following impact on the probability of the subject of being a case or a control, given a baseline probability of 0.05:
* Age: the probability of health outcome increases by 0.0025 by year of age, starting at 0 for age = 20 and ending at +0.15 for age = 80. 
* Gender: no effect.
* Smoker: the impact of cigarettes has been designed as a step function. No impact up to 20 cigarettes per day, then the probability of health outcome is increased by 0.4 (+40%). 
* Systolic blood pressure **and** diabetes: these two features have no impact unless they happen together (diabetes = TRUE & pressure >= 150). If this condition is verified, the probability of health outcome goes up by 0.2 (+20%). 
* Exercise reduces the risk of cases by 0.2 if light and 0.4 if intense. However, exercise has **no effect** in case of high blood pressure (>= 150).

The dataset includes 3220 cases and 16780 controls.


