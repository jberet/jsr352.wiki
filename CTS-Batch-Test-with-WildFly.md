## How to debug cts batch tests in WildFly
### Enable debug in $JBOSS_HOME/standalone.conf by uncommenting the following line and changing suspend to yes:
<pre>
# Sample JPDA settings for remote socket debugging
JAVA_OPTS="$JAVA_OPTS -agentlib:jdwp=transport=dt_socket,address=8787,server=y,suspend=y"
</pre>

### start WildFly:
<pre>
cd $JBOSS_HOME/bin
./standalone.sh
</pre>

### attach debugger to address 8787 in IDE

### set breakpoints in cts test classes

### run individual test that you want to debug, e.g.,:
<pre>
cd /Users/cfang/dev/jboss-tck/tck7/trunk/src/com/ibm/jbatch/tck/tests/jslxml
ant runclient -Dtest=testInvokeJobWithOnePartitionedStepExitStatus_from_web -Dtest.client=ParallExecutionTests.java
</pre>
-Dtest.client sysprop tells cts harness in which test class to find the test method.  The default value is Client.java.  Since this test directory uses non-default test class names, so you need to specify -Dtest.client sysprop.