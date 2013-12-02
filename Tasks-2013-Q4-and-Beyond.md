0. Some tasks are tracked in JIRA https://issues.jboss.org/browse/JBERET

1. jdbc job repository impl, work in progress, should replace the current in-memory job repository as the default job repository.

2. add custom CLI operations to WildFly batch to query job repository, such as list-batch-jobs, list-batch-job-instances, list-batch-job-executions, list-batch-step-executions, etc

3. impl the above basic batch job query in WildFly admin console

4. support clustering in batch job executions

5. impl WildFly-specific mechanism for submitting a job xml administratively.  For instance, deposit job xml files to a known server directory, which will be picked up by batch runtime.  Or add a CLI command to provide job xml (not submit the job).  Or do the same in WildFly admin console.

6. look into  built-in ItemReader and ItemWriter classes in spring batch (the version that implements JSR 352), and see if they can be reused with jberet.  Or do we need to create our own built-in ItemReader and ItemWriter classes like JdbcItemReader, JdbcItemWriter, FlatFileItemReader, FlatFileItemWriter, SpreadSheetItemReader, SpreadSheetItemWriter, etc

7. work with jdf team on quick start app demonstrating batch features in WildFly

8. work with docs team on admin guide and dev guid concerning batch features

9. support OSGi? Anything else needed other than making jberet-* jars OSGi bundles?

10. impl any new features and clarifications mandated in batch spec 1.0 maitenance release. 
