# Location
Bonn , Germany, FOSSGIS

# Date
2018-03-18 - 2016-03-25 

# Attending

* @mcpingu
* @tomkralidis
* @jorgejesus
* @ldesousa

# Things discussed

* Process deployment in production
  * Auto loading of process would be much useful to avoid restarting a running service.
  * Carlsten will write up an issue describing a method to address this.

* OSGeo-Live
  * Tom reviews the issues 
  * Luís volunteered to do it in the following days

* OSGeo incubation
  * Tom will write documentation proposing the graduation of the project. 
  * We are still needing developer documentation (explain main classes, main modules, etc)

* WPS 2.0 and ReST
  * ReST API for WPS 2.0 could be ready soon.
  * Strategically it makes more sense to tackle the ReST API right away.

* OGC reference implementation
  * need to apply
  * pass the CITE tests
  * run CITE tests against demo instance 

* Repository management
  * At this time it is not clear we profit from having both the `master` and `develop` branches - proposal sent to the PSC to merge the two branches.
  * Major and minor releases will continue to be marked as tags. Releases branches will be created *ad hoc* to incorporate bug fixes, but only when needed.

# Things done

* Reviewed issue backlog - down from over 40 to 23 open issues.
* Re-hashed issues for a short term release of version 4.2.0.
* More complex issues were pushed back to version 4.4.0.
* [Code of conduct](https://github.com/geopython/pywps/blob/develop/CODE_OF_CONDUCT.md) added to the repository.
* New release policy voted and implemented:
  * `develop` merged into `master`, with `master` now the main, and only, development branch;
  * new releases still to be marked simply with tags;
  * if back-ports are required, a new branch is created from the respective release.
* [PyWPS proposed for graduation](http://osgeo-org.1560.x6.nabble.com/recommend-PyWPS-for-graduation-td5359073.html)
* Carsten Ehbrecht proposed as new PSC member 

# Ideas to follow up

* [Docker extension](https://lists.osgeo.org/pipermail/pywps-dev/2018-March/001213.html) in development by Adam Laza
* [GSoC proposal by Jan Pisl](https://docs.google.com/document/d/1PBlUGHpL5VA6I5RmGolwnLKwTILGht_FxfmwFSehPGg/edit)

# Fotos

![Alt text](https://pbs.twimg.com/media/DY5YAqGXkAAll0R.jpg:large)




