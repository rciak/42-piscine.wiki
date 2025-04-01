# Preliminary remarks

* Text blocks / text parts that are introduced with "**Mathematical note:**" can be skipped. 
  Reading them 
  might be elucidating though, if mathematical notions like *bijective mapping* or *Cartesian Product* are known. 

* It seems that Github Markdown does not always render LaTeX Code correctly, e.g. the 
  alignment of the matrix environment looks wrong for the first entry.

# Naming and task

Consider four **outer boundaries** like
```math
$$
\begin{matrix}
  & | & 2 & 2 & 3 & 1 & | &   \\
— & | & — & — & — & — & | & — \\
2 & | &   &   &   &   & | & 1 \\
2 & | &   &   &   &   & | & 3 \\
1 & | &   &   &   &   & | & 4 \\
2 & | &   &   &   &   & | & 2 \\
— & | & — & — & — & — & | & — \\
  & | & 2 & 3 & 1 & 2 & | &
\end{matrix}
$$
```
and associate them with looking from `NORTH`, `SOUTH`, `WEST`, `EAST`,
e.g. `2 2 3 1` is associated with looking from `NORTH`.

We formulate the task for arbitrary outer boundaries (with possible values `1`, `2`, `3`, `4`).

**Task:** Decide if there is some `4×4` **Latin square** such that the given outer boundaries (with respect to the **Skyscraper Game**) are met.

**Example:**
The above outer boundaries allow a solution:
```math
$$
\begin{matrix}
  & | & 2 & 2 & 3 & 1 & | &   \\
— & | & — & — & — & — & | & — \\
2 & | & 3 & 2 & 1 & 4 & | & 1 \\
2 & | & 1 & 4 & 3 & 2 & | & 3 \\
1 & | & 4 & 3 & 2 & 1 & | & 4 \\
2 & | & 2 & 1 & 4 & 3 & | & 2 \\
— & | & — & — & — & — & | & — \\
  & | & 2 & 3 & 1 & 2 & | &
\end{matrix}
$$
```

# How we tackled the problem

The task can be split into three subtasks:

1. Find a way to get all of the 576 Latin squares of size `4×4`.
2. Calculate the outer boundaries for all of them.
3. Check if one of these outer boundaries matches the given outer boundaries. If yes take take the corresponding Latin square as solution. If no there is no solution.

While the second and the third step can be done quite straightforward, the first step is much harder. Therefore we describe in more detail how we solved that first subtask in the next Subsection.

# The four Basic Latin squares of size `4×4` and their offsprings.

We shall see that all 576 Latin squares of size `4×4` can be regarded as variations of four Basic Latin squares
$B_1, B_2, B_3, B_4$. This variations consist of changing the order of their respective columns and rows. More precisely the following is described in this section: 

* A practical *notation for* the *permutations* that describe the change of the order of a Latin squares columns and (last three) rows,
* The process of how to come *from an arbitrary Latin square* of size `4×4` *to its associated Basic Latin square*,
* How inverting that process allows to *generate all Latin squares of size `4×4` from these four Basic Latin squares*.

## A practical notion for permutations

Permutations of four indexes, say $1, 2, 3, 4$, can be used to describe how the order of the columns of a `4×4` Latin square (or any other  `4×4` matrix actually) is being changed. Of the various ways of notations we have finally found one that suited our needs well:
* List first the index of the column that should end up as new column 1, 
* then the index of the column that should end up as new column 2,
* afterwards the index of the column that should end up as new column 3, and
* finally the index of the column that should end up as new column 4.

Same for rows instead of columns.

**Examples:**
Applying the permutation `1 2 3 4` to either the *columns* or the *rows* of the Latin square
```math
$$
\begin{bmatrix}
  3 & 2 & 1 & 4 \\
  1 & 4 & 3 & 2 \\
  4 & 3 & 2 & 1 \\
  2 & 1 & 4 & 3
\end{bmatrix}
=:  L
$$
```
does not change the Latin square. Applying the permutation `1 3 2 4` to the *columns* of $L$ would swap its second and third column. Applying the permutation `2 3 4 1` to the *columns* of $L$ would yield the Latin square
```math
$$
\begin{bmatrix}
  2 & 1 & 4 & 3 \\
  4 & 3 & 2 & 1 \\
  3 & 2 & 1 & 4 \\
  1 & 4 & 3 & 2
\end{bmatrix}
$$
``` 

