* In Java Platform Module System, Module M reads module N in the following cases:
     1. M requires N
     2. M requires a module that transitively requires N
     3. N is M or java.base

