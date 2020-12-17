Welcome to the algorithms wiki!

Algo is a language to your software design and system.

Real Estate (location-location-location) 

Software    (Performance! Performance!! Performance!!)

Performance is at bottom of the heap of all requirements of the computer science but very important to achieve all other commodities (user experience, feasibility etc.) 

Pre-requisite
   Probability (Math)
   Arithmetic series (Math) 

Logarithm  
 

<table class="wikitable" style="text-align:center; margin:1em auto 1em auto;">

<tbody><tr>
<th scope="col">Base <span class="texhtml mvar" style="font-style:italic;">b</span>
</th>
<th scope="col">Name for log<sub><i>b</i></sub> <i>x</i>
</th>
<th scope="col">ISO notation
</th>
<th scope="col">Other notations
</th>
<th scope="col">Used in
</th></tr>
<tr>
<th scope="row">2
</th>
<td><a tag="Binary_logarithm" title="Binary logarithm">binary logarithm</a>
</td>
<td><span class="texhtml">lb <i>x</i></span><sup id="cite_ref-gullberg_17-0" class="reference"><a tag="#cite_note-gullberg-17"></a></sup>
</td>
<td><span class="texhtml">ld <i>x</i></span>, <span class="texhtml">log <i>x</i></span>, <span class="texhtml">lg <i>x</i></span>,<sup id="cite_ref-18" class="reference"><a tag="#cite_note-18"></a></sup> <span class="texhtml">log<sub>2</sub> <i>x</i></span>
</td>
<td><a tag="Computer_science" title="Computer science">computer science</a>, <a tag="Information_theory" title="Information theory">information theory</a>, <a tag="Bioinformatics" title="Bioinformatics">bioinformatics</a>, <a tag="Music_theory" title="Music theory">music theory</a>, <a tag="Photography" title="Photography">photography</a>
</td></tr>
<tr>
<th scope="row"><span class="texhtml mvar" style="font-style:italic;">e (2.718)</span>
</th>
<td><a tag="Natural_logarithm" title="Natural logarithm">natural logarithm</a>
</td>
<td><span class="texhtml">ln <i>x</i></span><sup id="cite_ref-adaa_22-0" class="reference"><a tag="#cite_note-adaa-22"></a></sup>
</td>
<td><span class="texhtml">log <span class="texhtml mvar" style="font-style:italic;">x</span></span><br>(in mathematics <sup id="cite_ref-:0_1-3" class="reference"><a tag="#cite_note-:0-1"></a></sup><sup id="cite_ref-23" class="reference"><a tag="#cite_note-23"></a></sup> and many <a tag="Programming_language" title="Programming language">programming languages</a><sup id="cite_ref-24" class="reference"><a tag="#cite_note-24"></a></sup>), <span class="texhtml">log<sub><i>e</i></sub> <i>x</i></span>
</td>
<td>mathematics, physics, chemistry,<br><a tag="Statistics" title="Statistics">statistics</a>, <a tag="Economics" title="Economics">economics</a>, information theory, and engineering
</td></tr>
<tr>
<th scope="row">10
</th>
<td><a tag="Common_logarithm" title="Common logarithm">common logarithm</a>
</td>
<td><span class="texhtml">lg <i>x</i></span>
</td>
<td><span class="texhtml">log <i>x</i></span>, <span class="texhtml">log<sub>10</sub> <i>x</i></span><br>(in engineering, biology, astronomy)
</td>
<td>various <a tag="Engineering" title="Engineering">engineering</a> fields (see <a tag="Decibel" title="Decibel">decibel</a> and see below), <br>logarithm <a tag="Mathematical_table" title="Mathematical table">tables</a>, handheld <a tag="Scientific_calculator" title="Scientific calculator">calculators</a>, <a tag="Spectroscopy" title="Spectroscopy">spectroscopy</a>
</td></tr>
<tr>
<th scope="row"><span class="texhtml mvar" style="font-style:italic;">b</span>
</th>
<td>logarithm to base <span class="texhtml mvar" style="font-style:italic;">b</span>
</td>
<td><span class="texhtml">log<sub><i>b</i></sub> <i>x</i></span>
</td>
<td>
</td>
<td>mathematics
</td></tr></tbody></table>


log 2 (8) = 3
log (8) = 3

2^3 = 8
{\displaystyle b^{y}=x}
{\displaystyle b={\sqrt[{y}]{x}}}
{\displaystyle y=\log _{b}x}

---------------------------------------
Asymptotic Analysis 
---------------------------------------

Search example  
     Linear search (Order of growth is linear)
     or 
     Binary Search  (order of growth is logarithmic)

     

Running Time
------------------
> Depends on Input (E.g.:- already sorted or not)
> Depends on Input Size (5 elements vs 5 * 10^5)
  > Parameterized input
> Want upper bound

Different kind of analysis
----------------------------
Worst case (Important)
     T(n) = Maximum time on any input of size n

Average case
     T(n) = expected time over all inputs of size n
          (Need assumption of statistics distribution - probability) 

Best case (bogus | useless) 
     Given any input you can pick best but it will be a cheating :)
    

Insertion sort
   Worst case >> Depends on computer strength 
                   > Relative speed (on same machine)
                   > Absolute speed (on different machines)

So it's getting confusing therefore BIG IDEA of ASYMPTOTIC ANALYSIS is pioneer in the industry and adopted by big companies 

1. Ignore machine dependents constants

2. Look at growth of T(n) -> n to infinite 

ASYMPTOTIC NOTATION
0 NOTATION 
   -> Drop lower terms
   -> Ignore leading constants

Example:- 5x^3 + 60x^2 - 8x - 5070

0(x^3) ---> As n->infinity, 0(x^2) algorithm always beats 0(x^2) algorithm  



INSERTION SORT ANALYSIS

     WORST CASE
          INPUT REVERSE SORTED
          T(n)= Summation (2->n) 0(j)=0(n^2) arithmetic series 
 
     Is insertion sort fast? Yes for small input but not for large input


MERGE SORT   A[1....n]
     1) if n=1 done
     2) Recursive sort
        A[1....n/2] and 
        A[[n/2]+1 ..... n]
     3) Merge two sorted lists

https://en.wikipedia.org/wiki/Merge_sort#/media/File:Merge_sort_algorithm_diagram.svg

30 22
18 20
05 09
01 04

Take root/smallest of one and compare with other list's root and put in the output list.
Take remaining smallest and check for the next list and move to output list if smaller


OUTPUT: 01 04 05 09 18 20 22 30

TIME = 0(n) linear time of total n elements for merge/output

recurrence 
------------
n=1 then 0(1)
     T(n) = 0(1)  
n>1 
     2T(n/2) sloppy way of expressing but fine because 2 lists to sort 
     0(n) for the merge and output 

     T(n) = 2t(n/2) + 0(n)

Recursion tree 
--------------
T(n) = 2T(n/2) + cn (c>0)

Height -> logn
Leaves -> n
each level of tree cn 
Total
   T(n) = (cn)logn + 0(n)
        = 0(nlongn)



Thanks to https://www.youtube.com/watch?v=JPyuH4qXLZ0

     Links:- https://www.chrislaux.com/quicksort.html
