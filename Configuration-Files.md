Scripts are designed to be called with a single argument, the path to a configuration file.  

A [configuration file](config/dada2_example.yml) is a text file that is specially formatted to be machine readable. While there are a variety of formats to chose among, we have chosen [yaml](https://learnxinyminutes.com/docs/yaml) as our preferred format.  

#### Required elements

Required elements include a version id (please - no spaces!), and email address, and input and output path descriptions.  Obviously you will want to tailor these for your processing run.  
```
version: dada2_example
email: "workerbee@beehive.org"
input_path: "/home/btupper/edna/data/examples/dada2/MiSeq_SOP"
output_path: "/home/btupper/edna/data/examples/dada2/MiSeq_SOP_results"
```

A useful habit is to name the configuration file with the name of the version run, in this case name it `dada2_example.yaml`.  If you are stumped about a the best version naming system, try starting with something like `v00.000`, `v00.001`, `v00.002`, ...  It looks boring and mundane, but this approach allows you up to 100 major versions `v00-v99`, each with `000-999` minor versions.  You can also replace the major version with something project or customer minded, like `Penobscot_2019.000` or `Jones2020.000`.  Whatever helps you stay organized.

Of course, you can adapt to fit your own needs but try to be systematic from the get go. 

#### Global elements

Global elements define attributes that are defined for the entire R session.  

```
verbose: info
multithread: auto
```

`verbose` is used by the messaging/logging system.  Leaving it at `info` is probably the best choice unless you are debugging.  Options include 'trace', 'debug', 'info' (default), 'warn', 'error', and 'fatal'.

`multithread` can be either a number of cpus (cores), the word 'auto' or a boolean 'true' or 'false'.   If you are running you process in a PBS queue then your best choice is 'auto', in which case the software will select the correct number for you. (Tech note, the software will grab the environmental value of `$NCPUS`.) If you are **not** operating within a PBS queue then you should set this to the correct number, such as 4, 28 or whatever you want to allocate.  If you are 