# Intro

To understand Bresenham, we must first understand the slower but simpler DDA ( Digital Differential Analyzer ) algorithm

# Digital Differential Analyzer

When rendering a line, we must divide the range of slopes from 0 to 2PI into eight octants. All these 8 cases must be accounted for. We will start with the first octant with slopes ranging from 0 to PI/4.

### Strategy

* Compute slope of two points as **m**
* Plot the rounded values of **x** and **y** onto a display buffer.
* Increment **x** by 1
* Increment **y** by **m**

### Proof

To be written
