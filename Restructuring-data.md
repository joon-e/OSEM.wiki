# Restructuring data

OSEM data is, just like the questionnaire data, on a *participant level* (one row per participant). Depending on your data analysis strategy, it may be necessary to restructure the data. Here are some ways to achieve this in R. I highly recommend to use the [Tidyverse](https://www.tidyverse.org/) packages to restructure data. For the following, it is assumed that the dataset is in an R object called `data` and the tidyverse packages were loaded with `library(tidyverse)`.

## Restructure data to selection level

The restructure data to a *selection level* (one row per selected spoke per participant), we need to convert our data from [wide to long format](http://www.cookbook-r.com/Manipulating_data/Converting_data_between_wide_and_long_format/).

```r
selections <- data %>%
  # Select only CASE ID and selection variables
  select(CASE, matches("CL\\d{2}_01")) %>%
  # Restructure to selection level
  gather(selection, selected_spoke, matches("CL\\d{2}_01")) %>%
  # Filter only rows with selection information
  filter(!is.na(selected_spoke) & selected_spoke != 0) %>%
  # Extract selection count
  mutate(selection = as.numeric(str_sub(selection,3,4)),
         CASE = as.factor(CASE)) %>%
  arrange(CASE, selection)
```
This will return a dataset of the following format:

```r
  CASE  selection selected_spoke
  <fct>     <dbl> <chr>         
1 114           1 1             
2 114           2 4             
3 115           1 4             
4 115           2 2             
5 115           3 3             
```

## Restructure data to decision level

To restructure data to a *decision level* (one row per selectable spoke per selection decision per participant, and a variable indicating which one of the spokes was selected), we can further restructure the `selections` dataset we created above.

First, we will create a dataframe containing all possible participant identifier, selection count, and spokes:

```r
num_spokes = 4 # Number of spoke links on hub page

decisions <- with(selections,
                  expand.grid(
                    CASE = levels(CASE),
                    selection = seq(1, max(selection), 1),
                    spoke = seq(1, num_spokes, 1)
     ))
```

We can now combine this dataframe with our selection data:

```r
decisions <- decisions %>%
  left_join(selections, by = c("CASE", "selection")) %>%
  filter(!is.na(selected_spoke)) %>%
  mutate(selected = if_else(selected_spoke == spoke, 1, 0)) %>%
  select(-selected_spoke) %>%
  arrange(CASE, selection, spoke)
```
This will return a dataset of the following form:

```r
   CASE  selection spoke selected
   <fct>     <dbl> <dbl>    <dbl>
1  114           1     1        1
2  114           1     2        0
3  114           1     3        0
4  114           1     4        0
5  114           2     1        0
6  114           2     2        0
7  114           2     3        0
8  114           2     4        1
9  114           3     1        0
10 114           3     2        0
```

## Restructure to spoke level

From here, we can easily restructure the data to *spoke level* (one row per spoke). For example, to get the total clicks per spoke, we can simply `group_by()` by spoke and then `summarise()` the `selected` variable:

```r
spoke_total_clicks <- decisions %>%
  group_by(spoke) %>%
  summarise(n_clicks_total = sum(selected))
```
...which will result in:

```r
  spoke n_clicks_total
  <dbl>          <dbl>
1     1              2
2     2              3
3     3              2
4     4              3
```
Some additional steps are needed if we instead want the number of clicks per selection per spoke:

```r
spoke_clicks <- decisions %>%
  group_by(spoke, selection) %>%
  summarise(clicks = sum(selected)) %>%
  mutate(selection = paste("n_click_", selection, sep = "")) %>%
  spread(selection, clicks)
```
...which will result in:

```r
  spoke n_click_1 n_click_2 n_click_3
  <dbl>     <dbl>     <dbl>     <dbl>
1     1         1         1         0
2     2         1         2         0
3     3         0         0         2
4     4         2         1         0
```

## Unpack cursor tracking vectors

Cursor tracking data is stored in three comma-separated vectors per selection decision. We can unpack those vectors as follows:

```r
data %>%
  # Select participant identifier and cursor vectors for first selection decision
  select(CASE,
         x = MO01_01,
         y = MO01_02,
         t = MO01_03) %>%
  # Split vectors at comma into list
  modify_at(2:4, str_split, ",") %>%
  # Unnest elements
  unnest(c(x, y, t))
```
This will return a dataset of the following form:

```r
    CASE x     y     t    
   <int> <chr> <chr> <chr>
1    114 0     0     0    
2    114 1262  411   200  
3    114 959   336   300  
4    114 722   287   400  
5    114 710   285   500  
6    114 608   385   600  
7    114 555   418   700  
8    114 481   457   800  
9    114 481   458   900  
10   114 483   471   1100
```
