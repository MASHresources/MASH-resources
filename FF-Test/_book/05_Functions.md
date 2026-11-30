# Functions 

A function is a piece of code designed to perform a particular task.

Functions are one of the most important concepts in R. When we type a function into the console, we say we are **calling** the function. 

For example, 


``` r
vector1 <- c(2,4,6,8)
mean(vector1)
#> [1] 5
```

calculates the mean of the numbers in a numerical vector named `vector1`. 

Alternatively, we can define the vector within the brackets of the function. For example


``` r
mean(c(2,4,6,8))
#> [1] 5
```


A few more simple functions are summarised below:

| Function | Definition |
| :---: | :---: |
| `sd()`          |  standard deviation of the numbers |
| `var()`         |  variance of the numbers|
| `median()`      |  median of the numbers |
| `max()`         |  maximum of the numbers  |
| `min()`         |  minimum of the numbers  |
|  `summary()`    |  five number summary and the mean of the numbers  |

In R, a function always has brackets after its name. Usually, we type *arguments* (inputs) into the brackets. The above functions all require a vector as an argument. How many arguments a function requires and what the arguments are depend on the function. The important principle is that we type the name of the function, then open brackets, then the arguments, then close brackets. If there is more than one argument, we separate the arguments using commas.

## Functions with Other Uses

All the functions described above carry out calculations. Functions can also be used to tell us about properties of an object. Perhaps the simplest example is the `length`. This function tells us how many elements there are in a vector. For example,


``` r
numbers <- c(1,2,3,4,5)
length(numbers)
#> [1] 5
```


The `class` function can be used to tell us what kind of object we are dealing with. For example,


``` r
class(numbers)
#> [1] "numeric"
```

returns the word "numeric" because numbers is a numeric vector.Alternatively, it will return "character" for a character vector e.g. 


``` r
names <- c("Ali", "Bob", "Cat")
class(names)
#> [1] "character"
```

## Using Functions to Manipulate the R Environment

In RStudio, we can use type instructions into the console to alter our Environment rather than clicking buttons. 

For example, we can see a list of all the objects we have defined so far using the function


``` r
ls()
#> [1] "names"   "numbers" "vector1"
```

`ls()` is an abbreviation of "list". This is an example of a function which doesn't require any arguments (i.e. we don't type anything in the brackets).

To remove and object from the environment we can use `remove()`, or rm()`.


``` r
names <- c("Ali", "Bob", "Cat")
rm(names)
```

`remove()` and `rm()` can be used interchangeably.

The remove function can also be used to delete all objects in the environment like so:

we can see a list of all the objects we have defined so far using the function


``` r
rm(list=ls())
```


It is a good idea to use this command before starting a new project so that it doesn't get difficult to keep track of the objects which you have defined. Here the argument of the `rm()` function is `list=ls()`. This tells R to remove a list of objects and that the list to be removed is the list given by the function `ls()`. 

Clicking on the broom symbol in the top right window in RStudio has the same effect as typing `rm(lists=ls())` in the console.

<figure>
    <center>
        <img src="media/05_media/D_Introducing_Functions_in_R_fig2.png" width="700" title="Figure 2"
             alt="An image showing the top right window (the 'Environment') in RStudio. The broom symbol in the top ribbon of the window is circled.">
        <figcaption style="text-align:center">
            Figure 2: The top right window (the "Environment") and the broom symbol in <b><em>RStudio</b></em>.
        </figcaption>
    </center>
</figure>

Finally, we can to quit RStudio we can use


``` r
q()
```
    


## Function help pages

R is a programming language. We can think of all the available functions as the vocabulary of the language. We are unlikely ever to know the details of every function in R (just as we are unlikely ever to learn every word in the dictionary). A wide "vocabulary" will allow us to do more with our language but even a few words will get us somewhere. A reasonable goal is to memorise the details of some useful functions which we use regularly and then make sure that we know how to look up functions which we use less often or which we have forgotten.

Typing `?` followed by the name of a function will bring up the details of the function in the Help tab of the bottom right window. For example, 


``` r
?mean
```
will bring up a help page for the function `mean()` in the Help window. 

<figure>
    <center>
        <img src="media/05_media/D_Introducing_Functions_in_R_fig3.png" width="700" title="Figure 3"
             alt="An image showing the 'Help' tab of the bottom right window in RStudio. A description of the arithmetic mean is given, as well as its usage and arguments.">
        <figcaption style="text-align:center">
            Figure 3: The "Help" tab of the bottom right window in <b><em>RStudio</b></em> when <code style="color: blue;">?mean</code> is typed into the console.
        </figcaption>
    </center>
</figure>

We see that we can input more than one argument into `mean()`. We can, for example,  give a value to the arguement `na.rm` like so


``` r
numbers <- c(1,2,3,4,5)
mean(numbers, na.rm = TRUE)
#> [1] 3
```

The argument `na.rm` must be separated from the first argument by a comma. `rm.na` is short for "remove NA".  "NA" is stands for "Not Available" and it is the standard label for a missing piece of data in R.  `rm.na` is set to "FALSE" by default. In the example above we have set it to "TRUE", so values of NA (if any) will be removed before the mean is calculated.

Often, when we use `?` to look up a function we have been using, we discover that we can use the function to do more than we thought. We may well find that we don't understand all the information given in the help page. Usually, we can find the information we need and not worry about other details.

If we suspect a function exists in R but we don't know what it is, a web browser search will often help.


## Exercise

1. Define a numerical vector with at least ten of your favourite numbers.
2. Use ***R*** to find the mean, median and standard deviation of the numbers in your vector.
3. Remove your vector from the environment using a command in the console.
4. Check your vector has been removed by checking the list of all objects in the environment (do this by typing the appropriate command in the console).
5. Use the "Help" tab to look up the details of the "median" function.
6. Close ***RStudio*** without touching your mouse.


### Solutions

<details>
<summary>Solutions</summary>

Code used:  

1. <code style="color: blue;">&gt; new_vect &lt;- sample(1:100,20, replace=TRUE)</code>  

2. <code style="color: blue;">&gt; mean(new_vect)</code>  
<code>[1] 48.95</code>  
<code style="color: blue;">&gt; median(new_vect)</code>  
<code>[1] 48.5</code>  
<code style="color: blue;">&gt; sd(new_vect)</code>  
<code>[1] 29.63191</code>  

3. <code style="color: blue;">&gt; rm(new_vect)</code>   

4. <code style="color: blue;">ls()</code>  

5. <code style="color: blue;">&gt; ?median</code>

Notes:

The code

<code style="color: blue;">sample(1:100,20, replace=TRUE)</code>

tells ***R*** to sample $20$ numbers at random from the vector <code style="color: blue;">1:100</code> (i.e. pick $20$ numbers from $1, 2, 3, \ldots , 100$ at random).

<code style="color: blue;">replace=TRUE</code>

means that each number can be picked more than once.

You could also answer this question by picking the numbers yourself, e.g.:

<code style="color: blue;">new_vect &lt;- c(...)</code>

To close ***RStudio*** without using your mouse, use the <code style="color: blue;">q()</code> or type: **Ctrl+Q**.

</details>

## Video Content

### Functions 
<div class="video-container">

<iframe
  src='https://cdnapisec.kaltura.com/p/2103181/embedPlaykitJs/uiconf_id/53345422?iframeembed=true&entry_id=1_mwifam7m&config[provider]={"widgetId":"1_b6v9atl6"}' 
  allowfullscreen
  title="1. Vectors Part 1">
</iframe>

</div>
