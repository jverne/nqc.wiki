This builds for me (with plenty of warnings!) with Gnu Make on OpenBSD 5.3 i386. It runs fine talking to a serial tower on /dev/cua00

Necessary packages:
-------------------
* gmake

ToDos
-----
* Quiet those warnings with -Wall
* C++11, if possible
* Maybe use safer [strlcpy/strlcat](http://www.gratisoft.us/todd/papers/strlcpy.html) functions?