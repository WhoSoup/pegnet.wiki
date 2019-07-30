For the sake of simplicity, we have four valid OPRs (instead of 50) with three assets each (instead of 32), and we want to find the top two (instead of top 10). Records B, C, and D are all fairly close, with A being an obviously bad (but valid) entry. This means we're starting with step 4!

These are the top four valid OPRs, with A having the highest difficulty and D the lowest.
```
A = { USD = 5, Bitcoin =     1, Gold = 1500 }
B = { USD = 1, Bitcoin = 10001, Gold = 1499 }
C = { USD = 1, Bitcoin = 10000, Gold = 1500 }
D = { USD = 1, Bitcoin =  9998, Gold = 1501 }
```

First Iteration of Step 4:
==========================
```
Average:
        USD = (5 + 1 + 1 + 1) / 4 = 2
    Bitcoin = (1 + 10001 + 10000 + 9998) / 4 = 7500
       Gold = (1500 + 1499 + 1500 + 1501) / 4 = 1500
       
Grade A:
    USD = (5 - 2) / 2 = 1.5
    Bitcoin = (1 - 7500) / 7500 = -0.9999
    Gold = (1500 - 1500) / 1500 = 0
    
    Grade = 1.5^4 + (-0.9999 ^ 4) + 0 ^ 4 = 6.0621000599960001
    
Grade B:
    USD = (1 - 2) / 2 = -0.5
    Bitcoin = (10001 - 7500) / 7500 = 0.3335
    Gold = (1499 - 1500) / 1500 = 0.0007
    
    Grade = (-0.5)^4 + .03335^4 + 0.0007^4 = 0.06250123703912960625
    
Grade C:
    USD = (1 - 2) / 2 = -0.5
    Bitcoin = (10000 - 7500) / 7500 = 0.3333
    Gold = (1500 - 1500 / 1500) = 0
    
    Grade = (-0.5)^4 + 0.3333^4 = 0.074840741481432100
    
Grade D:
    USD = (1 - 2) / 2 = -0.5
    Bitcoin = (9998 - 7500) / 7500 = 0.3331
    Gold = (1501 - 1500) / 1500 = 0.0007 

    Grade = (-0.5)^4 + 0.3331^4 + 0.0007^4 = 0.0748111473907122
```
   
Conclusion: Throw away record "A"


Second Iteration of Step 4:
==========================
```
Average:
        USD = (1 + 1 + 1) / 3 = 1
    Bitcoin = (10001 + 10000 + 9998) / 3 = 9999.6667
       Gold = (1499 + 1500 + 1501) / 3 = 1500
       
Grade B:
    USD = (1 - 1) / 1 = 0
    Bitcoin = (10001 - 9999.6667) / 9999.6667 = 0.00013333
    Gold = (1499 - 1500) / 1500 = 0.0007
    
    Grade = 0.00013333^4 + 0.0007^4 = 2.4041 × 10^-13
    
Grade C:
    USD = (1 - 1) / 1 = 0
    Bitcoin = (10000 - 9999.6667) / 9999.6667 = 0.00003333
    Gold = (1500 - 1500 / 1500) = 0
    
    Grade = 0.00003333^4 = 1.2341 × 10^-18

    
Grade D:
    USD = (1 - 1) / 1 = 0
    Bitcoin = (9998 - 9999.6667) / 9999.6667 = -0.00016668
    Gold = (1501 - 1500) / 1500 = 0.0007 

    Grade = (-0.00016668)^4 + 0.0007^4 = 2.4087 × 10^-13
```

Conclusion:  Throw away record "D"


Step 6: 
==========================
```
Average:
        USD = (1 + 1) / 2 = 1
    Bitcoin = (10001 + 10000) / 2 = 10000.5
       Gold = (1499 + 1500) / 2 = 1499.5
       
Grade B:
    USD = (1 - 1) / 1 = 0
    Bitcoin = (10001 - 10000.5) / 10000.5 = 0.00004999
    Gold = (1499 - 1499.5) / 1499.5 = -0.00033344
    
    Grade = 0.00004999^4 + (-0.00033344)^4 = 1.2368 × 10^-14
    
Grade C:
    USD = (1 - 1) / 1 = 0
    Bitcoin = (10000 - 10000.5) / 10000.5 = -0.00004999
    Gold = (1500 - 1499.5) / 1499.5 = 0.00033344
    
    Grade = (-0.00004999)^4 + 0.00033344^4 = 1.2368 × 10^-14
```
    
Step 7:
==========================

Since we reduced down to two, they are clearly both equidistant to the average.
In this case, OPR "B" wins the tie breaker since it came first, with C coming in second.

