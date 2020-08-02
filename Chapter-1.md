## 1.1 Systems of Linear Equations
A **linear equation** in the variables x<sub>1</sub>, ..., x<sub>n</sub> is an equation that can be written in the form a<sub>1</sub>x<sub>1</sub> + a<sub>2</sub>x<sub>2</sub> + ... + a<sub>n</sub>x<sub>n</sub> = b where *b* and the **coefficients** a<sub>1</sub>, ..., a<sub>n</sub> are real or complex numbers. The subscript *n* may be any positive integer.

A **system of linear equations** (or a **linear system**) is a collection of one or more linear equations involving the same variables - say, x<sub>1</sub>, ..., x<sub>n</sub>.

A **solution** of the system is a list (s<sub>1</sub>, s<sub>2</sub>, ..., s<sub>n</sub>) of numbers that makes each equation a true statement when the values s<sub>1</sub>, ..., s<sub>n</sub> are substituted for x<sub>1</sub>, ..., x<sub>n</sub>, respectively.

The set of all possible solutions is called the **solution set** of the linear system. Two linear systems are called **equivalent** if they have the same solution set.

A system of linear equations has
1. no solution, or
2. exactly one solution, or
3. infinitely many solutions.

A system of linear equations is said to be **consistent** if it has either one solution or infinitely many solutions; a system is **inconsistent** if it has no solution.

The essential information of a linear system can be recorded compactly in a rectangular array called a **matrix**. Given the system with the coefficients of each variable aligned in the columns, the matrix is called the **coefficient matrix** (or **matrix of coefficients**) of the system. An **augmented matrix** of a system consists of the coefficient matrix with an added column containing the constants from the right sides of the equations.

The **size** of a matrix tells how many rows and columns it has. An **m x n matrix** is a rectangular array of numbers with *m* rows and *n* columns.

**Elementary Row Operations**
1. (Replacement) Replace one row by the sum of itself and a multiple of another row.
2. (Interchange) Interchange two rows.
3. (Scaling) Multiply all entries in a row by a nonzero constant.

Two matrices are called **row equivalent** if there is a sequence of elementary row operations that transforms one matrix into the other.

If the augmented matrices of two linear systems are row equivalent, then the two systems have the same solution set.

**Two Fundamental Questions about a Linear System**
1. Is the system consistent; that is, does at least one solution *exist*?
2. If a solution exists, is it the *only* one; that is, is the solution *unique*?


## 1.2 Row Reduction and Echelon Forms

A rectangular matrix is in **echelon form** (or **row echelon form**) if it has the following three properties:
1. All nonzero rows are above any rows of all zeros.
2. Each leading entry of a row is in a column to the right of the leading entry of the row above it.
3. All entries in a column below a leading entry are zeros.

If a matrix in echelon form satisfies the following additional conditions, then it is in **reduced echelon form** (or **reduced row echelon form**):

4. The leading entry in each nonzero row is 1.
5. Each leading 1 is the only nonzero entry in its column.

Any nonzero matrix may be **row reduced** (that is, transformed by elementary row operations) into more than one matrix in echelon form, using different sequences of row operations.

**Uniqueness of the Reduced Echelon Form**\
Each matrix is row equivalent to one and only one reduced echelon matrix.

A **pivot position** in a matrix A is a location in A that corresponds to a leading 1 in the reduced echelon form of A. A **pivot column** is a column of A that contains a pivot position.

A **pivot** is a nonzero number in a pivot position that is used as needed to create zeros via row operations.

The variables corresponding to the pivot columns in the matrix are called **basic** variables. The other variables are called **free** variables.

**Existence and Uniqueness Theorem**\
A linear system is consistent if and only if the rightmost column of the augmented matrix is *not* a pivot column - that is, if and only if an echelon form of the augmented matrix has no row of the form [0 ... 0 b] with b nonzero. If a linear system is consistent, then the solution set contains either (i) a unique solution, when there are no free variables, or (ii) infinitely many solutions, when there is at least one free variable.


## 1.3 Vector Equations

A matrix with only one column is called a **column vector**, or simply a **vector**. Two vectors in R2 are **equal** if and only if their corresponding entries are equal.

Given two vectors *u* and *v*, their **sum** is the vector *u+v* obtained by adding corresponding entries of *u* and *v*.

Given a vector *u* and a real number *c*, the **scalar multiple** of *u* by *c* is the vector *cu* obtained by multiplying each entry in *u* by *c*.

If *n* is a positive integer, R<sup>n</sup> (read "r-n") denotes the collection of all lists of *n* real numbers, usually written as *n* x 1 column matrices.

The vector whose entries are all zero is called the **zero vector** and is denoted by 0.

**Algebraic Properties of R<sup>n</sup>**\
For all *u*, *v*, *w*, in R<sup>n</sup> and all scalars *c* and *d*:\
(i) u + v = v + u\
(ii) (u + v) + w = u + (v + w)\
(iii) u + 0 = 0 + u = u\
(iv) u + (-u) = -u + u = 0 where -u denotes (-1)u\
(v) c(u + v) = cu + cv\
(vi) (c + d)u = cu + du\
(vii) c(du) = (cd)u\
(viii) 1u = u

