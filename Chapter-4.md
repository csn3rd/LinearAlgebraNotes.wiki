## 4.1 Vector Spaces and Subspaces

A **vector space** is a nonempty set *V* of objects, called *vectors*, on which are defined two operations, called *addition* and *multiplication by scalars*, subject to 10 axioms (or rules) listed below. The axioms must hold for all vectors **u**, **v**, and **w** in *V* and for all scalars *c* and *d*.
1. The sum of *u* and *v*, denoted by *u+v*, is in *V*.
2. *u* + *v* = *v* + *u*.
3. (*u* + *v*) + *w* = *u* + (*v* + *w*).
4. There is a zero vector 0 in *V* such that *u* + 0 = *u*.
5. For each *u* in *V*, there is a vector *-u* in *V* such that *u* + (*-u*) = 0.
6. The scalar multiple of *u* by *c*, denoted by *cu*, is in *V*.
7. *c*(*u* + *v*) = *cu* + *cv*.
8. (*c* + *d*)*u* = *cu* + *du*.
9. *c*(*du*) = (*cd*)*u*.
10. 1*u* = *u*.

A **subspace** of a vector space *V* is a subset *H* of *V* that has three properties:\
a. The zero vector of *V* is in *H*.\
b. *H* is closed under vector addition.\
c. *H* is closed under scalar multiplication.

If **v<sub>1</sub>**, ..., **v<sub>p</sub>** are in a vector space *V*, then span{**v<sub>1</sub>**, ..., **v<sub>p</sub>**} is a subspace of *V*.

## 4.2 Null Spaces, Column Spaces, and Linear Transformations

The **null space** of an *m* x *n* matrix *A*, written as Nul *A*, is the set of all solutions of the homogeneous equation *Ax* = 0. In set notation, Nul *A* = {*x*: *x* in R<sup>n</sup> and *Ax* = 0}. The null space is a subspace of R<sup>n</sup>. Equivalently, the set of all solutions of a system *A*x = 0 of *m* homogeneous linear equations in *n* unknowns is a subspace of R<sup>n</sup>.

The **column space** of an *m* x *n* matrix *A*, written as Col *A*, is the set of all linear combinations of the columns of *A*. If *A* = [**a<sub>1</sub>** ... **a<sub>n</sub>**], then Col *A* = span{**a<sub>1</sub>**, ..., **a<sub>n</sub>**}. The column spaces is a subspace of R<sup>m</sup>. The column space is all of R<sup>m</sup> if and only if the equation *Ax* = *b* has a solution for each *b* in R<sup>m</sup>.

A **linear transformation** *T* from a vector space *V* to a vector space *W* is a rule that assigns to each vector *x* in *V* a unique vector *T(x)* in *W*, such that (i) *T(u + v)* = *T(u)* + *T(v)* for all *u*, *v*, in *V*, and (ii) *T(cu)* = *cT(u)* for all *u* in *V* and all scalars *c*.

The **kernel** (or **null space**) of such a *T* is the set of all *u* in *V* such that *T(u)* = 0.

The **range** of *T* is the set of all vectors in *W* of the form *T(x)* for some *x* in *V*.


## 4.3 Linearly Independent Sets; Bases

An indexed set {**v<sub>1</sub>**, ..., **v<sub>p</sub>**} of two or more vectors, with **v<sub>1</sub>** *not* equal to 0 is lnearly dependent if and only if some **v<sub>j</sub>** (with *j* > 1) is a linear combination of the preceding vectors, **v<sub>1</sub>**, ..., **v<sub>j-1</sub>**.

Let *H* be a subspace of vector space *V*. An indexed set of vectors *B* = {**b<sub>1</sub>**, ..., **b<sub>p</sub>**} in *V* is a **basis** for *H* if (i) *B* is a linearly independent set, and (ii) the subspace spanned by *B* coincides with *H*; that is, *H* = span{**b<sub>1</sub>**, ..., **b<sub>p</sub>**}.

**The Spanning Set Theorem**\
Let *S* = {**v<sub>1</sub>**, ..., **v<sub>p</sub>**} be a set in *V*, and let *H* = span{**v<sub>1</sub>**, ..., **v<sub>p<sub>**}.\
a. If one of the vectors in *S* - say, **v<sub>k</sub>** - is a linear combination of the remaining vectors in *S*, then the set formed from *S* by removing **v<sub>k</sub>** still spans *H*.\
b. IF *H* *not* equal to {0}, some subset of *S* is a basis for *H*.

The pivot columns of a matrix *A* form a basis for Col *A*.


## 4.4 Coordinate Systems

**The Unique Representation Theorem**\
Let *B* = {**b<sub>1</sub>**, ..., **b<sub>n</sub>**} be a basis for a vector space *V*. Then for each *x* in *V*, there exists a unique set of scalars c<sub>1</sub>, ..., c<sub>n</sub> such that *x* = c<sub>1</sub>**b<sub>1</sub>** + ... + c<sub>n</sub>**b<sub>n</sub>**. The **coordinates of x relative to the basis *B*** (or the ***B*-coordinates of x**) are the weights c<sub>1</sub>, ..., c<sub>n</sub>.

Let *B* = {**b<sub>1</sub>**, ..., **b<sub>n</sub>**} be a basis for a vector space *V*. Then the coordinate mapping *x* -> [*x*]<sub>*B*</sub> is a one-to-one linear transformation from *V* onto R<sub>n</sub>.

In general, a one-to-one linear transformation from a vector space *V* to a vector space *W* is called an **isomorphism** from *V* to *W*.