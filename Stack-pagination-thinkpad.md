page = 4
size = 3
skip??
page 1 = 3, page 2 = 3, page 3 = 3 => 9
page * size - size
page = 1, size = 3
skip = 1*3-3 = 0
page = 2, size = 3
skip = 2*3-3 = 3

count = 90
total = count / size = 90/3=30
low = 1
high = 30

/*
  page is 6,
  lastpage is 11,
  bound is 5
  prev, 1, ..., 4,5,6,7,8, ..., 11, next
  we need bound page counter to be 4
*/


1, 2, 3, 4, 5, ..., 100, next (active 1)
prev, 1, 2, 3, 4, 5, ..., 100, next (active 2 - 4)
prev, 1, ..., 3, 4, 5, 6, 7, ..., 100, next (active 5)
prev, 1, ..., 4, 5, 6, 7, 8, ..., 100, next (active 6)
prev, 1, ..., 96, 97, 98, 99, 100, next (active 99)
prev, 1, ..., 96, 97, 98, 99, 100 (active 100)

1, ..., 5, 6, 7, 8, 9, next


condition 1
boundpages, after last bound, lastpage

condition 2
firstpage, boundpages, after last bound, lastpage

condition 3
firstpage, boundpages, lastpage

condition 4
firstpage, before first bound, boundpages, lastpage

condition 5
firstpage, before first bound, boundpages

So, we should have the followings:
prev,
beforeFirstBound,
boundPages,
afterLastBound,
next

now, how to generate bound pages?
page 3

condition 1,
we may have 10 items, limit 3, so,
1, 2, 3, 4 => there's no before and after bound
so, total/limit less than bound (5), no need to before and after bounds
15/3 => 5 > bound 5 + 1

Now, how to generate boundpages?
if page is less than bound
boundpage = [1,2,3,4,5]
i = 1
if page is greater than lastpage - bound
boundpage = [lastpage-4,lastpage-3,lastpage-2,lastpage-1,lastpage]
i = lastpage - 5 +1
if page is greter than or equal to bound and page is less than lastpage - bound
i = page - ((bound - 1)/2)

what if shortage of items?
total/limit, 10/3 = 4 is less than bound,
so, only generate upto 4
boundpage counter = 1
fill upto Math.ceil(total/limit)

page 3
afterLastBound =?
page <= lastPage - (bound - 1)
3 <= 9 - 4
3 <= 5 => true
1, 2, 3, 4, 5, ..., 9

now, suppose, page is 5
5 <= 4 => false
so,
1, ..., 3,4,5,6,7,..., 9 but how??
lastpage = 9,
page = 5,
nextpage = 5+2
so, nextpage < lastpage - 1 // this will be correct

Logic behind this pagination:
1 will always show
100 will always show
first ... if active page is greater than 4
last ... if active page is lesser than 100 - 5 = 95

low: 1,
high: 100,
bound: 5,
page: current page or say active page
pageSize: limit of items listing
boundPages: [3,4,5,6,7]

how to get high?
let's say total items 100
pageSize = 5
then high = total / pageSize


We will only store page, pageSize in redux state and avoid storing other variables because these only could be changed from ui user. Other values will be set statically in program.

How to render bound pages?
is page (current page) lesser than bound?
-> render [1,2,3,4,5] ...
is page greater than bound and page last page (100) - bound (5) + 1?
-> render ... [96, 97, 98, 99, 100]
else render
-> ... [page-, page-, page, page+, page+] ...

boundPages = []
page = 10


page = 10, firstBound = page - 2, lastBound = page + 2
why? we have bound = 5, 1+2+2 = 5
so, how will we decide for 2?
5/2 = 2.5
what if 10
10/2 = 5 prev 5, next 5 will be 11 not correct
so, bound - 1 / 2 will be correct
4 / 2

what if 10
10 - 1 / 2
4.5

So, 2 will available by using bound - 1 / 2 forumula.

So, we can use this formula:
Array(5).fill().map((n,i)=>i+starging from number)

let's suppose,
page = 7
firstBound = page - (bound - 1 / 2) = 5
So, [...Array(5).fill().map((n,i) => i + firstBound)] 
or, use:
Array.from({length: N}, (v, k) => k+firstBound); 
will generate [5, 6, 7, 8, 9]
This condition is matched only with:
is page greater than bound and page last page (100) - bound (5) + 1?