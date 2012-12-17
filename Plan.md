======
goals:
======
* spec compliant, portable batching implementation for Java SE and EE, and are also pluggable into other Java EE 7 compliant application servers.
    
* certain QoS features for EE environment (integration with admin console, cli for easy management of batch jobs)

major tasks:
============
* core requirements
    * configuration
        * annotation processing
              * xml parsing for job.xml and batch.xml, jaxb?
              * meta data merging
              * our product-specific configuration
                  * in EE, part of domain.xml/standalone.xml
                  * in SE, a separate xml file?
    * job execution
        * implement various batch context types
        * checkpoint
        * transaction integration
        * parallel
            * in EE, leverage JSR 236 (Concurrency Utils for EE).  What's our implementatioin?  JBoss Threads?
            * in SE, java.util.concurrent, or some JBoss concurrency library
        * basic reader, writers
            * xml, csv, excel, db
    * job management, monitoring
        * interface with DMR management model
        * job repository
            * various job repository impls, such as file, db, xml
            * application-scoped or global?
* EE extra features, EE integration layer
    * need a integration module in AS
    * integrate with
        * admin console (view and manage jobs)
        * cli (ditto)
        * deploy/undeploy, load/unload
        * management
        * security (who can access and modify job repository)
        * cluster support
            * remote chunk execution
            * remote concurrent step execution
            * how to distribute jobs across cluster
* extensions to hook up with external tools, 3rd party frameworks
    * Jenkins
    * Quartz 

work by other teams (need to coordinate):
=========================================
* tools update to support batch apps
* admin console
* CLI
* jboss-specs update (https://github.com/jboss/jboss-javaee-specs)
* quickstart
* EAP dev guide, admin guide
* QE, include in testing
* Arquillian update?
* PM, include in product requirements
* JIRA, BZ, add batch category