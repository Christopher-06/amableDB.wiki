<img align="left" style="width: 40%" src="https://raw.githubusercontent.com/Christopher-06/christopher-06/master/amabledb-logo.jpg">

<span style="margin: auto; padding-top: 10px">amableDB is a fast (nosql) database which is specially designed for finding similar float-vectors. For that it depends on the amazing [nmslib-library](https://github.com/nmslib/hnswlib). All CRUD-Operations will be supported via simple HTTP-Requests (GET and POST). So you can use it in any programming language you like!


## Motivation
For my project "Hive Discover" I had to do some KNN-Search over Post-Data. A neural network analyzed the text-body of different posts. As a result, I got 46 different values from 0 - 1 which represents the 46 categories. So to find similar posts I had to find similar vectors and I looked for a library for this kind of job. I ended up using the NMSLIB-Implementation of k-Nearest-Neighbor.
I found out that elastic-search supports this type of operation but it requires way to much memory. So I thought: Can this not be lightweight? Also it does not support the knn-Search.  
That is why I created the amableDB project. It should help people who want to find quick and easy similar vectors with different search algorithms (currently only the knn-Search is available; later will be more: SVC, Linear Regression...).
</span>