Applying the permutation `1 4 2 3` to the *rows* of $L$ would yield the Latin square
```math
$$
\begin{bmatrix}
  3 & 2 & 1 & 4 \\
  2 & 1 & 4 & 3 \\
  1 & 4 & 3 & 2 \\
  4 & 3 & 2 & 1
\end{bmatrix}
$$
```  
<br>

**Convention:** Instead of saying the very correct, but lengthy
> ... applying the permutation $p$ to the columns of ...

and
> ... applying the permutation $p$ to the rows of ...

we also speak of $p$ more shortly as a **column permutation** and a **row permutation**, respectively.

> [!NOTE] 
> **Mathematical note:** Mathematically one could make this more sound by *interpreting* sequences like `1 4 3 2` one time as a *permutation*, i.e. a bijective mapping $\lbrace 1, 2, 3, 4\rbrace \to \lbrace 1, 2, 3, 4\rbrace$, and another time as a *column permutation* or *row permutation*, respectively, i.e. in the sense of a bijective mapping on the set of all Latin squares of size `4×4` that changes columns or rows, respectively.

### From an arbitrary Latin square to its associated Basic Latin square

Let subsequently $L$ denote an arbitrary `4×4` Latin square. 

**Sorting columns**: We can transform $L$ into a Latin square $\tilde L$ of the form

```math
$$
\tilde L = 
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  * & * & * & * \\
  * & * & * & * \\
  * & * & * & *
\end{bmatrix}
$$
```
by changing the order of columns suitably (or doing nothing if the first row of `L` is already `1 2 3 4`)

**Example**: For the Latin square

```math
$$
\begin{bmatrix}
  3 & 2 & 1 & 4 \\
  2 & 1 & 4 & 3 \\
  4 & 3 & 2 & 1 \\
  1 & 4 & 3 & 2
\end{bmatrix}
$$
```
we can achieve this by
applying the column permutation `3 2 1 4`, i.e. by swapping its first and third column, resulting in the Latin square
```math
$$
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  4 & 1 & 2 & 3 \\
  2 & 3 & 4 & 1 \\
  3 & 4 & 1 & 2 
\end{bmatrix}
$$
```

**Sorting rows**: Next we can transform $\tilde L$ into a Latin square $B$ of the form
```math
$$
B =
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  2 & * & * & * \\
  3 & * & * & * \\
  4 & * & * & *
\end{bmatrix}
$$
```

by changing the order of the last three rows suitably (or doing nothing if the first column of $\tilde L$ has already the required ordering).

**Example**: For the Latin square 
```math
$$
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  4 & 1 & 2 & 3 \\
  2 & 3 & 4 & 1 \\
  3 & 4 & 1 & 2 
\end{bmatrix}
$$
```

we can achieve this by 
applying the row permutation `1 3 4 2`, resulting in the Latin square
```math
$$
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  2 & 3 & 4 & 1 \\
  3 & 4 & 1 & 2 \\
  4 & 1 & 2 & 3
\end{bmatrix}
$$
```

The `4×4` Latin squares that look like $B$ play a crucial role in our algorithm and get therefore a name.

**Definition**:
Every `4×4` Latin square of the form 
```math
$$
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  2 & * & * & * \\
  3 & * & * & * \\
  4 & * & * & *
\end{bmatrix}
$$
```

is called ***Basic Latin square*** (of size `4×4`).

**Theorem**:
There are exactly four basic Latin squares, namely

```math
$$
B_1 :=
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  2 & 1 & 4 & 3 \\
  3 & 4 & 1 & 2 \\
  4 & 3 & 2 & 1
\end{bmatrix}, \quad
B_2 :=
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  2 & 1 & 4 & 3 \\
  3 & 4 & 2 & 1 \\
  4 & 3 & 1 & 2
\end{bmatrix}, \quad
B_3 :=
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  2 & 4 & 1 & 3 \\
  3 & 1 & 4 & 2 \\
  4 & 3 & 2 & 1
\end{bmatrix}, \text{ and } \quad
B_4 :=
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  2 & 3 & 4 & 1 \\
  3 & 4 & 1 & 2 \\
  4 & 1 & 2 & 3
\end{bmatrix} .
$$
```

