# JBeret Roadmap 2018 - 2019

## Development Themes and Tasks

### Better Modular Development Experience

#### Repository Re-organization

Over the past few years, we've been actively developing project JBeret under a single [JBeret Repo](https://github.com/jberet/jsr352).  As we keep implementing new features and adding additional capabilities, it's becoming a bit unweildy to house all sub-modules under this unified repository structure.  Therefore, we're currently moving certain JBeret sub-modules out of the main JBeret repository and into their own github repository.  Of course, all repositories, whether existing one and new ones, will still be under [Project JBeret](https://github.com/jberet).  This change is planned for JBeret master branch (currently 1.4.0.Alpha-snapshot).

We believe this reorganization will make various JBeret-related modules more modular and more self-contained.  Project contributors will find it easier to manage the modules they will be working on with much quicker build time.  Each module will be able to evolve according to their own roadmap and release with its own cadence, instead of the single JBeret release train.

For more details, see [JBERET-382 Split the current single repo into several separate modules ](https://issues.jboss.org/browse/JBERET-382).

#### Upgrade of Opensource License

Eclipse released a new 2.0 version of EPL, and deprecated EPL-1.0 in August 2017.   We plan to upgrade all JBeret projects to have the new EPL-2.0 license.  For details, see [JBERET-435 Upgrade project license from EPL-1.0 to EPL-2.0](https://issues.jboss.org/browse/JBERET-435)

### Better Modular Runtime Support

### Improved Quality and Stability

### OpenShift Integration


## Release Timeline

* 2018 Q2 1.3.0.Final (released 2018-05-16)
* 2018 Q2 1.2.6.Final (released 2018-05-25)
* 2018 Q3 1.3.1.Final (planned 2018-07 to 2018-08)
* 2018 Q3 1.4.0.Alpha
* 2018 Q4 1.4.0.Beta1, 1.4.0.Beta2
* 2019 Q1 1.4.0.Final