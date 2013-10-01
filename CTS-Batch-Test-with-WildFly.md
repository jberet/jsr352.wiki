### How to debug cts batch tests in WildFly
1. The general guide for running tck7 (cts7) with WildFly: https://community.jboss.org/wiki/TCK7Guide

2. start WildFly in debug mode on port (e.g., 8787, the default one in standalone.conf):
<pre>
cd $JBOSS_HOME/bin
./standalone.sh --debug 8787
</pre>

3. attach debugger to address 8787 in IDE

4. set breakpoints in cts test classes, appserver classes, or library classes.  CTS batch tests are vehicle tests, which means test code is packaged, deployed and executed in appserver.  So breakpoints in test code will show up in WildFly debug sessions. Batch tests run in 2 vehicles: ejb vehicle, and web vehicle (servlet vehicle + jsp vehicle)

5. run individual test that you want to debug, e.g.,:
<pre>
cd /Users/cfang/dev/jboss-tck/tck7/trunk/src/com/ibm/jbatch/tck/tests/jslxml
ant runclient -Dtest=testInvokeJobWithOnePartitionedStepExitStatus_from_web -Dtest.client=ParallExecutionTests.java
</pre>
-Dtest.client sysprop tells cts harness in which test class to find the test method.  The default value is Client.java.  Since this test directory uses non-default test class names, so you need to specify -Dtest.client sysprop.

6. optionally, to undeploy any test apps that may be left deployed on WildFly server after terminating the test run with Ctrl-C:
<pre>
(in current test directory)
ant undeploy
</pre>