*Sketch of proof:*
$B_1, B_2, B_3$ and $B_4$ are obviously Basic Latin squares (of size `4×4`).
To the contrary consider now an arbitrary Basic Latin square
```math
$$
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  2 & * & * & * \\
  3 & * & * & * \\
  4 & * & * & *
\end{bmatrix} =: B
$$
```
 (of size `4×4`).
We need to show that $B$ equals to one of the Latin squares
$B_1, B_2, B_3, B_4$.
Somewhere in the second and third row of $B$ there must be a `4`. By Sudoku like reasoning we conclude that $B$ must be either of the form
```math
$$
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  2 & 4 & * & * \\
  3 & * & 4 & * \\
  4 & * & * & *
\end{bmatrix}
\text{ or }
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  2 & * & 4 & * \\
  3 & 4 & * & * \\
  4 & * & * & *
\end{bmatrix}
$$
```
In the first case continuing the Sudoku like reasoning let us find $B = B_3$. In the second case we ask where the entry `2` can be placed in the third and forth row and find that there are only two possibilities: Either $B$ is of the form
```math
$$
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  2 & * & 4 & * \\
  3 & 4 & 2 & * \\
  4 & * & * & 2
\end{bmatrix}
\text { or }
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  2 & * & 4 & * \\
  3 & 4 & * & 2 \\
  4 & * & 2 & *
\end{bmatrix}.
$$
```
Continuing the Sudoku like reasoning we find that $B$ must equal $B_1, B_2$ or $B_4$. QED.

### Generate all Latin squares of size 4×4 from the Basic Latin squares

The previous subsection shows that any Latin square $L$ (of size `4×4`) transforms into one of the Basic Latin squares $B_1$, $B_2$, $B_3$ or $B_4$ when ordering first their columns and afterwards their last three rows. 
Graphically expressed:
```math
$$
  \quad L \overset{c}{{}\rightarrow} \tilde L \overset{r}{{}\rightarrow} B,  \qquad (1)
$$
```
where $c$ is a column permutation, $r$ is a row permutation of the last three rows and $B$ is
one of the four Basic Latin squares $B_1$, $B_2$, $B_3$ or $B_4$. 
> [!NOTE]
> **Mathematical note:** Given $L$ the column permutation $c$, 
> the row permutation $r$ (of the last three rows!) and the Basic Latin square $B$ are *uniquely determined*:
>  
> Applying to $L$ a column permutation different from that $c$ would result in a Latin square whose first row 
> is not in the right order `1 2 3 4` 
> (and this can not be corrected by any row permutation that changes at most the second, third and forth row).
> Thus $c$ is uniquely determined. 
>   
> For similar reasons also the row permutation $r$ is uniquely determined. Consequently also $B$, 
> resulting from applying the uniquely determined column permutation $c$ and the uniquely determined row permutations $r$ to $L$,
> is uniquely determined.

The inverted process is
```math
$$
  \quad L \overset{\overline{c}}{{}\leftarrow} \tilde L \overset{\overline{r}}{{}\leftarrow} B,  \qquad (2)
$$
```
where
* $\overline{r}$ is the row permutation invers to $r$, i.e. $\overline{r}$ is changing rows such that the effect of $r$ is undone,
* $\overline{c}$ is the column permutation invers to $c$, i.e. $\overline{c}$ is changing columns such that the effect of $c$ is undone.

In essence the inverse process states: The arbitrary Latin square can be generated
from its associated Basic Latin square, being one of the Basic Latin squares $B_1$, $B_2$, $B_3$ or $B_4$.
  
