This one has been commented due to compilation problems. I feel it will crash in the near future
- uid_t uid
- defined in #include <sys/types.h>		/* for uid_t definition */
- I do not know how to import this in cython

The same with this
- ctypedef sbcast_cred sbcast_cred_t
- the CRED is defined as an abstract type (¿?)

Bool was crashing, so I have replaced them with uint32_t . We'll see

