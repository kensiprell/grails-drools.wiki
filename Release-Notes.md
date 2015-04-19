Version 1.0.1, 19 April 2015

* Fix [issue #3](https://github.com/kensiprell/grails-drools/issues/3)

Version 1.0.0, 3 April 2015

* [Breaking Changes](https://github.com/kensiprell/grails-drools#breaking-changes):
    * Rule files and subdirectories must be located under src/resources/
    * drlFileLocation must be a single directory name and not a path
    * Load rule files on classpath using ‘/‘ instead of ‘.'
    * Rule files must have a "drl" or "rule” suffix

* No longer linked to [Burt Beckwith's fork](https://github.com/burtbeckwith/grails-drools) in order to use local [issues](https://github.com/kensiprell/grails-drools/issues) and pull requests

* Update Drools to 6.2.0.Final

* Fix issue where KieSession beans cannot access their KieBase rule packages

* kiePostProcessor bean now created in plugin's doWithSpring closure instead of from grails-app/conf/drools-context.xml

* Built with Grails 2.4.5

Version 0.9.3, 6 February 2015

* Fix [GPDROOLS-6](https://jira.grails.org/browse/GPDROOLS-6)

Version 0.9.2, 27 January 2015

* Change issue management URL

Version 0.9.1, 27 January 2015

* Initial release