Thus a solution for the first subtask of generating all 576 Latin squares (of size `4×4`) is found:
```math
$$
\begin{align*}
  &\text{For each Basic Matrix } B \text{ (of the four ones) do:}\\
  &\quad\text{   For each row-permutations } \rho \text{ of the last three rows (3! = 6 many) do:}\\
  &\qquad\text{      Permute the rows of } B \text{ according to } \rho, \text{calling the result } \tilde{L}.\\
  &\qquad\text{      For each column permutation } \gamma \text{ (all 4! = 24) do:}\\
  &\quad\qquad\text{         Permute the columns of } \tilde L \text{according to } \gamma, \text{ calling the result } L.\\
\end{align*}
$$
```

> [!NOTE] 
> **Mathematical note:** One can prove that the above procedure not only does produce all Latin squares (of size `4×4`) 
> but that it is also producing every Latin square only once, avoiding producing duplicates:  
>   
> Let $\mathcal{L}_4$ be the set of all 
> Latin squares (of size `4×4`) and $\mathcal{B}_4 = \lbrace B_1, B_2, B_3, B_4 \rbrace$ the set of all Basic Latin squares (of size `4×4`). Further let $\mathcal{P}_4$ and $\mathcal{P}_3$, respectively, denote the set of permutations $\lbrace 1,2,3,4 \rbrace \to \lbrace 1,2,3,4 \rbrace$ and the set of permutations $\lbrace 2,3,4 \rbrace \to \lbrace 2,3,4\rbrace$, respectively.  
The set of corresponding column and row permutations (of the last three rows) are called $\Pi_4$ and $\Pi_3$, respectively.
>   
> The mapping given by  
> $$\quad (B, p_\text{row}, p_\text{col}) \mapsto p_\text{col}\big(p_\text{row}(B)\big)$$  
> is a bijection between the Cartesian Product $$\mathcal{B}_4 \times \Pi_3 \times \Pi_4$$ and $$\mathcal{L}_4$$, since it is both 
> surjective and injective:
>   
> The *surjectivity* follows directly from (2) above: An arbitrary Latin square $$L \in \mathcal{L}_4$$ can be written in the form 
> $$L = \overline{c}\big( \overline{r}(B) \big)$$, where $$B \in \mathcal{B}$$, 
> $$\overline{c} \in \Pi_4$$ and $$\overline{r} \in \Pi_3$$.
>
> To show the *injectivity* let $$B, \tilde B \in \mathcal{B}_4$$, $$p_\text{row}, \tilde p_\text{row} \in \Pi_3$$ and 
> $$p_\text{col}, \tilde p_\text{col} \in \Pi_4$$ with  
>   $$\quad p_\text{col}\big(p_\text{row}(B)\big) = \tilde p_\text{col}\big(\tilde p_\text{row}(B)\big) =: L .\quad (3)$$
> Setting 
> $$c := p_\text{col}^{-1}$$, $$\tilde c := \tilde p_\text{col}^{-1}$$,
> $$r := p_\text{row}^{-1}$$, $$\tilde r := \tilde p_\text{row}^{-1}$$         
> equation $$(3)$$ can be rewritten via the two equations 
>   $$\quad r\big(c(L)\big) = B$$ (with every ingredients as in (1)!) and  
>   $$\quad \tilde r\big(\tilde c(L)\big) = \tilde B$$ (again with every ingredients as in (1)!).  
> By the uniqueness result from the previous mathematical note we get
> $$c = \tilde c$$, $$r = \tilde r$$ and $$B = \tilde B$$. Consequently 
> $$(B, p_\text{row}, p_\text{col}) = (\tilde B,\tilde p_\text{row}, \tilde p_\text{col})$$.
>   
> The just proven bijectivity gives the nice side result that there are indeed $$576$$ Latin squares, 
> explaining where this number is coming from.
>   
> **Corollary:** In particular there are  
> $$\quad |\mathcal{L}_4| 
>       = |\mathcal{B} \times \Pi_3 \times \Pi_4| 
>       = |\mathcal{B}| \cdot |\Pi_3| \cdot |\Pi_4| 
>       = |\mathcal{B}| \cdot |\mathcal{P}_3| \cdot |\mathcal{P}_4| 
>       = 4 \cdot 3! \cdot 4!
>       = 576$$
> Latin squares of size `4×4`.

Taking into account that for a particular
Latin square $L$ (of size `4×4`) there is exact one column permutation followed by exactly one row permutation (of the last three rows) that transforms $L$ into a Basic Latin square (of size `4×4`) one can show 

