# Minimum Difficulty

We start with the following: `expected amount = number of tries * probability`. Expected amount is 50, number of tries is the total hashrate THR, probability is (2^64-X)/2^64. We want to solve for X.

![](https://i.imgur.com/NDLjUJn.png)

# Total Hashrate

We start with the minimum difficulty and solve for `THR`.

![](http://mathurl.com/render.cgi?%0A%5Cbegin%7Baligned%7D%0A%5Cmathtt%7Bmin%7D%20%26%20%3D%202%5E%7B64%7D%5Cfrac%7B%28%5Cmathtt%7BTHR%7D%20-%2050%29%7D%7B%5Cmathtt%7BTHR%7D%7D%20%20%26%20%5Ccolor%7Bred%7D%5Ctextrm%7Bmultiply%20by%20%7D%20%5Cmathtt%7BTHR%7D%20%5C%5C%20%5C%5C%0A%5Cmathtt%7Bmin%7D*%5Cmathtt%7BTHR%7D%20%26%20%3D%202%5E%7B64%7D%28%5Cmathtt%7BTHR%7D%20-%2050%29%20%26%20%5Ccolor%7Bred%7D%5Ctextrm%7Bexpand%20right%20side%7D%20%5C%5C%20%5C%5C%0A%5Cmathtt%7Bmin%7D*%5Cmathtt%7BTHR%7D%20%26%20%3D%202%5E%7B64%7D*%5Cmathtt%7BTHR%7D%20-%202%5E%7B64%7D*50%20%26%20%5Ccolor%7Bred%7D%5Ctextrm%7Badd%20%7D%202%5E%7B64%7D*50%20%5C%5C%20%5C%5C%0A%5Cmathtt%7Bmin%7D*%5Cmathtt%7BTHR%7D%20-%202%5E%7B64%7D*%5Cmathtt%7BTHR%7D%20%26%20%3D%20%20-%202%5E%7B64%7D*50%20%26%20%5Ccolor%7Bred%7D%5Ctextrm%7Bmultiply%20by%20-1%7D%20%5C%5C%20%5C%5C%0A2%5E%7B64%7D*%5Cmathtt%7BTHR%7D%20-%20%5Cmathtt%7Bmin%7D*%5Cmathtt%7BTHR%7D%20%26%20%3D%20%202%5E%7B64%7D*50%20%26%20%5Ccolor%7Bred%7D%5Ctextrm%7Bfactor%20out%20%7D%20%5Cmathtt%7BTHR%7D%20%5C%5C%20%5C%5C%0A%5Cmathtt%7BTHR%7D%20%28%202%5E%7B64%7D%20-%20%5Cmathtt%7Bmin%7D%29%20%26%20%3D%20%202%5E%7B64%7D*50%20%26%20%5Ccolor%7Bred%7D%5Ctextrm%7Bdivide%20by%20%7D%20%282%5E%7B64%7D-%5Cmathtt%7Bmin%7D%29%20%5C%5C%20%5C%5C%0A%5Cmathtt%7BTHR%7D%20%26%20%3D%20%5Cfrac%7B%202%5E%7B64%7D*50%7D%7B2%5E%7B64%7D%20-%20%5Cmathtt%7Bmin%7D%7D%20%0A%5Cend%7Baligned%7D%0A%5Cnocache)

