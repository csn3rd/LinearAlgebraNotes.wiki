## 3.1 Introduction to Determinants

For n >= 2, the **determinant** of an *n* x *n* matrix *A* = [a<sub>ij</sub>] is the sum of *n* terms of the form +-a<sub>1j</sub> det *A<sub>1j</sub>*, with plus and minus signs alternating, where the entries a<sub>11</sub>, a<sub>12</sub>, ..., a<sub>1n</sub> are from the first rows of *A*. In symbols, det *A* = a<sub>11</sub> det *A<sub>11</sub>* - a<sub>12</sub> det *A<sub>12</sub>* + ... + (-1)<sup>(1+n)</sup> a<sub>1n</sub> det *A<sub>1n</sub>* = sum from j = 1 to n of (-1)<sup>(1+j)</sup> a<sub>1j</sub> det *A<sub>1j</sub>*.

Given *A* = [a<sub>ij</sub>], the **(i, j) - cofactor** of A is the  number C<sub>ij</sub> given by C<sub>ij</sub> = (-1)<sup>(i+j)</sup> det *A<sub>ij</sub>*. The determinant of an *n* x *n* matrix *A* can be computed by a cofactor expansion across any row or down any column. The expansion across the *i*th row is det *A* = a<sub>i1</sub>*C<sub>i1</sub>* + a<sub>i2</sub>*C<sub>i2</sub>* + ... + a<sub>in</sub>*C<sub>in</sub>*. The expansion across the *j*th column is det *A* = a<sub>1j</sub>*C<sub>1j</sub>* + a<sub>2j</sub>*C<sub>2j</sub>* + ... + a<sub>nj</sub>*C<sub>nj</sub>*.

If *A* is a triangular matrix, then det *A* is the product of the entries on the main diagonal of *A*.


## 3.2 Properties of Determinants

**Row Operations**\
Let *A* be a square matrix.\
a. If a multiple of one row of *A* is added to another row to produce a matrix *B*, then det *B* = det *A*.\
b. If two rows of *A* are interchanged to produce *B*, then det *B* = -det *A*.\
c. If one row of *A* is multiplied by *k* to produce *B*, then det *B* = *k* x det *A*.

A square matrix *A* is invertible if and only if det A is *not* equal to 0.

If *A* is an *n* x *n* matrix, then det *A*<sup>T</sup> = det *A*.

If *A* and *B* are *n* x *n* matrices, then det(*AB*) = det(*A*) x det(*B*).