Let `$mathcal{L}_4$` be the set of all 
4XXX4
Latin squares.
//Set of basic matrices//
//Set P_4 of permutation  
// ++ P_3

The mapping given by
   L mapsto (p_c, p_r, N)
is a bijection 
between  
...
and 
...Cartesian Product


In particular there are 4! * 3! * 4 = 576 Latin squares of size
4XXX4.  


Mathematically one could make this more sound by *interpreting* sequences like `1 4 3 2` one time as a *permutation*, i.e. a bijective mapping $\lbrace 1, 2, 3, 4\rbrace \to \lbrace 1, 2, 3, 4\rbrace$, and another time as a *column permutation* or *row permutation*, respectively, i.e. in the sense of a bijective mapping on the set of all Latin squares of size `4×4` that changes columns or rows, respectively.



**Summary**: 
Every
4XXX4
Latin square `L` can be transformed into one of the Latin squares 
B_1, ...
by first applying a permutation `p_c` to its four columns, and then applying a permutation `p_r` to its *last three* rows.

*Remark*: Note therein that there is exactly one column permutation `p_c`, that transforms `L` to the form `M` and exactly one row permutation that transforms `M` to the form `N`.


### A mathematical note

This subsection is not necessary for understanding the stuff explained in the next section. For readers that are familiar with the mathematical concepts of *Cartesian Products of Sets* and *Bijections* it might though be elucidating to read it, e.g. because it explains why there are exactly 576 Latin squares of size 
4XXX4.  

**Mathematical Note**:
Let `$mathcal{L}_4$` be the set of all 
4XXX4
Latin squares.
//Set of basic matrices//
//Set P_4 of permutation  
// ++ P_3

The mapping given by
   L mapsto (p_c, p_r, N)
is a bijection 
between  
...
and 
...Cartesian Product


In particular there are 4! * 3! * 4 = 576 Latin squares of size
4XXX4.  


## Doing the steps in the inverse way 


## Generating the 576 Latin squares.

576 = 4 * 4! * 3!


We
* generate all of them 
* Generate all Latin squares from the Basic Matrices by applying suitable permutations on their rows and columns, respectively.
* We calculate the outer boundary and compare it with the user input.
* If during this process we have a match, we have found a solution and print it and stop.  
  Else we have no solution and print `Error` followed by a newline.



# Basic Data Stucture:

```
char line[4]
```
is used to store

* **permutations** of rows and columns,
* **The rows** of a matrix,
* each of the four **outer boundaries** given by the user.

Set it via
```
set_line(char* line, char* str)
```
e.g. `set_line(row[0], "1423")` for setting the first row of a matrix, or  
`set_line(col_permut, "1023")` for setting a column (or row) permutation.


# Method for generating all 4x4 Latin Squares

## Basic Matrices

All of the 576 Latin Squares can / will be generated from the following four basic matrices, by applying certain row permutations and column permutations on them. These are:

`B_1 = ...`
...

## Notation for Permutations

2134 
-->
1234
2431
(upwards: Col 2 goes to Col 1 ... Col 4 to Col 2....)

## Our algorithm

We
* Generate all Latin squares from the Basic Matrices by applying suitable permutations on their rows and columns, respectively.
* We calculate the outer boundary and compare it with the user input.
* If during this process we have a match, we have found a solution and print it and stop.  
  Else we have no solution and print `Error` followed by a newline.

So our algorithm reads in Pseudo-code:

```
For every Basic Matrix B do:
   For each row-permutations `row_perm` from `0123`, `0132`, `0213`, `0231`, `0312`, `0321` do:
      Permute the rows of B: `C = permut_rows(row_perm, B)`
      For each column permutation `col_perm` (all 4! = 24) do:
         Permute the columns of C: `D = permut_cols(col_perm, C)`
         Calculate the four outer boundaries `N`, `E`, `S`, `W` of `D` and  compare them with the user input:
         If all outer boundaries `N`, `E`, `S`, `W` match their corresponding counterpart from the user input
           print `D` (followed by a newline)
           stop

Print `Error`