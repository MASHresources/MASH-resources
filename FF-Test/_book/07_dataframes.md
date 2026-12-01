# Dataframes

A data frame is the name given in R to a very common way of setting out data. The observations are usually arranged in rows and the variables in columns. For example, this dataframe which records the scores of Physics and Chemistry exams along with the hair colour of five (fictional) people. 

|  | Physics score (%) | Chemistry score (%) | Hair Colour |
| :--- | :---: | :---: | :---: |
| Alfred | 75 | 69 | Brown |
| Beatrice | 80 | 74 | Brown |
| Carl | 72 | 80 | Blonde |
| Daphne | 79 | 80 | Black |
| Earl | 65 | 70 | Blonde |



## Defining a Data Frame in R

A dataframe is an object much like a vector or a matrix. To define a dataframe we use the function `data.frame()`. The arguments of the function are vectors which form the columns of the dataframe and the names of the vectors become the names of the columns. 


The following code defines a vector for each variable in the table above, combines the three vectors into a data frame named `df` and asks R to show the data frame.


``` r

phys <- c(75,80,72,79,65)
chem <-  c(69,74,80,80,70)
hair <- c("Brown", "Brown", "Blonde", "Black", "Blonde")
df <- data.frame(phys, chem, hair)
df
#>   phys chem   hair
#> 1   75   69  Brown
#> 2   80   74  Brown
#> 3   72   80 Blonde
#> 4   79   80  Black
#> 5   65   70 Blonde
```

::: {.info-box}
ℹ️ Dataframes are **NOT ATOMIC**, this means they can contain multiple data types for example, character and numeric data.  However, each column must have either character or numeric data only. 
:::

## Setting the row names

If we also want to record the names of the people in our survey, we could just add in another column with their names 



``` r

phys <- c(75,80,72,79,65)
chem <-  c(69,74,80,80,70)
hair <- c("Brown", "Brown", "Blonde", "Black", "Blonde")
people <- c("Alfred", "Beatrice", "Carl", "Daphne", "Earl")
df <- data.frame(phys, chem, hair, people)
df
#>   phys chem   hair   people
#> 1   75   69  Brown   Alfred
#> 2   80   74  Brown Beatrice
#> 3   72   80 Blonde     Carl
#> 4   79   80  Black   Daphne
#> 5   65   70 Blonde     Earl
```


However,  if instead of including `people` as another column we want the names to be the labels of our data rows we can do this using the argument `row.names` for example


``` r
df_1 <- data.frame(phys, chem, hair, row.names = people)
df_1
#>          phys chem   hair
#> Alfred     75   69  Brown
#> Beatrice   80   74  Brown
#> Carl       72   80 Blonde
#> Daphne     79   80  Black
#> Earl       65   70 Blonde
```

Alternatively, we can use the `row.names()` function like so


``` r
df_2 <- data.frame(phys, chem, hair)
row.names(df_2) <- c("Alfred", "Beatrice", "Carl", "Daphne", "Earl")
df_2
#>          phys chem   hair
#> Alfred     75   69  Brown
#> Beatrice   80   74  Brown
#> Carl       72   80 Blonde
#> Daphne     79   80  Black
#> Earl       65   70 Blonde
```

## Adding Extra Columns

For the data frame above we can add a new column like so:

<center>
    <code style="color: blue;">biology_scores &lt;- c(80, 69, 71, 72, 75)</code><br>
    <code style="color: blue;">eg_frame$bio &lt;- biology_scores</code>
</center>
    

The first line defines a new vector called <code style="color: blue;">biology_scores</code> which contains the data we want to add to our data frame. The second line uses <code style="color: blue;">$</code> to define a new column within the <code style="color: blue;">eg_frame</code> data frame called <code style="color: blue;">bio</code>. This new column is then assigned the values from the vector <code style="color: blue;">biology_scores</code>.

Once the new column has been added, the data frame looks like this:

