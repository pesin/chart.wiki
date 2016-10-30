#Basic knitting grammar
##Terminals:
* K - knit one
* P - purl one
* K{n}tog - n>1 - knit n together
* P{n}tog - n>1 - purl n together
* YO - yarn over
* SK - slip knitwise
* SP - slip purlwise
* MK - make knit
* MP - make purl
* Bind off K
* Bind off P
* Cast on

[1] proposes to reduce the number of terminals, but I'm looking for readability, and not necessary for reduced complexity.

*how to express cables?*

*also, crazy stuff like wrapover*

##Rules
- Row -> T* [Turn]
- Pattern -> [CastOn*] [Turn] Row*
- Pattern -> Pattern*

#References
1. [Josef Fruehwald, Prolegomena to a Grammar of Knitting](https://jofrhwld.github.io/papers/knitting.pdf)
