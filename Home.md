# `Kinds.jl` Project Proposal

**NOTE 6/1:** The reader is welcome to see the [progress page](https://github.com/davidagold/Kinds.jl/wiki/Progress) for a sense of how current experimental implementations of the draft below are taking shape.

# Table of Contents

**[0. Introduction](https://github.com/davidagold/Nierika.jl/wiki#0-introduction)**   
**[I. Data Management and Querying](https://github.com/davidagold/Nierika.jl/wiki#i-data-management-and-querying)**  
    * **[I.a. A new environment for handling data in Julia](https://github.com/davidagold/Nierika.jl/wiki#a-new-environment-for-handling-data-in-julia)**   
    * **[I.b. `NaturalKind` and `Kind{K<:NaturalKind}`](https://github.com/davidagold/Kinds.jl/wiki#naturalkind-and-kindknaturalkind)**   
    * * **[I.b.i. The `NaturalKind` type hierarchy](https://github.com/davidagold/Kinds.jl/wiki#the-naturalkind-type-hierarchy)**   
    * * **[I.b.ii. The `Kind{K<:NaturalKind}` type hierarchy family](https://github.com/davidagold/Kinds.jl/wiki#the-kindknaturalkind-type-hierarchy-family)**   
    * **[I.c. Groupings](https://github.com/davidagold/Nierika.jl/wiki#groupings)**   
    * **[I.d. Recoding Data](https://github.com/davidagold/Nierika.jl/wiki#recoding-data)**  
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
I may be interested to study the average height of people who are female, or I may wish to study the frequency of each possible value for `sex` over people of above-average height. These research topics are phrased entirely in terms of the *kind of thing* of which each observation is an instance, namely a person. In particular, when I set out to study the average height of females, I am identifying a particular *kind of person*, that is the kind of people for whom `sex == "F"`. Working with subsets of the above data thus amounts to working with more fine-grained kinds of people. 

Arranging the data into a table provides a useful means of formalizing such intentions. However, it also requires that we translate our intuitive reasoning about kinds of objects -- for instance, people -- into statements about the rows and columns of the table. These statements must cohere with the logic of the system that operates on the rows and columns -- a logic whose structure does not necessarily mirror that of our intuition. Depending on the functionality of the language in which the table is implemented, expressing precisely what one wishes to do with precisely which subset of the data can feel clunky and inefficient. 

Meanwhile, though largely for other reasons, a growing number of databases are storing data in non-relational formats. To add support for non-relational data in Julia would be worthwhile simply for expanding Julia's possible means of interaction with such non-relational databases. However, I believe support for non-relational data can also, along with Julia's flexible type system, strong metaprogramming facilities and multiple dispatch, be the foundation for a highly expressive data management and analysis API. The central feature of my proposal are the `NaturalKind` and `Kind{K<:NaturalKind}` type hierarchies (referred to collectively as `Kind`s), which will allow users to express naturally their reasoning about data without the intermediary of a table. 

[5/28 EDIT: Of course, there is nothing to prevent one from adapting this proposal to create such an API for `DataFrames` or other relational data structures, too. Doing so should be a central part of the project.]


This project has three main, concurrent parts:
   
1. Build a framework for non-relational data structures in Julia modeled after MongoDB's JSON-styled documents. This includes developing an API for reading and writing files containing such structures from the REPL.
2. Implement the `NaturalKind` and `Kind{K<:NaturalKind}` type hierarchies as described below. The framework built around these hierarchies will ground the primary API for querying, manipulating and analyzing the data structures cited directly above. 

3. Develop an API for formulating, fitting, and predicting from statistical models in terms of the structures described above. The hope is that the `Kind`s framework will bring a new level of expressiveness to the process of statistical modeling by allowing users to bypass importing their data into a tabular structure. This part of the project is also intended to serve as a testing grounds for ideas about API unification discussed in threads such as [JuliaStats/Roadmap.jl#4](https://github.com/JuliaStats/Roadmap.jl/issues/4) and [JuliaStats/Roadmap.jl#11](https://github.com/JuliaStats/Roadmap.jl/issues/11).

Parts 1 and 2 will be the primary focus of the project during the span of JSoC. However, I intend to engage part 3 throughout as well, albeit to a lesser extent, since integrability with both existing and experimental statistical modeling APIs ought to inform the development of the `Kind`s framework. 

[**UPDATE 6/1**: I now believe that it may be best for the project to focus equally on each of the three paths described above. It may also be appropriate to list a fourth part, namely integration and development of the existing statistical framework in Julia. I am open to suggestions as to how this project may best contribute to a coherent, flexible and expressive framework for statistical reasoning and analysis in Julia.] 

# I. Data Management and Querying

## A new environment for handling data in Julia


A central part of this project is to implement a framework for accessing, manipulating, querying and storing non-relational data structures. As of commit 283cb4f1c2, the current state of the project employs simple `Dict{Symbol, Any}` objects as the 

```julia
[
    :name => "Niamh",
    :sex => "F",
    :groupID => 0,
    :height => 5.91746
]
```

Thus, the atomic non-relational data structures of Kinds.jl will consist of entries containing a *property field* (or, simply, a *field*), such as `:name`, and a *value*, such as `"Niamh"`. Each bundle of entries such as above will be called, at least in this proposal, an *individual*. Below, `Individual` is used as a typealias for `Dict{Symbol, Any}`. 

One will be able to read individuals into an object of type `World` by calling something like

```julia
populate!(World(), <filename>)
```

The latter is a composite type with a field `book::Dict{Unit, Individual}` to keep track of individuals read into the world object. `populate!(w, -)` generates a hash for each individual in `-` and adds an entry to `w.book` with key the hash and entry the individual.

In order to query the data in `w`, one must first "actualize" it. `Kinds.jl` will export by default a name `actual::World`. and it is to the book of whichever world `actual` names that all queries by the user will be directed. To set `actual = w` the user may call `actualize(w)`. 

If one wished to draw analogies, we might say that individuals are to `Worlds` what rows are to `DataFrame`s. However, a significant difference is that, in the present framework, the user may maintain multiple `::World`s in her namespace without having to specify explicitly which `::World` is the target of a query; the target is always `actual`. (I intend to investigate other means of achieving this effect). 

[NOTE 5/28 as mentioned above, this ought to be adaptable to the case of relational data structures.]

Once the user has actualized `w` she may query against the individuals registered in `w`'s `book`. For instance, she could ask for a list of all individuals that have a particular field, say `name`. Doing so might look like

```julia
has(name)
```

A key feature of Kinds.jl is that users can define "kinds" of objects and query the world's book for individuals of that kind. This allows users to reason about data as they would naturally reason about the objects to which the data pertain. Such functionality is provided by the `NaturalKind` and `Kind{K<:NaturalKind}` type hierarchies.    

## `NaturalKind` and `Kind{K<:NaturalKind}`

The core features of the proposed system are built around the parallel type hierarchies headed by `NaturalKind` and `Kind{K<:NaturalKind}`. In short, users can define subtypes (via macro) of `NaturalKind` to represent general kinds of objects such as people, toys or countries. These types are declared along with the fields that, together, make the kind what it is. We will refer to these user-defined types as "natural kinds". On the other hand, `Kind{K<:NaturalKind}` subtypes represent subsets of natural kinds defined by placing conditions on the properties declared in the definition of the kind. For instance, a user may create a subtype of `Kind{Countries}` to represent countries that have population greater than a certain quantity. We will refer to these user-defined subtypes of `Kind{K<:NaturalKind}` as "kinds". Occasionally we will refer to natural kinds and kinds together as simply "kinds" when it is clear from context which of "natural kind" or "kind" is intended.


### The `NaturalKind` type hierarchy

As a concrete example, let's consider again the data in the example table from the introduction. Suppose now that the data are encoded in a non-relational format as described above. Assuming we have loaded the data file into our "world", we may now begin to work with the data by defining natural kinds and kinds. 

Intuitively, an individual belongs to a natural kind `K` if it includes all of the fields included in the declaration of `K`. For instance, we might define a natural kind `People` as follows:

```julia
@Natural People begin
    name::ASCIIString
    sex::ASCIIString
    height::Float64
    groupID::Int64
end
```
The macro will create an abstract type `People <: NaturalKind`, and each individual in our dataset will belong to the kind `People` (though, importantly, they are not objects of type `People`.) 

Since abstract types themselves don't have named fields, the macro would do something like create a `Dict{Symbol, DataType}` whose keys would be the properties (as symbols) with respective values the type annotations. From this dictionary one can implement the essential function

```julia
members{K<:NaturalKind}(kind::K)
```

that lists all registered individuals of `actual` belonging to the natural kind `K`. Such a function may work by pulling the dictionary associated with `K`, finding all registered individuals in `actual.book` with appropriately named fields whose corresponding values of the appropriate type and finally listing all such individuals in a `DataArray`. 

A natural kind is thus more of a "view" of our data, i.e. of the individuals in `actual`, than it is a container for the data. It is a way of organizing individuals according to the properties they have in order to support natural and expressive queries. `members` would be the basis of standard operations such as taking the mean over all individuals of a particular natural kind, the semantics for which could then look like

```julia
mean(height, People)   
```     
    
The reason for making natural kind types abstract is so that one may define natural kind hierarchies such as `Students <: People <: Animals` that allow for the inheritance of fields. Thus one may declare a natural kind `Students` by calling

```julia
@Natural Students <: People begin
    gpa::Float64
end
```
which is equivalent to creating a natural kind with all the fields of `People` as well as the additional field `gpa`.

We pause here to consider the rules according to which a given individual ought to be counted as belonging to a natural kind. The case of `Students` and `People` strongly suggests that an individual that has all the fields declared in a natural kind along with additional fields ought to be said to belong to the natural kind in question. If one wishes to take the average height over all `People`, it would not make sense to exclude `Students` because they have an additional field `gpa`. However, considering a converse example strongly suggests that if an individual has only a proper subset of the fields required of a natural kind then this individual should *not* be said to belong to the natural kind and that a missing field should *not* be taken to indicate a missing value. For instance, it would not make sense to count newborn babies, who clearly are not in school, as `Students` with missing `gpa` values. In order to register a value as missing for an individual, one must enter the field for the individual and leave its value blank (or perhaps enter `nothing` or some other null-ish value).


### The `Kind{K<:NaturalKind}` type hierarchy family

Suppose we want to work with a subset of the individuals belonging to the natural kind `People`. For instance, we may want to find the mean height only of individuals taller than 6'. When working with tabular data one must reason in terms of rows and columns in order to select the appropriate subset. Granted, DataFramesMeta provides some very ergonomic means of doing so. For instance, one can write

```julia
dftallpeople = @where df :height .> 6
mean(dftallpeople[:height])
```

The `Kind{K<:NaturalKind}` type framework aims to eliminate the tabular middleperson and let the user express her desired subset entirely in terms of natural kinds and properties. She need only identify a more specific kind of `People` by placing constraints on the fields that define the natural kind `People`:

```julia
TallPeople = @KindOf People :height > 6
```
This creates an abstract type `TallPeople <: Kind{People}`. Here we note a significant difference between kinds and natural kinds. The latter are defined only in terms of fields, upon which no constraints are placed, whereas the former are defined in terms of *conditions on the fields assigned to the parameter `K`*. The macro `@KindOf` generates a `Vector{Expr}` of conditions associated with the type `TallPeople`, in this case the vector `[:(height > 6); ]`. We can then implement

```julia
mean(height, TallPeople)
```

which works as expected. The user will be able to include multiple conditions, though its unclear if that is best implemented as a varargs feature or with support for `begin end` blocks:

```julia
ComplicatedPeople = @KindOf People begin
    :height > 6
    :fun == true
    :eyecolor == "green"
    :education == "undergraduate"
end
```

Note that `Kind{People}` *cannot* be a subtype of `People`. This may seem strange at first -- after all, shouldn't `ShortPeople` be a subtype of `People`? However, I believe there is something of a logic to this scheme, insofar as the subtype relation reflects the notion "is a natural kind of" and insofar as one is willing to grant that, trivially, a specific kind of `People`, say `TallPeople` is a natural kind of "kind of `People`", though not a natural kind of `People` itself.


## Groupings

It is often useful to group individuals into subsets according to the value of some property and then perform an operation (say, take the mean of another common attribute) on each group. With natural kinds and kinds one is able to do so by calling

```julia
mygrouping = @Group TallPeople by(sex)
```

to create an object of type `Group{TallPeople}`. Such objects will similarly act as "views" of the individuals in `actualy`. If `by` can be made to accept multiple arguments then there ought to be no practical need to create "subgroup". It even seems prima facie that one could do without the call to `by` unless also wishes to allow uses such as
```julia
@Group TallPeople ShortPeople by(sex)
```
in which case the call to `by` would help to differentiate the (natural) kind arguments from the field arguments for parsing internal to `@Group`. 

```julia
mean(height, mygrouping)
```

which would return a table with a row for each value of `sex` and a column with the respective `mean(height)`. Use of

```julia
mean(height, @Group TallPeople ShortPeople by(sex))
```

might be made to return a table such as

```
4x3 DataFrame
| Row | kind        | sex | meanheight |
|-----|-------------|-----|------------|
| 1   | TallPeople  | "F" | 6.17299    |
| 2   | TallPeople  | "M" | 5.32379    |
| 3   | ShortPeople | "F" | 6.16459    |
| 4   | ShortPeople | "M" | 5.40737    |
```

This possibility illustrates a general theme in the philosophy of `Kinds.jl`: tables arise naturally as the *result* of various queries and are often very useful to *return* from a function. If I want to compute, say, the variance of the `meanheight`s above, it makes no sense to go through the trouble of contriving some sort of kind hierarchy to do so. It is much more efficient to record such results in a table from which they may be queried. I intend the functionality in `Kinds.jl` to eliminate the need for tables *in the process of producing such results.* 


## Recoding Data

Oftentimes we want to recode or otherwise manipulate data observation-by-observation (preferably not by hand). In tabular data this amounts to working row-by-row. I've added an `@byrow` macro that provides this functionality in DataFramesMeta:

```julia
@byrow dfpeople begin
    if :fun == true
        groupID = 1
    end
end
```
With kinds, such an operation would read along the lines of
```julia
@forall People begin
    if :fun == true
        groupID = 1
    end
end
```

# II. Statistical Functionality

NOTE: This section is in progress.




## Statistical Models

## Learning Models




 