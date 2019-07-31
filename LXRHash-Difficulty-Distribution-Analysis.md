I wanted to know whether or not the hashes resulted by LXR can be used as a pseudo-random value or not.

## Methodology
I generated 1,907,966 hashes (one minute's worth) and calculated the difficulty by reading the first 8 bytes as a big-endian uint64. I divided the range of uint64 (0 to 2^64-1) into 1000 equal sized buckets and inserted the difficulties into those buckets.

## Results

Buckets are the X axis, with count per bucket on the Y axis:
![distribution over buckets](https://i.imgur.com/DovsmO8.png)

This turns out to be as expected. With 1,907,966 hashes and 1000 buckets, we would expect each bucket to have around 1907 entries. Looking at the Y axis, almost all buckets fall into the +/- 100 range of the target, making the results fairly uniformly distributed.

Now let's look at the histogram of the same data set:
![histogram](https://i.imgur.com/E0kdXzi.png)

This represents a [normal distribution](https://en.wikipedia.org/wiki/Normal_distribution) that we expect to see in a random value. Most buckets contain around ~1907 entries, with outliers being less common the further they are. There are no outliers past a certain distance 

## Conclusion

The results of the Difficulty calculation using LXRHash are uniformly distributed and we can use it as a pseudo-random base.