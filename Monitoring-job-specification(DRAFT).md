# What is this?
Monitoring jobs are the center of Scookum system.
Knowing how monitoring jobs are expressed is most important to understand what kind of system the Scookum is.

The status of this document is DRAFT, so this may vary frequently.

# Overview
Scookum jobs are expressed in two kind of text files, 

1. Node module scripts written in JavaScript.
2. Job definition written in Yaml.

and directory, which is,

1. Node module directory, means the directory which contains valid 'package.json' file.

The Scookum system reads such jobs like above, then execute them by attaching "Execution context" which holds the information about target system  .

Additionally, jobs can be bundled in "Job group" form.

Whichever forms the jobs written in, job definition have to have defined several "Job definition keys", such as "target", "query"(optional), "command"(optional), and so on.

For example, a job is written in Yaml like,

````
query: |
  select * information_schema.CLIENT_STATISTICS                                                                   

target: MARIADB
filter: 
  client: client
  CPU_TIME: CPU_TIME
````

# Job definition keys

| key | description |
|---|---|---|
| target | |
| file | |
| command | |
| query | |
| filter | |
| abstract | |