<figure>
    <center>
        <img src="media/07_media/F_Creating_a_data_frame_in_R_fig4.png" width="300" title="Figure 4"
             alt="An image showing the data frame outputted in the console in RStudio when the above code is typed in. It has five rows and four columns, and the column titles are 'phys', 'chem', 'hair' and 'bio', and the rows are labelled 'Alfred', 'Beatrice', 'Carl', 'Daphne' and 'Earl'. In the 'phys' column are the numbers '75, '80', '72', '79' and '65'. In the 'chem' column are the numbers '69', '74', '80', '80' and '70'. In the 'hair' column are 'Brown', 'Brown', 'Blonde', 'Black' and 'Blonde'. In the 'bio' column are the numbers '80', '69', '71', '72' and '75'.">
        <figcaption style="text-align:center">
            Figure 4: A new column, <code style="color: blue;">bio</code>, is added to the <code style="color: blue;">eg_frame</code> data frame, outputted in the console in <b><em>RStudio</b></em>.
        </figcaption>
    </center>
</figure>  

In general, to add a new column, we need code along these lines:

<center>
    <code style="color: blue;">Name of data frame $ name of new column &lt;- vector containing data for the new column</code>
</center>

## Exercise

1\. Create a data frame in R to record what you had for breakfast and how long it took you to travel to work/lectures each day last week (you can make up this data if you neglected to keep records). Set the row names as the days of the week when defining the data frame.  
2\. Record how long it took you to get home each day in a numeric vector (again, fictional data is acceptable). Add this vector to your data frame as a new column.  
3\. Create a data frame in R containing the numbers in this table  

| Team 1 Score | Team 2 Score |
| :---: | :---: |
| 2 | 1 |
| 1 | 1 |
| 3 | 2 |
| 2 | 4 |
| 1 | 3 |

4\. Create a character vector containing the words <code style="color: blue;">game1</code>, <code style="color: blue;">game2</code>, <code style="color: blue;">game3</code>, <code style="color: blue;">game4</code> and <code style="color: blue;">game5</code>. Add this vector to your data frame as the row names.  

### Solutions

<details>
<summary>Solutions</summary>
    
1. <code style="color: blue;">&gt; breakfast &lt;- c("egg", "toast", "toast", "cereal", "egg")</code>    
<code style="color: blue;">&gt; am &lt;- c(20,24,18,20,22)</code>    
<code style="color: blue;">&gt; days &lt;- c("Mon", "Tues", "Wed", "Thur", "Fri")</code>    
<code style="color: blue;">&gt; Mornings &lt;- data.frame(breakfast,am,row.names=days)</code>    
<code style="color: blue;">&gt; Mornings</code>  
<code>     breakfast am</code>  
<code>Mon        egg 20</code>  
<code>Tues     toast 24</code>  
<code>Wed      toast 18</code>  
<code>Thur    cereal 20</code>  
<code>Fri        egg 22</code>

2. <code style="color: blue;">&gt; pm &lt;- c(23,26,24,28,20)</code>  
<code style="color: blue;">&gt; Mornings$pm &lt;- pm</code>  
<code style="color: blue;">&gt; Mornings</code>  
<code>     breakfast am pm</code>  
<code>Mon        egg 20 23</code>  
<code>Tues     toast 24 26</code>  
<code>Wed      toast 18 24</code>  
<code>Thur    cereal 20 28</code>  
<code>Fri        egg 22 20</code>  

3. <code style="color: blue;">&gt; Team1Score &lt;- c(2,1,3,2,1)</code>  
<code style="color: blue;">&gt; Team2Score &lt;- c(1,1,2,4,3)</code>  
<code style="color: blue;">&gt; Scores &lt;- data.frame(Team1Score,Team2Score)</code> 

4. <code style="color: blue;">&gt; Games &lt;- c("game1", "game2", "game3", "game4", "game5")</code>  
<code style="color: blue;">&gt; row.names(Scores) &lt;- Games</code>  
<code style="color: blue;">&gt; Scores</code>  
<code>      Team1Score Team2Score</code>  
<code>game1          2          1</code>  
<code>game2          1          1</code>  
<code>game3          3          2</code>  
<code>game4          2          4</code>  
<code>game5          1          3</code>

</details>





