# Matrices

In mathematics, a matrix is a grid of numbers arranged in rows and columns like so:

$$
\begin{bmatrix}
2 & 1 & 0 & 5 \\
4 & 2 & 3 & 9 \\
0 & 8 & 8 & 1 \\
\end{bmatrix}
$$
We can think of these as being formed of multiple vectors.
Although there are differences between matrices in R and in mathematics, this grid arrangement is the key feature that they have in common.

## Defining a numerical Matrix

Matrices, like vectors, are are objects. To define a matrix in R we use the function `matrix()`. For example, 


``` r
new_matrix <- matrix(1:20, nrow=4, ncol=5)
new_matrix
#>      [,1] [,2] [,3] [,4] [,5]
#> [1,]    1    5    9   13   17
#> [2,]    2    6   10   14   18
#> [3,]    3    7   11   15   19
#> [4,]    4    8   12   16   20
```

The first argument of the `matrix()` function tell R which numbers we want in the matrix. This argument must be a vector. In the above example we have used the vector `1:20`, the numbers 1 to 20. 

The vector can be defined inside the `matrix()` function like so

``` r
new_matrix2 <- matrix(c(1,2,3,4,5,6,7,8,9,10), nrow=2, ncol=5)
new_matrix2
#>      [,1] [,2] [,3] [,4] [,5]
#> [1,]    1    3    5    7    9
#> [2,]    2    4    6    8   10
```

The next arguments, `nrow` and `ncol`, specify how many rows and columns we want the matrix to have. In the above example, we chose 2 rows and 5 columns.


By default, R arranges the data from our vector by populating the entries down the first column, then the second column and so on. The matrix function has a fourth argument `byrow` which is set to FALSE by default. If we change this to `byrow=TRUE`, R starts by assigning data to the first row, then the second row and so on.


``` r
new_matrix_byrow <- matrix(1:20, nrow=4, ncol=5, byrow=TRUE)
new_matrix_byrow
#>      [,1] [,2] [,3] [,4] [,5]
#> [1,]    1    2    3    4    5
#> [2,]    6    7    8    9   10
#> [3,]   11   12   13   14   15
#> [4,]   16   17   18   19   20
```

:::{.warning-box} 
⚠️ The vector containing the data must **always** be the first argument. However, we can put the other arguments in any order as long as the labels  e.g. `nrow`, `ncol` etc  are used. Without labels, these arguments **must** be in the order shown above. 
:::

Each of these three lines of code all define exactly the same matrix

``` r
new_matrix_1  <- matrix(1:20, nrow=4, ncol=5, byrow=TRUE)
new_matrix_2  <- matrix(1:20, ncol=5, byrow=TRUE, nrow=4)
new_matrix_3  <- matrix(1:20, 4, 5, TRUE)
```

## Character Matrices

We can define matrices of character strings in the same way. The resulting matrix is called a character matrix.


``` r
char_vec <- c("a", "b", "c", "d", "e", "f", "g", "h", "i")
char_matrix <- matrix(char_vec, nrow=3, ncol=3)
char_matrix
#>      [,1] [,2] [,3]
#> [1,] "a"  "d"  "g" 
#> [2,] "b"  "e"  "h" 
#> [3,] "c"  "f"  "i"
```


If we define `char_matrix` and `new_matrix` as above, we can see in the Environment window (top right) that the first is stored as a character matrix and the second as a numeric matrix.

<figure>
    <center>
        <img src="media/06_media/E_Matrices_in_R_fig4.png" width=600 title="Figure 4"
             alt="An image showing the top right window (the 'Environment') in RStudio. Under 'Data', 'char_matrix' and 'chr [1:3, 1:3] 'a' 'b' 'c' 'd' 'e' 'f' 'g' 'h' 'i'' are displayed inline, and underneath that 'new_matrix' and 'int[1:4, 1:5] 1 6 11 16 2 7 12 17 3 8...' are displayed inline. 'chr' and 'int' are cricled. Under 'Values', 'char_vec' and 'chr [1:9] 'a' 'b' 'c' 'd' 'e' 'f' 'g' 'h' 'i'' are displayed inline.">
        <figcaption style="text-align:center">
            Figure 4: The top right window (the "Environment") in <b><em>RStudio</b></em> where <code style="color: blue;">char_matrix</code> is shown to be a stored as a character matrix and <code style="color: blue;">new_matrix</code> is shown to be stored as a numeric matrix.
        </figcaption>
    </center>
</figure>

`chr` stands for character and `int` stands for integer (whole numbers).


## Combining vectors into matrices

It may be more convenient to define a vector for each row or column of a matrix and then combine them into a matrix. This can be done using the functions `rbind()` and `cbind()`. 


