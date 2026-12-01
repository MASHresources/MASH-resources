# Objects and Vectors 

::: {.info-box}
ℹ️ Everything that exists in R is an object. Everything that happens in R is a function call.

John Chambers 

*Creator of the R programming language*.
:::

An [Object]{#objects} is something that R can store and work with. Objects come in various categories such as vectors, matrices, data frames and lists. The simplest of these is vectors.

The word vector is used in different ways in different contexts. In R we can think of a vector as a list of things in order, similar to the idea of a vector in mathematics.

## Defining an object

Recall that, when defining a new object in R we must give it a name that is a continuous string of characters with no spaces. For example, if we wanted to define an object called "New Vector" sensible names would be

<center> `NewVector` or `new_vector`. </center>

Once we have chosen a name for our new object, we need to assign it a value. We do this with the assignment operator


``` r
<- 
```

If we type 


``` r
new_vector <- 
```

we tell R that we want to define a new object called `new_vector`. What we type next will be the definition of the object. 

## Defining a numerical vector
In mathematics, a vector can be thought of as a single line of numbers in order, usually written in a column like so:

$$
\begin{bmatrix}
2 \\
1 \\
0 \\
7 \\
4 \\
\end{bmatrix}
$$

This is called a column vector, but it may also be written as a row which we call a row vector. 

There are a number of ways to define a numerical vector in R. We will discuss some of the most common approaches as follows. 

1. Using `c()` for "combine".
2. Using the `:` symbol.
3. Using `seq()` for "sequence".
4. Using `rep()` for repeat.


### Using `c()` (combine)

The `c()` function combines individual values into a vector. For example:


``` r
new_vector <- c(2, 4, 6, 8)
```

This tells R to combine the numbers 2, 4, 6 and 8 into a vector and store it under the name `new_vector`. Notice that the individual elements must be separated by commas.

When writing code, it is important to be precise: a single character out of place can prevent R from understanding your instructions. However, R generally ignores additional spaces (provided they are not inserted in the middle of an object name). For example, R would interpret all three commands below identically:


``` r
new_vector <- c(2, 4, 6, 8)
new_vector<-c(2,4,6,8)
new_vector <- c( 2 , 4 , 6 , 8 )
```

::: {.info-box}
Try defining `new_vector` in the Console window and look at the Environment window (top right of RStudio). You should see that `new_vector` has appeared as a numerical vector.
:::

<figure>
    <center>
        <img src="media/04_media/C_Vectors_in_R_fig1.png" width="600" title="Figure 1"
             alt="An image showing the top right window (the 'Environment') in RStudio. Under 'Values', 'new_vector' and 'num [1:4] 2 4 6 8' are displayed inline.">
        <figcaption style="text-align:center">
            Figure 1: The top right window (the "Environment") in <b><em>RStudio</b></em>, where`new_vector` is shown to be stored as a numerical vector.
        </figcaption>
    </center>
</figure>


"num" means that the vector has been stored by R as a numerical vector and R is reading the elements of the vector as numbers; `1:4` means that R has labelled the elements of the vector as first, second, third and fourth and the final part lists the elements of the vector.

We can ask R to display the contents of the vector by typing its name.


``` r
new_vector
```

R will display:


```
#> [1] 2 4 6 8
```

The [1] indicates that the first value displayed on that line is the first element of the vector.

#### Vector calculations
We can perform calculations using vectors. For example, typing


``` r
new_vector + 2
#> [1]  4  6  8 10
```

will add $2$ to each element of the vector.

Notice that R performs the calculation on each element individually. We can use the same approach with other mathematical operations. For example:


``` r
new_vector - 2
#> [1] 0 2 4 6
new_vector * 2
#> [1]  4  8 12 16
new_vector / 2
#> [1] 1 2 3 4
new_vector^2
#> [1]  4 16 36 64
```

We can also perform calculations using two vectors. For example, suppose we define another vector:

``` r
another_vector <- c(1, 2, 3, 4)
```

We can then perform calculations, for example


``` r
new_vector + another_vector
#> [1]  3  6  9 12
```


R performs these calculations element by element, pairing the first element of one vector with the first element of the other, the second with the second, and so on. 


### Using the : symbol

The colon symbol, `:`,  provides a convenient shortcut for creating a sequence of consecutive numbers. For example


``` r
vec2 <- 1:20
vec2
#>  [1]  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18
#> [19] 19 20
```

The first line creates a vector containing the whole numbers from 1 to 20 and stores it under the name vec2. The second line asks R to display the vector.

::: {.success-box}
Experiment with other sequences by typing the following commands into the Console:
`2:16` 

`5.6:14`

`3.9:10`
:::

Notice that the colon operator increases or decreases values in steps of one. The sequence starts at the first number and continues in the direction of the second number, stopping before it would pass that number.

### Using seq() (sequence)
The `seq()` function provides greater flexibility when creating numerical sequences. Unlike the colon operator, it allows us to specify the size of the steps between consecutive elements.

For example

``` r
vec3 <- seq(from = 2, to = 20, by = 2)
vec3
#>  [1]  2  4  6  8 10 12 14 16 18 20
```

This creates a vector starting at 2, ending at 20 and increasing in steps of 2.

We can alternatively specify how many elements we want in the vector using the `length.out` argument


``` r
vec4 <- seq(from = 0, to = 1, length.out = 5)
vec4
#> [1] 0.00 0.25 0.50 0.75 1.00
```

This produces a vector containing five equally spaced numbers between 0 and 1.


### Using rep() (repeat)

The `rep()` function creates a vector of repeating values. For example


``` r
vec5 <- rep(3, times = 5)
vec5
#> [1] 3 3 3 3 3
```

This creates a vector containing five repetitions of the number 3.

We can also repeat a vector of numbers:


``` r
vec6 <- rep(c(1, 2, 3), times = 3)
vec6
#> [1] 1 2 3 1 2 3 1 2 3
```

This produces a vector containing the sequence (1, 2, 3) repeated three times.



## Character Vectors

A character vector is similar to a numerical vector but R will interpret the elements as words rather than numbers. This might be helpful if, for example, we have some data about different people and we want to include a list of their names. We define a character vector just like a numerical vector but we must put each element of the vector in inverted commas. For example


``` r
people <- c("Ali”, “Bertha”, “Charlie”)
```


This defines a character vector called `people` which stores the names Ali, Bertha and Charlie. If you type this into the console you will see the new object appear in the environment like so:

<figure>
    <center>
        <img src="media/04_media/C_Vectors_in_R_fig5.png" width="600" title="Figure 5"
             alt="An image showing the 'Environment' window in RStudio. Underneath 'new_vector' and above 'vec2', 'people' and 'chr [1:3] 'Ali' 'Bertha' 'Charlie'' are displayed inline.">
        <figcaption style="text-align:center">
            Figure 5: The top right window (the "Environment") in <b><em>RStudio</b></em> where`people` is shown to be stored as a character vector.
        </figcaption>
    </center>
</figure>

"chr" shows that R is interpreting `people` as a character vector. Note that we did not need to tell R what sort of vector we were defining. Putting the elements in inverted commas was enough for R to know that our vector was a character vector.

The elements of a character vector are called **strings**.

In R, inveted commas, ",  can often be replaced by an apostrophe,  ',  without affeting the output. However, the usual convention is to use ".

::: {.warning-box}
⚠️ You will sometimes see vectors referred to as **atomic vectors**, which means that they can only contain one type of data. For example, a vector can contain either numeric or character values but **not both**. If we try to define a vector with some numbers and some character strings, R will interpret the numbers as character strings - preventing any numerical calculations.
:::

## Summary
We have considered four ways of creating numerical vectors in R.

| Method | Purpose | Example |
|---|---|---|
| `c()` | Combines individual values | `c(2, 4, 6, 8)` |
| `:` | Creates consecutive sequences | `1:10` |
| `seq()` | Creates flexible numerical sequences | `seq(1, 10, by = 2)` |
| `rep()` | Repeats values or sequences | `rep(2, times = 5)` |

Each method is useful in different situations. As you become more familiar with R, you will find yourself using all four regularly.

## Exercise

1. Define a new vector called`vec3` which stores the numbers $3$, $4$, $7$, $9$, $12$.
2. Predict what the following code will do:
<center>
   `vec3 * 1:5`
</center>
Now type the code in the console and check your prediction.
3. Predict what the following code will do:
<center>
   `vec3 + 1:3`
</center>
Now type the code in the console and check your prediction.
4. Create a character vector`ice.cream` which contains the names of your favourite flavours of ice cream.  

(Note that in question $3$ we get an output along with the warning message. When R runs out of values in the second vector, it starts again with the first element.)

### Solutions

<details>
<summary>Solutions</summary>
Here is the code used to do the above exercise:


``` r
#1 
vec3 <- c(3,4,7,9,12)
```


``` r
#2 
vec3*1:5  
#> [1]  3  8 21 36 60
```
Note that: `vec3*1:5` multiplies the first element of`vec3` by $1$, the second element by $2$ and so on


``` r
#3.
vec3+1:3  
#> Warning in vec3 + 1:3: longer object length is not a
#> multiple of shorter object length
#> [1]  4  6 10 10 14
```
Note that: `vec3+1:3` adds $1$ to the first element of `vec3`, $2$ to the second element and $3$ to the third element. Then R "recycles" the numbers `1:3` so the fourth number in the output comes from the fourth element of `vec3` plus $1$ (i.e. $9+1=10$)


``` r
#4
ice.cream <- c("vanilla","coffee","strawberry")
```
<\details>



## Video Content

### Defining vectors 
<div class="video-container">

<iframe
  src='https://cdnapisec.kaltura.com/p/2103181/embedPlaykitJs/uiconf_id/53345422?iframeembed=true&entry_id=1_4okgno95&config[provider]={"widgetId":"1_gj1cgcsa"}' 
  allowfullscreen
  title="1. Defining Vectors">
</iframe>

</div>


### Character vectors
<div class="video-container">

<iframe
  src='https://cdnapisec.kaltura.com/p/2103181/embedPlaykitJs/uiconf_id/53345422?iframeembed=true&entry_id=1_148iyw0r&config[provider]={"widgetId":"1_ozo7hwri"}'  
  allowfullscreen
  title="3. Character Vectors">
</iframe>

</div>
