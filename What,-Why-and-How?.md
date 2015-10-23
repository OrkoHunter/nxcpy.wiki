## What is this?

As of this day, `nxcpy` is nothing but a motivation and encouragement to create something fun and awesome. Technically, it begins where I finished my [Google Summer of Code 2015 project](https://github.com/networkx/networkx/wiki/GSoC-2015-Application-Himanshu-Mishra-:-Add-On-System-for-Networkx) and right where it got challenging enough to stop, take a break and begin again.

#### Bit of History
[NetworkX](https://github.com/networkx/networkx) is a Python Library or rather, "pure" python library for Graph Theory and Complex Networks. It is widely used for education and learning purpose as well as it has a large, very large code base for algorithms. And most importantly, it is loved because Python is easy for prototyping and usage. But at some level, we do meet our limitations. Speed is not what we are always looking for, but we don't like setting boundaries either. After the completion of [networkx-metis](https://github.com/networkx/networkx-metis), as we moved on to [networkx-lemon](https://github.com/networkx/networkx-lemon), things got trickier. Wrapping up a fully independent and functional [C++ library](http://lemon.cs.elte.hu/trac/lemon) was not easy but challenging at good level. The project completed there and the repository of networkx-lemon is still there, just ready to receive contributions.

`nxcpy` is on some level a python library which links NetworkX with its underlying code written in C using Cython. So, the goal is to provide APIs which can replace NetworkX functions with exact same result with better speed (sometimes terrific).

## ..okay, but why?

Because speed is the only thing that matters? Probably no. It's about speed but it's also about efficient memory management and support for keep using Python and make full use of its flexibility with C, C++ and FORTRAN code. But why re-writing the algorithms and not use already written ones? This is because none of them is written *for* NetworkX. They are all independent ones. Let's write something especially for NetworkX !