``` r
vec1 <- c(1,2,3)
vec2 <- c(4,5,6)
rows <- rbind(vec1, vec2)   # rbind() combines the vectors row-wise 
rows
#>      [,1] [,2] [,3]
#> vec1    1    2    3
#> vec2    4    5    6
```
Similarly, we can combine vectors as columns 


``` r
vec1 <- c(1,2,3)
vec2 <- c(4,5,6)
cols <- cbind(vec1, vec2)   # cbind() combines the vectors column-wise 
cols
#>      vec1 vec2
#> [1,]    1    4
#> [2,]    2    5
#> [3,]    3    6
```

## Combining Numeric and Character Vectors

Numeric and character vectors can also be combined to make a matrix using `rbind()` and `cbind()`.


``` r
letters <- c("a","b","c")
vec2 <- c(4,5,6)
cols <- cbind(letters, vec2)   # cbind() combines the vectors column-wise 
cols
#>      letters vec2
#> [1,] "a"     "4" 
#> [2,] "b"     "5" 
#> [3,] "c"     "6"
```

But if we check how R has stored this matrix in the Environment, we will see that it is a character matrix.  

This means that R is now classifying the second column of the matrix (values 4, 5, 6) as characters and not numbers. This is also evident by the fact the the numbers are in inverted commas, `" "`.


:::{.warning-box}
⚠️ **Matrices are atomic** like vectors and can only take one data type! When we combine a character vector and a numeric vector, the numeric data is 'coerced' into characters. If we want a row (or column) of numerical data and another with data stored as characters, we need to use a special object called a Dataframe. 
:::

## Exercise

Define:

1. A numerical matrix ordered by columns
2. A numerical matrix ordered by rows
3. A character matrix
4. Three numerical vectors of length $5$ named `a`,  `b` and `c` respectively.
5. A matrix which has vectors `a`,  `b` and `c` as its rows.
6. A matrix which has vectors `a`,  `b` and `c` as its columns.


### Solutions

<details>
<summary>Solutions</summary>

1. First let's create a numerical vector of random integers using the `sample()` command. 


``` r
num_vect1 <- sample(0:9, 12, replace=TRUE)
num_vect1 
#>  [1] 3 2 5 3 7 6 8 1 2 2 9 6
```

This creates a vector of random integers between $0$ and $9$ of length $12$

  
To create a matrix ordered by columns (remember the default is by columns) use


``` r
num_mat_col <- matrix(num_vect1, nrow=3, ncol=4)
num_mat_col 
#>      [,1] [,2] [,3] [,4]
#> [1,]    3    3    8    2
#> [2,]    2    7    1    9
#> [3,]    5    6    2    6
```

2. To create a matrix ordered by rows:  

``` r
num_mat_row <- matrix(num_vect1, nrow=3, ncol=4, byrow=TRUE)
num_mat_row 
#>      [,1] [,2] [,3] [,4]
#> [1,]    3    2    5    3
#> [2,]    7    6    8    1
#> [3,]    2    2    9    6
```

3. To create a character matrix we first define some character vectors then combine them

``` r
fruit_vector <- c("apple", "banana", "cherry")
veg_vector <- c("artichoke", "broccoli", "carrot")
chr_mat_col <- cbind(fruit_vector, veg_vector, nrow=3, ncol=2) 
```


4. Now to create three vectors:  

``` r
a <- sample(0:9,5,replace=TRUE)
b <- c(1,2,3,4,5)
c <- 1:5
```

5. 

``` r
row_matrix <- rbind(a,b,c) 
row_matrix
#>   [,1] [,2] [,3] [,4] [,5]
#> a    2    2    4    3    9
#> b    1    2    3    4    5
#> c    1    2    3    4    5
```

6.

``` r
col_matrix <- cbind(a,b,c) 
col_matrix
#>      a b c
#> [1,] 2 1 1
#> [2,] 2 2 2
#> [3,] 4 3 3
#> [4,] 3 4 4
#> [5,] 9 5 5
```
    
<\details>



## Video Content

### Matrices Part 1
<div class="video-container">

<iframe
  src='https://cdnapisec.kaltura.com/p/2103181/embedPlaykitJs/uiconf_id/53345422?iframeembed=true&entry_id=0_1i32vlg5&config[provider]={"widgetId":"1_f6td7xp5"}'  
  allowfullscreen
  title="1. Matrices Part 1">
</iframe>

</div>

### Matrices Part 2
<div class="video-container">

<iframe
  src='https://cdnapisec.kaltura.com/p/2103181/embedPlaykitJs/uiconf_id/53345422?iframeembed=true&entry_id=0_75tbda05&config[provider]={"widgetId":"1_y9z7q1gg"}'  
  allowfullscreen
  title="1. Matrices Part 2">
</iframe>

</div>