Given vectors v<sub>1</sub>, v<sub>2</sub>, ..., v<sub>p</sub> in R<sup>n</sup> and given scalars c<sub>1</sub>, c<sub>2</sub>, ..., c<sub>p</sub>, the vector *y* defined by y = c<sub>1</sub>v<sub>1</sub> + ... c<sub>p</sub>v<sub>p</sub> is called a **linear combination** of v<sub>1</sub>, ..., v<sub>p</sub> with weights c<sub>1</sub>, ..., c<sub>p</sub>.

A vector equation x<sub>1</sub>**a<sub>1</sub>** + x<sub>2</sub>**a<sub>2</sub>** + ... + x<sub>n</sub>**a<sub>n</sub>** = **b** has the same solution set as the linear system whose augmented matrix is [**a<sub>1</sub>** **a<sub>2</sub>** ... **a<sub>n</sub>** **b**]. In particular, **b** can be generated by a linear combination of **a<sub>1</sub>**, ..., **a<sub>n</sub>** if and only if there exists a solution to the linear system corresponding to the matrix.

If **v<sub>1</sub>**, ..., **v<sub>p</sub>** are in R<sup>n</sup>, then the set of all linear combinations of **v<sub>1</sub>**, ..., **v<sub>p</sub>** are denoted by span{**v<sub>1</sub>**, ..., **v<sub>p</sub>**} and is called the **subset of** R<sup>n</sup> **spanned** (or **generated**) **by** **v<sub>1</sub>**, ..., **v<sub>p</sub>**. That is, span{**v<sub>1</sub>**, ..., **v<sub>p</sub>**} is the collection of all vectors that can be written in the form c<sub>1</sub>**v<sub>1</sub>** + c<sub>2</sub>**v<sub>2</sub>** + ... + c<sub>p</sub>**v<sub>p</sub>** with c<sub>1</sub>, ...,  c<sub>p</sub> scalars.


## 1.4 The Matrix Equation Ax = b

If *A* is an *m* x *n* matrix, with columns **a<sub>1</sub>**, ..., **a<sub>n</sub>**, and if **x** is in R<sup>n</sup>, then the **product of *A* and x**, denoted by *A*x, is **the linear combination of the columns of *A* using the corresponding entries in x as weights**.

If *A* is an *m* x *n* matrix, with columns **a<sub>1</sub>**, ..., **a<sub>n</sub>**, and if **b** is in R<sup>m</sup>, the **matrix equation** *A*x = b has the same solution set as the vector equation x<sub>1</sub>**a<sub>1</sub>** + x<sub>2</sub>**a<sub>2</sub>** + ... + x<sub>n</sub>**a<sub>n</sub>** = b which, in turn, has the same solution set as the system of linear equations whose augmented matrix is [ **a<sub>1</sub>** **a<sub>2</sub>** ... **a<sub>n</sub>** **b** ].

The equation *A***x** = **b** has a solution if and only if **b** is a linear combination of the columns of **A**.

Let *A* be an *m* x *n* matrix. Then the following statements are logically equivalent. That is, for a particular *A*, either they are all true statements or they are all false.\
a. For each **b** in R<sup>m</sup>, the equation *A***x** = **b** has a solution.\
b. Each **b** in R<sup>m</sup> is a linear combination of the columns of *A*.\
c. The columns of *A* span R<sup>m</sup>.\
d. *A* has a pivot position in every row.

If *A* is an *m* x *n* matrix, **u** and **v** are vectors in R<sup>n</sup>, and *c* is a scalar, then\
a. *A*(**u** + **v**) = *A***u** + *A***v**.\
b. *A*(*c***u**) = *c*(*A***u**).


## 1.5 Solution Sets of Linear Systems

A system of linear equations is said to be **homogenous** if it can be written in the form *A***x** = **0**, where *A* is an *m* x *n* matrix and **0** is the zero vector in R<sup>m</sup>. Such a system *A***x** = **0** *always* has at least one solution, namely, **x** = **0** (the zero vector in R<sup>n</sup>). This zero solution is usually called the **trivial solution**. For a given equation *A***x** = **0**, the important question is whether there exists a **nontrivial solution**, that is, a nonzero vector **x** that satisfies *A***x** = **0**.

The homogenous equation *A***x** = **0** has a nontrivial solution if and only if the equation has at least one free variable.

Whenever a solution set is described explicitly with vectors, we say that the solution is in **parametric vector form**.

Suppose the equation *A***x** = **b** is consistent for some given **b**, and let **p** be a solution. Then the solution set of *A***x** = **b** is the set of all vectors of the form **w** = **p** + **v<sub>h</sub>**, where **v<sub>h</sub>** is any solution of the homogenous equation *A***x** = **0**.


## 1.7 Linear Independence

