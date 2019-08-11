Using the math for [mining probabilities](https://github.com/WhoSoup/pegnet/wiki/Mining-Probabilities) gives us a baseline target for OPRs that have a chance of winning. The question: should miners submit records as soon as they reach a difficulty above the threshold?

For ties, Grading ranks the following method:
1. **grade**
2. **difficulty**
3. **block order**

The likelihood of a tie in the grade is *high* if everyone is using the same sources. The likelihood of a tie in difficulty is extremely low, however. Does that make the block order irrelevant?

### Difficulty Collision

The likelihood of a difficulty collision inside the top 50 increases the more hashpower you have, giving us a rather awkward formula of:

![](http://mathurl.com/render.cgi?P%28%5Cmathtt%7Bcollission%7D%29%20%3D%20%5Cfrac%7B1%7D%7B2%5E%7B64%7D-%5Cmathtt%7Bmin%7D%7D%20%3D%20%5Cfrac%7B1%7D%7B2%5E%7B64%7D-%5Cfrac%7B2%5E%7B64%7D%28%5Cmathtt%7BEHR%7D-50%29%7D%7B%5Cmathtt%7BEHR%7D%7D%5Cmathtt%7B%7D%7D%5Cnocache)

Plotted, it looks like toward the high-hashrate end:
![](https://i.imgur.com/9uQPuhG.png)

Let's take `1.5x10^19` as a start. That's about 30 Petahash/s. For comparison, Bitcoin hash rate is currently at around 75,000 PH/s. The likelihood of a single collision is around 3x10^-19. 

With respect to the birthday problem, we can look at [already existing tables](https://en.wikipedia.org/wiki/Birthday_problem#Probability_table) for an approximation:

![](https://i.imgur.com/gKMGpUo.png)

For 190 OPRs, the chance of a collision between any hash is 10^-15. That means we can expect a collision in the top 200 every 10^15 blocks, or every 19,025,875,190 years.

### Block Order

Due to the above, there is no reasonable benefit to submitting OPRs early.

