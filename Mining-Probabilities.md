# One Hash

The difficulty is a pseudo-random number between 0 and 2^64-1. The probability of a hash being exactly X is therefore ![1/2^64](http://mathurl.com/render.cgi?%5Cfrac%7B1%7D%7B2%5E%7B64%7D%7D%5Cnocache). This makes the math fairly straightforward.

The probability of one hash being greater than X is ![(2^64 - X) / 2^64](http://mathurl.com/render.cgi?%5Cfrac%7B%282%5E%7B64%7D%20-%20X%29%7D%7B2%5E%7B64%7D%7D%5Cnocache)

# Effective Hash Rate

Since our cutoff is the top 50 difficulties, we can calculate the EHC using the **minimum difficulty** of the top 50. The formula is:
![EHR = (50 * 2^64) / (2^64 - min)](http://mathurl.com/render.cgi?EHR%20%3D%20%5Cfrac%7B%2850%20*%202%5E%7B64%7D%29%7D%7B%282%5E%7B64%7D%20-%20min%29%7D%5Cnocache)
where *min* is the minimum difficulty of that block.

This yields the approximate amount of total hashes during the entire block. To get the Hashes/s, divide it by 540.

# Expected Minimum Difficulty

The reverse of the previous, we can calculate the expected minimum if we know the overall effective hash rate:

![min = \frac{2^{64}(EHR-50)}{EHR}](http://mathurl.com/render.cgi?min%20%3D%20%5Cfrac%7B2%5E%7B64%7D%28EHR-50%29%7D%7BEHR%7D%5Cnocache)