An indexed set of vectors {**v<sub>1</sub>**, ..., **v<sub>p</sub>**} in R<sup>n</sup> is said to be **linearly independent** if the vector equation x<sub>1</sub>**v<sub>1</sub>** + x<sub>2</sub>**v<sub>2</sub>** + ... + x<sub>p</sub>**v<sub>p</sub>** = **0** has only the trivial solution. The set {**v<sub>1</sub>**, ..., **v<sub>p</sub>**} is said to be **linearly dependent** if there exist weights *c*<sub>1</sub>, ..., *c*<sub>p</sub>, not all zero, such that *c*<sub>1</sub>**v<sub>1</sub>** + *c*<sub>2</sub>**v<sub>2</sub>** + ... + *c*<sub>p</sub>**v<sub>p</sub>** = **0**.

The columns of a matrix *A* are linearly independent if and only if the equation *A***x** = **0** has *only* the trivial solution.

A set of two vectors {**v<sub>1</sub>**, **v<sub>2</sub>**} is linearly dependent if at least one of the vectors is a multiple of the other. The set is linearly independent if and only if neither of the vectors is a multiple of the other.

**Characterization of Linearly Dependent Sets**\
An indexed set *S* = {**v<sub>1</sub>**, ..., **v<sub>p</sub>**} of two or more vectors is linearly dependent if and only if at least one of the vectors in *S* is a linear combination of the others. In fact, if *S* is linearly dependent and **v<sub>1</sub>** is not equal to **0**, then some **v<sub>j</sub>** (with j > 1) is a linear combination of the preceding vectors, **v<sub>1</sub>**, ..., **v<sub>j-1</sub>**.

If a set contains more vectors than there are entries in each vector, then the set is linearly dependent. That is, any set {**v<sub>1</sub>**, ..., **v<sub>p</sub>**} in R<sup>n</sup> is linearly dependent if p > n.

If a set *S* = {**v<sub>1</sub>**, ..., **v<sub>p</sub>**} in R<sup>n</sup> contains the zero vector, then the set is linearly dependent.


## 1.8 Introduction to Linear Transformations

A **transformation**(or **function** or **mapping**) *T* from R<sup>n</sup> to R<sup>m</sup> is a rule that assigns to each vector **x** in R<sup>n</sup> a vector *T*(**x**) in R<sup>m</sup>.

The set R<sup>n</sup> is called the **domain** of *T*, and R<sup>m</sup> is called the **codomain** of *T*.

For **x** in R<sup>n</sup>, the vector *T*(**x**) in R<sup>m</sup> is called the **image** of **x**(under the action of *T*).

The set of all images *T*(**x**) is called the **range** of *T*.

A transformation(or mapping) *T* is **linear** if:\
(i) *T*(**u** + **v**) = *T*(**u**) + *T*(**v**) for all **u**, **v** in the domain of *T*.\
(ii) *T*(*c***u**) = *cT*(**u**) for all scalars *c* and all **u** in the domain of *T*.

If *T* is a linear transformation, then *T*(**0**) = **0** and *T*(*c***u** + *d***v**) = *cT*(**u**) + *dT*(**v**) for all vectors **u**, **v** in the domain of *T* and all scalars *c*, *d*.

*Repeated action of the above property produces a useful generalization*:\
*T*(*c*<sub>1</sub>**v<sub>1</sub>** + ... + *c*<sub>p</sub>**v<sub>p</sub>**) = *c*<sub>1</sub>*T*(**v<sub>1</sub>**) + ... + *c*<sub>p</sub>*T*(**v<sub>p</sub>**)\
<sub>Note: This is sometimes referred to as a *superposition principle*.</sub>


## 1.9 The Matrix of a Linear Transformation

Let *T* : R<sup>n</sup> → R<sup>m</sup> be a linear transformation. Then there exists a unique matrix *A* such that *T*(**x**) = *A***x** for all **x** in R<sup>n</sup>.\
In fact, *A* is the *m* x *n* matrix whose *j*th column is the vector *T*(**e**<sub>j</sub>), where **e**<sub>j</sub> is the *j*th column of the identity matrix in R<sup>n</sup>:\
*A* = [*T*(**e**<sub>1</sub>) ... *T*(**e**<sub>n</sub>) ]. This matrix *A* is called the **standard matrix for the linear transformation** *T*.\
<sub>Note: The term *linear transformation* focuses on a property of a mapping, while *matrix transformation* describes how such a mapping is implemented.</sub>

A mapping *T*: R<sup>n</sup> → R<sup>m</sup> is said to be **onto** R<sup>m</sup> if each **b** in R<sup>m</sup> is the image of *at least one* **x** in R<sup>n</sup>.

A mapping *T*: R<sup>n</sup> → R<sup>m</sup> is said to be **one-to-one** R<sup>m</sup> if each **b** in R<sup>m</sup> is the image of *at most one* **x** in R<sup>n</sup>.

Let *T*: R<sup>n</sup> → R<sup>m</sup> be a linear transformation. Then *T* is one-to-one if and only if the equation *T*(**x**) = **0** has only the trivial solution.

Let *T*: R<sup>n</sup> → R<sup>m</sup> be a linear transformation, and let *A* be the standard matrix for *T*. Then:\
a. *T* maps R<sup>n</sup> onto R<sup>m</sup> if and only if the columns of *A* span R<sup>m</sup>.\
b. *T* is one-to-one if and only if the columns of *A* are linearly independent.