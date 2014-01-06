This builds for me (with plenty of warnings!) with Gnu Make on OpenBSD 5.3 i386. It runs fine talking to a serial tower on /dev/cua00

The current OpenBSD compiler does not have C++11 support, so the (default) gnu++98 standard setting to g++ is used.

##Necessary packages

* gmake

##ToDos
* Quiet those warnings with -Wall
* Maybe use safer [strlcpy/strlcat](http://www.gratisoft.us/todd/papers/strlcpy.html) functions?