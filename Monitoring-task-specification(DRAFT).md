## What is this?
The description of TASKDEF.

In general, the system monitoring task is divided into 4 parts.  

1. Retrieve statistics data from target object.
2. Store retrieved data into database system.
3. Display timeline chart from stored data.
4. Compare stored data with threshold value then alert if the stored value reached to the threshold.

In Scookum system, The Monitoring Task is used to define these things.  
So, knowing how The Monitoring Task are expressed is most important thing to understand what kind of system the Scookum is.  

The Scookum Task which is written in suitable syntax is called TASKDEF.  

The status of this document is DRAFT, so this may vary frequently.  

## Overview
TASKDEF can be formed in two kind of text files,   

1. Nodejs module scripts written in JavaScript.
2. Task definition written in Yaml.

and a file system directory, which is,  

1. Nodejs module directory, means the directory which contains valid 'package.json' file.

The Scookum system reads such TASKDEF in, then execute them by attaching "Execution context" which holds the information about target system.  

Additionally, TASKDEF can be bundled in "Task Group" form.  

Whichever forms the TASKDEF written in, the task definition have to have defined several "TASKDEF keys", such as "target", "query"(optional), "command"(optional), and so on.  
(The list of TASKDEF keys are showed in later part.)  

For example, a TASKDEF in Yaml would be looks alike,  

````
# test.job.yml
# get client statistics from MariaDB
#
query: |
  select * information_schema.CLIENT_STATISTICS                                                                   

target: MARIADB
filter: 
  client: client
  CPU_TIME: CPU_TIME
````

## TASKDEF keys
### General
| key | description |
|---|---|---|
| name | |
| target | |
| abstract | |
| resident | if true, task will be invoked once then stay resident, otherwise, the task will be invoked by scheduler. |

### Data Retrieval
| key | description |
|---|---|---|
| file | |
| command | |
| query | |
| filter | |
| syntax | |

### Storing
| key | description |
|---|---|---|


### Presentation of Data
| key | description |
|---|---|---|

### Alert system
| key | description |
|---|---|---|


## TASKDEF Samples

````
# monitors tcp packets and picks up the 'DHCP host name packet'
# 1. invoke tcpdump command
# 2. wait for output from tcpdump command, then parse it
#
resident: true
command: tcpdump -i {{NETWORKDEVICE}} -n port 67 and port 68 -v -l
syntax: 
  -
    dhcphost: 
      - dhcpmessageopts request_ip your_ip client_ether hostname
    dhcpmessageopts: DHCPMESSAGEHEAD ':' dhcpmessageopt_value '\n'
    reuqest_ip: REQUESTIPHEAD ':' request_ip_value '\n'
    your_ip: YOURIPHEAD ':' your_ip__value '\n'
    client_ether: CLIENTETHERHEAD ':' client_ether_value '\n'
    hostname: HOSTNAMEHEAD ':' hostname_value '\n'
    dhcpmessageopt_value: OPTLIST
    request_ip_value: IPVALUE
    your_ip_value: IPVALUE
    client_ether_value: ETHERVALUE
    hostname_value: HOSTNAMEVALUE
    
````

## Mix-in
Because there is no need to 1 - 1 tied cardinality relationship  between monitoring task parts,(for example, A "Data Retrieval" part may retrieves 3 monitoring item at once, then these items may trigger 3 different type of alerts) it thought to be convenient if the monitoring jobs can have "Mix-in" mechanism.  
For example, A job which defines a data retrieval like: 

#### vm_cpu.job.yml
````
# vm_cpu.job.yml
# Just for fetching statistics (vm stat) data.
# Invoke vmstat command and parse its output to send meaningful structure.
#
name: vm_cpu
resident: true
command: vmstat {{MONITORINTERVAL}}
syntax:
  - 
    vmstat:
      - HEADER1 HEADER2 data
      - vmstat data
      - vmstat header1 header2 data
    HEADER1: [ \t]*[A-Za-z].*\-'\n'
    HEADER2: [ \t]*[A-Za-z].*[A-Za-z]'\n'
    data: r b swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st '\n'
    IV: [0-9]+
    r: IV
    b: IV
    swpd: IV
    free: IV
    buff: IV
    cache: IV
    si: IV
    so: IV
    bi: IV
    bo: IV
    in: IV
    cs: IV
    us: IV
    sy: IV
    id: IV
    wa: IV
    st: IV

````

#### vm_cpu+vm_alert.job.yml
````
# vm_cpu+vm_alert.job.yml
# Behaves as mixin module for 'vm_cpu.job'
# Triggers alert if 'free' size get lower than the value defined in configurations(located at somewhere else).
name: vm_cpu+vm_alert
filter: 
  - free
alert: 
  - 
    cond: free < {{minFree}}
    to: mailtag1
    template: Free memory lower than threshold({{minFree}})
````

#### vm_cpu+cpu_alert.job.yml
````
# vm_cpu+cpu_alert.job.yml
# Behaves as mixin module for 'vm_cpu.job'
# Triggers alert if 'idle' value get lower than the value defined in configurations(located at somewhere else).
name: vm_cpu+cpu_alert
filter: 
  - us
  - sy
  - id
alert: 
  - 
    cond: id < {{minIdle}}
    to: mailtag1
    template: |+
      Subject: CPU alert from Scookum
      
      Idle time lower than threshold({{minIdle}})%

````
