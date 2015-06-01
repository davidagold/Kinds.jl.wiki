This page will serve as a journal of progress reports.

## May ##
[Sunday, 31st](https://github.com/davidagold/Kinds.jl/wiki/Progress#sunday-53115)   
[Thursday, 28th](https://github.com/davidagold/Kinds.jl/wiki/Progress#wednesday-52715)   

### Sunday, 5/31/15

I've added a branch `compositekinds` whose primary differences from `master` are: (i) renaming of `NaturalKind` to `Kind` and `Kind` to `Taxum`, and (ii) implementation of `Kind` and `Taxum` as concrete types. A `Kind` object, in this branch, has fields `super::Kind` and `essence::Dict{Symbol, DataType}`; a `Taxum` object has fields `kindof::Kind` and `character::Array{Expr, 1}`. 

This approach has shown two advantages. The first is that it provides more straightforward access to the attributes of `Kind` and `Taxum` objects. For instance, the collection of fields that define a `Kind` can now be stored in that very `Kind` object, as opposed to in a `World` object.

The second advantage is the ability to capitalize more effectively on multiple dispatch. In `master`, `NaturalKind` and `Kind` are both abstract types with no concrete instances; multiple dispatch will not distinguish between them. However, in the branch `compositekinds`, the two types actually have concrete instances. 

However, in `compositekinds` the "Kind hierarchy" does not supervene on type hierarchy but rather must be implemented via the `super` and `kindof` fields (which ought to be renamed). 

Functionality added in the `compositekinds` branch includes inheritance of fields from parent kinds and support for showing members of a Taxum:

```
julia> using Kinds

julia> w = World()
World(Dict{Uint64,Dict{Symbol,Any}}())

julia> populate!(w, individuals...)

julia> actualize(w)

julia> @Kind people begin
           :name ::ASCIIString
           :sex ::ASCIIString
           :groupID ::Int64
           :height ::Float64
       end
Kind(nothing,[:groupID=>Int64,:sex=>ASCIIString,:height=>Float64,:name=>ASCIIString])

julia> show(people)
[:groupID=>0,:sex=>"F",:height=>5.72,:gpa=>3.44,:name=>"Troy"]
[:groupID=>0,:sex=>"F",:height=>6.02,:name=>"Niamh"]
[:groupID=>0,:sex=>"M",:height=>5.75,:name=>"John"]
[:groupID=>0,:sex=>"F",:height=>5.72,:name=>"Wendy"]
[:groupID=>0,:sex=>"F",:height=>5.63,:gpa=>3.9,:name=>"Mary"]
[:groupID=>0,:sex=>"F",:height=>5.45,:gpa=>3.76,:name=>"Isabel"]
[:groupID=>0,:sex=>"M",:height=>6.1,:name=>"Gunther"]

julia> @Kind students < people begin
           :gpa ::Float64
       end
Kind(Kind(nothing,[:groupID=>Int64,:sex=>ASCIIString,:height=>Float64,:name=>ASCIIString]),[:gpa=>Float64])

julia> show(students)
[:groupID=>0,:sex=>"F",:height=>5.72,:gpa=>3.44,:name=>"Troy"]
[:groupID=>0,:sex=>"F",:height=>5.63,:gpa=>3.9,:name=>"Mary"]
[:groupID=>0,:sex=>"F",:height=>5.45,:gpa=>3.76,:name=>"Isabel"]

julia> @Taxum tallstudents < students :height > 5.5
Taxum(Kind(Kind(nothing,[:groupID=>Int64,:sex=>ASCIIString,:height=>Float64,:name=>ASCIIString]),[:gpa=>Float64]),[:(:height > 5.5)])

julia> show(tallstudents)
[:groupID=>0,:sex=>"F",:height=>5.72,:gpa=>3.44,:name=>"Troy"]
[:groupID=>0,:sex=>"F",:height=>5.63,:gpa=>3.9,:name=>"Mary"]
```

### Thursday, 5/28/15

Yesterday I began to experiment with means of implementing the core functionality of the `NaturalKind` type hierarchy and the composite `World` type. At these early stages I have implemented individuals simply as `Dict{Symbol, Any}`s, for which I have set `Individual` as a type alias. Each `World` object has a `book::Dict{Uint64, Individual}` field with which to keep track of individuals with which the world is populated; 'Book' is used as a type alias for `Dict{Uint64, Individual}`. As of commit 6d0508ee7c one can populate a `World` object with `Individual`s from an array:

```julia
individuals = [
    [
        :name => "John",
        :sex => "M",
        :groupID => 0,
        :height => 5.75
    ],

    [
        :name => "Mary",
        :sex => "F",
        :groupID => 0,
        :height => 5.63,
        :gpa => 3.90
    ],

    [
        :name => "Gunther",
        :sex => "M",
        :groupID => 0,
        :height => 6.10
    ],

    [
        :name => "Isabel",
        :sex => "F",
        :groupID => 0,
        :height => 5.45,
        :gpa => 3.76
    ],

    [
        :name => "Niamh",
        :sex => "F",
        :groupID => 0,
        :height => 6.02
    ],

    [
        :name => "Wendy",
        :sex => "F",
        :groupID => 0,
        :height => 5.72
    ],

    [
        :name => "Troy",
        :sex => "F",
        :groupID => 0,
        :height => 5.72,
        :gpa => 3.44
    ]
]
```
After `include`ing the above one can do the following
```
julia> using Kinds

julia> w = World()
World(Dict{Uint64,Dict{Symbol,Any}}(),Dict{DataType,Dict{Symbol,DataType}}())

julia> w.book
Dict{Uint64,Dict{Symbol,Any}} with 0 entries

julia> populate!(w, individuals...)

julia> w.book
Dict{Uint64,Dict{Symbol,Any}} with 7 entries:
  0x516b8407b073c7be => [:groupID=>0,:sex=>"F",:height=>5.72,:gpa=>3.44,:name=>"Troy"]
  0xbbf6fff4cb03b4d8 => [:groupID=>0,:sex=>"F",:height=>6.02,:name=>"Niamh"]
  0x319daaa7dbc73844 => [:groupID=>0,:sex=>"M",:height=>5.75,:name=>"John"]
  0xf3fa6aba6d7dfbd0 => [:groupID=>0,:sex=>"F",:height=>5.72,:name=>"Wendy"]
  0x3d2a1b95cd9f7133 => [:groupID=>0,:sex=>"F",:height=>5.63,:gpa=>3.9,:name=>"Mary"]
  0x4e33665fd21dd9b8 => [:groupID=>0,:sex=>"F",:height=>5.45,:gpa=>3.76,:name=>"Isabel"]
  0x5a9c81fce3cac279 => [:groupID=>0,:sex=>"M",:height=>6.1,:name=>"Gunther"]
```

There is a global `actuality::Array{World, 1}` to serve as the actual world. One then uses `actualize` to set `actuality[1]` to `w`:

```
julia> actualize(w)
```

One can then define natural kinds using the `@Natural` macro, which defines an abstract subtype of `NaturalKind` and creates an associated `Dict{Symbol, DataType}` to keep track of the fields declared in the macro call. `KindEssence` is used as a typealias for `Dict{Symbol, DataType}`. Thus one can define a natural kind People as follows:

```
julia> @Natural People begin
           :name ::ASCIIString
           :sex ::ASCIIString
           :groupID ::Int64
           :height ::Float64
       end
Dict{Symbol,Any} with 4 entries:
  :groupID => Int64
  :sex     => ASCIIString
  :height  => Float64
  :name    => ASCIIString
```

`World` objects also have a second field named `catalog`, which is a `Dict{DataType, KindEssence}` to keep track of the natural kinds defined for the `World`. `Catalog` is used as a typealias for `Dict{DataType, KindEssence}`. After creating the `KindEssence` for `People`, the final action of `@Natural` is to add an entry to `actual.catalog` with key `People` and value the associated `KindEssence`:

```
julia> w.catalog
Dict{DataType,Dict{Symbol,DataType}} with 1 entry:
  People => [:groupID=>Int64,:sex=>ASCIIString,:height=>Float64,:name=>ASCIIString]
```

Finally, one can list all the `Individual`s that belong to the kind `People`:

```
julia> show(People)
[:groupID=>0,:sex=>"F",:height=>5.72,:gpa=>3.44,:name=>"Troy"]
[:groupID=>0,:sex=>"F",:height=>6.02,:name=>"Niamh"]
[:groupID=>0,:sex=>"M",:height=>5.75,:name=>"John"]
[:groupID=>0,:sex=>"F",:height=>5.72,:name=>"Wendy"]
[:groupID=>0,:sex=>"F",:height=>5.63,:gpa=>3.9,:name=>"Mary"]
[:groupID=>0,:sex=>"F",:height=>5.45,:gpa=>3.76,:name=>"Isabel"]
[:groupID=>0,:sex=>"M",:height=>6.1,:name=>"Gunther"]
```

One can define a subtype `Students <: People`, however there currently is no support for inheriting the `KindEssence` of `People`:

```
julia> @Natural Students <: People begin
           :name ::ASCIIString
           :sex ::ASCIIString
           :groupID ::Int64
           :height ::Float64
           :gpa ::Float64
       end
Dict{Symbol,Any} with 5 entries:
  :groupID => Int64
  :sex     => ASCIIString
  :height  => Float64
  :gpa     => Float64
  :name    => ASCIIString

julia> Students <: People
true

julia> show(Students)
[:groupID=>0,:sex=>"F",:height=>5.72,:gpa=>3.44,:name=>"Troy"]
[:groupID=>0,:sex=>"F",:height=>5.63,:gpa=>3.9,:name=>"Mary"]
[:groupID=>0,:sex=>"F",:height=>5.45,:gpa=>3.76,:name=>"Isabel"]
```