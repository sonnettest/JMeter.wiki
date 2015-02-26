### HTTP Cookie Manager 
 add to each Thread Group in your test plan to ensure that each thread gets its own cookies, but shared across all HTTP Request objects.

### HTTP Header Manager
 lets you customize what information JMeter sends in the HTTP request header.  The HTTP Header Manager, like the HTTP Cookie Manager, should probably be added at the Thread Group level, unless for some reason you wish to specify different headers for the different HTTP Request objects in your test.

### Handling User Sessions With URL Rewriting – 
[Handling user sessions]

### Reducing resource requirements
* Use non-GUI mode: jmeter -n -t test.jmx -l test.jtl
* Use as few Listeners as possible; if using the -l flag as above they can all be deleted or disabled.
* Don't use "View Results Tree" or "View Results in Table" listeners during the load test, use them only during scripting phase to debug your scripts.
* Rather than using lots of similar samplers, use the same sampler in a loop, and use variables (CSV Data Set) to vary the sample. [The Include Controller does not help here, as it adds all the test elements in the file to the test plan.]
* Don't use functional mode
* Use CSV output rather than XML
* Only save the data that you need
* Use as few Assertions as possible
* Use the most performing scripting language (see JSR223 section)
* If your test needs large amounts of data - particularly if it needs to be randomized - create the test data in a file that can be read with CSV Dataset. This avoids wasting resources at run-time.

### Constant Throughput Timer
This timer introduces variable pauses, calculated to keep the total throughput (in terms of samples per minute) as close as possible to a give figure. Of course the throughput will be lower if the server is not capable of handling it, or if other timers or time-consuming test elements prevent it.
N.B. although the Timer is called the Constant Throughput timer, the throughput value does not need to be constant. It can be defined in terms of a variable or function call, and the value can be changed during a test. The value can be changed in various ways:
* using a counter variable
* using a JavaScript or BeanShell function to provide a changing value
* using the remote BeanShell server to change a JMeter property

