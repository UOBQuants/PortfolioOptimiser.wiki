# Welcome to The UoB Quants Specific Coding Standards (SCS)!

## Comments are essential!
Each script/function must contain this kind of comments:
+ Purpose of the script/function (at the top)
+ Explanation of what the next few lines are used to (before every chunk of code that have a specific aim)
> _example_: 
> <br> `%% Generate the sample of X and compute the transformed sample of Y`
> <br> `j_ = 10000; % number of simulations`
> <br> `m = [0.17; 0.06];`
> <br> `s2 = [0.06, -0.03; -0.03, 0.02];`
+ Explanation of what specific lines compute
> _example_:
> <br> `j_ = 10000; % number of simulations`

## Indentation Sytle
Basically, curly brackets (where needed) must be in a new line and everything inside should be indented
<br> _example_: 

    while (x == y)
    {
        something();
        somethingelse();

        if (some_error)
            do_correct();
        else
            continue_as_usual();
    }

### For more look at the [General Coding Standards](http://ex.persici.co.uk/coding-standards)