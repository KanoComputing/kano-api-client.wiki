After trying out lots of different cutting strategies and the annoyance of them.
Here is my proposal for that fixes most of their problems.

I'm thinking the  caching strategy could be an object with this structure:

  * cache
    * path
      * event
        * seconds / true / false
  * sync
    * path
      * event
        * seconds / true / false

** "path" **
a dot(.) separated list of alphanumeric characters and anything that starts with that it an empty string signifies default
** "event" **
notWrittenToIn, notReadFromIn, login, logout, share, close

p.s. In the future as well as cache and sync I'd like to add decrypt and encrypt
