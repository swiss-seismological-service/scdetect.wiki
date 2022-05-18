As `scdetect-cc` is a *standard* SeisComP extension module a list of available
commandline options can be obtained with

```bash
scdetect-cc -h
```

### **Generic**

  **--config-file arg**    

   Use alternative configuration file

  **--plugins arg**                         
  
   Load given plugins

  **--auto-shutdown arg (=0)**              

   Enables automatic application shutdown triggered by a status message.

  **--shutdown-master-username arg** 

   Triggers shutdown if the user name of the received messages match.

  **--shutdown-master-username arg**        

   Triggers shutdown if the user name of the received messages match.

  **-h [ --help ]**     

   Produce help message.

  **-V [ --version ]**                      
   
   Show version information.

  **--print-config-vars**                   

   Print all available configuration variables and exit.

  **--validate-schema-params**              

   Validates the applications description xml and exit.

  **--dump-settings**                       

   Dump the bound settings and exit.

  **-D [ --daemon ]**                       

   Run as daemon.


### **Verbosity**

 **-q,  [ --quiet ] arg**      
             
   Quiet mode: no logging output

  **--verbosity arg**   
                    
   Verbosity level [0..4]

  **--print-context arg**                   
   
   Print source file and line number

  **--print-component arg**                 

   Print the log component (default: file:1, stdout:0)
 
 **--component arg**                       

Limits the logging to a certain component. This option can be given more than once 

  **--console arg**                        

 Send log output to stdout

  **--debug**                               

debug mode: --verbosity=4 --console=1  --trace                              

trace mode: --verbosity=4 --console=1 --print-component=1 --print-context=1


  **--log-file arg**                      

   Use alternative log file

  **--log-utc arg**                         

   Use UTC instead of local timezone

  **-s [ --syslog ]**                      

   Use syslog

  **-l [ --lockfile ] arg**                
   
   Path to lock file

  **-v [ --v ]**                            

   Increase verbosity level (may be repeated, eg. -vv).

### **Database**

  **--db-driver-list**                      

   List all supported database drivers.

  **-d [ --database ] arg**                 

   The database connection string, format: service://user:pwd@host/database.

  **--inventory-db arg**                   

   Load the inventory from the given database or file, format: [service://]location.

  **--config-db arg**                       

   Load the configuration from the given database or file, format: [service://]location.

  **--config-module arg (=trunk)**          

   The configmodule to use.

  **--event-db arg**                        

   load events from the given database or file, format: [service://]location

### **Messaging**

  **-u [ --user ] arg (=scdetect-cc)**     

   Client name used when connecting to the messaging.

  **-H [ --host ] arg (=localhost/production)**

   Messaging URL (host[:port][/queue]).

  **-t [ --timeout ] arg (=3)**            

   Connection timeout in seconds.

  **-g [ --primary-group ] arg (=LOCATION)**                            

   The primary message group of the client.

  **-S [ --subscribe-group ] arg**          

   A group to subscribe to. This option can be given more than once.

  **--content-type arg (=binary)**          

   Sets the message content type (binary,json or xml).

  **--start-stop-msg arg (=0)**             

   Sets sending of a start- and a stop message.

### **Records**

  **--record-driver-list**                  

   List all supported record stream drivers.

  **-I [ --record-url ] arg**               

   The recordstream URL, format: [service://]location[#type]

  **--record-file arg**                     

   Specify a file as recordsource.

  **--record-type arg**                    

 Specify a type for the records being read.

  **--record-starttime arg** 
              
   defines a start time (YYYY-MM-DDTHH:MM:SS formatted) for requesting records from the configured archive recordstream; implicitly 
   enables reprocessing/playback mode

  **--record-endtime arg**                 

   defines an end time (YYYY-MM-DDTHH:MM:SS formatted) for requesting records from the configured archive recordstream; implicitly 
   enables reprocessing/playback mode

### **Mode**

  **--offline**                             

   offline mode, do not connect to the messaging system (implies --no-publish i.e. no objects are sent)

  **--no-publish**                        

   do not send any objects

  **--ep arg** 
                             
   same as --no-publish, but outputs all event parameters scml formatted; specifying the output path as '-' (a single dash) will force 
   the output to be redirected to stdout

  **--playback**                           

   Use playback mode that does not restrict the maximum allowed data latency

  **--templates-prepare**                   

   load template waveform data from the configured recordstream and save it in the module's caching directory, then exit

  **--templates-reload**         
           
   force reloading template waveform data and omit cached waveform data

  **--amplitudes-force arg**                

   enables/disables the calculation of amplitudes regardless of the configuration provided on detector configuration level granularity


  **--magnitudes-force arg** 

   enables/disables the calculation of magnitudes regardless of the configuration provided on detector configuration level granularity

### ****Monitor****

  **--monitor-throughput-info-threshold arg**

   object throughput threshold for logging messages with level INFO

  **--monitor-throughput-warning-threshold arg**

   object throughput threshold for logging messages with level WARNING

  **--monitor-throughput-log-interval arg** 

   log message interval in seconds for object throughput monitoring

### **Input**

  **--templates-json arg**
                                        
   path to a template configuration file (json-formatted)

  **--templates-family-json arg**           

   path to a template family configurationfile (json-formatted)


For a general more in-depth introduction on how to use SeisComP modules
including their particular configuration, please refer to
the [SeisComP documentation](https://www.seiscomp.de/doc/index.html).