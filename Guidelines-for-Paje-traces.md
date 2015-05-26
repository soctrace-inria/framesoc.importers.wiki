This document provides some guidelines for importing Paje traces into Framesoc. 

# Paje format guidelines 

- Paje traces must respect the Paje trace format, as defined here: 
http://paje.sourceforge.net/download/publication/lang-paje.pdf 

- Trace events must be sorted in time. 
  - If for some trace it is necessary to do some post-processing to 
    get this sorting (e.g., StarPU traces), such post-processing must 
    be done **before** trying to import the trace. 

- The event fields (e.g., the string corresponding to a container 
  name or a state type) must **not** contain commas. 

- It must be possible to run `pj_validate` and `pj_dump` tools on the 
  trace without any error. 
  - Both `pj_validate` and `pj_dump` tools are available within **pajeng** 
    (https://github.com/schnorr/pajeng). 

# Importing Paje traces into Framesoc 
 
Framesoc provides a Paje Importer (**only for Linux**) to import Paje traces into the analysis framework.  Currently, this importer internally uses the `pj_dump` tool provided with Framesoc. We provide both 64 and 32 bits binaries of `pj_dump` for Linux. Frameoc will automatically use the correct version depending on the architecture it runs on. 
If you want to use your own compiled `pj_dump` (e.g., for Windows), please write your executable path in the configuration file

`<eclipse_dir>/configuration/fr.inria.soctrace.tools.importer.paje/pj_dump.path`

where `<eclipse_dir>` is your eclipse installation directory. 

Framesoc also provides a Paje Dump Importer (**multi-platform**). This importer does **not** 
take as input a Paje trace. It takes as input a trace produced
dumping a Paje trace with the `pj_dump` tool. 

If the Framesoc Paje Importer fails, please verify that **all** the
conditions listed in the [format guidelines](https://github.com/soctrace-inria/framesoc.importers/wiki/Guidelines-for-Paje-traces#paje-format-guidelines) section are met. If this is
the case, this probably means that there is a problem with `pj_dump` or
with the Framesoc Paje Importer.

# The preferred way to import Paje traces into Framesoc

Considering all we said above, the preferred way to import a Paje
trace into Framesoc is:

1. Dump the Paje trace using the `pj_dump` tool. 

```
pj_dump -n paje.trace > dump_trace.csv 
```

2. Verify that the dump was successful (i.e. give a look at the dumped
   trace). This allows you to verify that the original Paje trace was
   correct.

3. Import the trace into Framesoc using the Paje Dump Importer.

# TL;DR
To import a Paje trace into Framesoc, dump the trace using `pj_dump`, then use the Paje Dump Importer. 