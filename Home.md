
# Table of Contents

**[0. Introduction](https://github.com/davidagold/Nierika.jl/wiki#0-introduction)**  
**[I. Data Management](https://github.com/davidagold/Nierika.jl/wiki#i-data-management)**  
**[II. Statistical Functionality](https://github.com/davidagold/Nierika.jl/wiki#ii-statistical-functionality)**  
  


# 0. Introduction

Humans tend to reason about data by reasoning about the objects to which the data pertain. Consider for instance the following data table:
```
julia> dfpeople
6x4 DataFrame
| Row | name      | sex | groupID | height  |
|-----|-----------|-----|---------|---------|
| 1   | "John"    | "M" | 0       | 5.87216 |
| 2   | "Mary"    | "F" | 0       | 6.23242 |
| 3   | "Gunther" | "M" | 0       | 6.42986 |
| 4   | "Isabel"  | "F" | 0       | 5.58172 |
| 5   | "Niamh"   | "F" | 0       | 5.91746 |
| 6   | "Wendy"   | "F" | 0       | 5.55808 |
```
I may be interested to study the average height of people who are female, or I may wish to study the histogram of `sex` over people of above-average height. These research topics are phrased entirely in terms of the *kind of thing* of which each observation is an instance, namely a person. In particular, when I set out to study the average height of females, I am identifying a particular *kind of person*, that is the kind of people who have `sex=="F"`. Working with subsets of the above data amounts to working with more fine-grained kinds of people. 

Arranging the data into a table as above provides a useful means of formalizing such intentions. However, these formalisms are sometimes unnatural, since our intuitive reasoning about kinds of people must be translated to statements about the rows and columns of the table. Depending on the functionality of the language in which the table is implemented, expressing precisely what one wishes to do with precisely which subset of the data can feel clunky and inefficient.

At the same time, a growing number of databases are storing data in non-relational formats. To add support for non-relational data in Julia would be worthwhile, for it would allow greater interaction between Julia and database architectures such as MongoDB. I believe it can also be the foundation, along with Julia's strong metaprogramming facilities, for a highly expressive and integrated data management and analysis API. The central feature of my proposal is the `Kind` type hierarchy, which will allow users to reason naturally about data without the intermediary of a table. 



This project has three components:


# I. Data Management


## A new environment for handling data in Julia


A central part of this project is to implement an 


##  

## `Kind`s

```julia
@Natural People
    name::ASCIIString
    sex::ASCIIString
    height::Float64
end
```
Creates an abstract type `People <: Kind`. Since abstract types themselves don't have named fields, the macro would do something like create a `Dict{Symbol, DataType}` whose keys would be the properties (as symbols) with respective values the type annotations. There will be a function such as

```julia
members{T<:Kind}(kind::T)
```
That lists all registered individuals of `Kind` `T`. Such a function -- let's call it `members` -- may work by pulling the dictionary associated with `T`, finding all registered individuals with appropriately named fields with values of the appropriate type (according to the dictionary), and listing them in a table. `members` would be the basis of standard operations such as taking the mean over all individuals of a particular `Kind`, the semantics for which could then look like

```julia
mean(height, @ofkind People)
```

### Subsets

Now suppose we want to work with a subset of the individuals of kind `People`. For instance, we may want to find the mean height only of individuals taller than 6'. When working with tabular data one must reason in terms of rows and columns in order to select the appropriate subset. Granted, DataFramesMeta provides some very ergonomic means of doing so. For instance, one can write

```julia
dftallpeople = @where df :height .> 6
mean(dftallpeople[:height])
```

That's not bad. However, this approach can become cumbersome when one wishes to restrict the data set according to multiple conditions. Furthermore, one may wonder: why can't I just tell my program that I want to take the mean height of people taller than 6'? Why do I need to reason about a table in order to perform this operation? The `Kind` framework would seek to eliminate the tabular middleperson. One identifies a more specific kind of `People`, as below

```julia
@Kind TallPeople <: People begin
    height > 6
end
```
This creates an abstract type `TallPeople <: People <: Kind`. The macro `@Kind` would generate a `Vector{Expr}` of conditions associated with the type `TallPeople`, in this case the expression `:(height > 6)`. We can then implement

```julia
mean(height, @ofkind TallPeople)
```

With only one condition, the savings may seem meager, however pretty the semantics. The potential advantages of using `Kind`s becomes more apparent when one wishes to restrict according to many conditions. For instance, the following

```julia
@Kind ComplicatedPeople <: People
    :height > 6
    :eyecolor = ("blue" | "brown")
    :education = "undergrad"
    :insured = "yes"
    :age < 30
end
```
is considerably neater than including all of the above conditions in a single `@where` call.


### Groupings

It is natural to group individuals into subsets according to the value of some property and then perform an operation on each 

```julia
mygrouping = @Group TallPeople by(sex)
```

creates an object of type `Group{TallPeople}`. If `by` can be implemented to accept multiple arguments, as it should, then there ought to be no practical need to create "subgroup". The parametric type `Group{T}` can then probably be implemented as a composite type, which may make it easier to implement something like

```julia
mean(height, mygrouping)
```

which would return a table with a row for each value of `sex` and a column with the respective `mean(height)`.


### Recoding Data

Oftentimes we want to work with data observation-by-observation. In tabular data this amounts to working row-by-row. I've added an `@byrow` macro that provides this functionality in DataFramesMeta:

```julia
@byrow dfpeople begin
    if :fun == true
        groupID = 1
    end
end
```
With `Kind`s, such an operation would read
```julia
@forall People begin
    if :fun == true
        groupID = 1
    end
end
```

# II. Statistical Functionality

## Statistical Models

### General Linear Models

### Hierarchical Models

### Non-parametric Models

### Graphical Models

## Learning Models

## Interfacing Statistical Models and Learning Models



 