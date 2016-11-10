**TABLE OF CONTENTS**
* [1. About this Document](#about)
* [2. Libraries](#libraries)
* [3. Manual Review](#manrev)
 * [3a.   Source](#source)
 * [3b.   Documentation](#docs)
 * [3c.   Data](#data)
* [4. Automated Review](#autorev)
* [5. Copyright Holders](#copyhold)
* [6. Further Issues](#further-issues)

# <a name="about"></a>1. About this Document

This is the PyWPS code provenance review, covering issues raised for each module
in PyWPS, during the OSGeo Incubation process. The goal here is to check the file headers (fill them in if
needed) and confirm that the information is correct.  The associated ticket is [#130](../issues/130).

# <a name="libraries"></a>2. Libraries

|Library|Licence|Compatible?|Included in core?|Issue(s)?|Ok?|Comments |
|---|---|---|---|---|---|---|
|GDAL 1.10.1|MIT|yes|no||||
|lxml 3.5.0|BSD|yes|no||||

# <a name="manrev"></a>3. Manual Review

## Overview

This review is based on the PyWPS stable branch ([pywps-3.2](https://github.com/geopython/pywps/tree/pywps-3.2)).  While PyWPS 4 is near final, we choose review the stable code.

A typical PyWPS header can be found in https://github.com/geopython/pywps/blob/master/setup.py#L1-L5.

In October 2016, a license header sweep was implemented for both [master](https://github.com/geopython/pywps/pull/193) and [pywps-3.2](https://github.com/geopython/pywps/pull/192) branches.

## <a name="source"></a>3a. Source Code

|File|Licence|Copyright Holder|Licenced?|Issue(s)?|Ok?|Comments|
|---|---|---|---|---|---|---|
|[tests/Templates/1_0_0/inc/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/Templates/1_0_0/inc/__init__.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/Templates/1_0_0/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/Templates/1_0_0/__init__.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/Templates/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/Templates/__init__.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/exceptions.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/exceptions.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/envvars_tests.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/envvars_tests.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/parser.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/parser.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/exception.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/exception.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/perform_requests.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/perform_requests.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/process_inits.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/process_inits.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/processes/returner.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/processes/returner.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/processes/tests.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/processes/tests.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/processes/buffer.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/processes/buffer.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/processes/moreInOne.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/processes/moreInOne.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/processes/dummyprocess.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/processes/dummyprocess.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/processes/ultimatequestionprocess.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/processes/ultimatequestionprocess.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/processes/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/processes/__init__.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/processes/moreInstancesInOne.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/processes/moreInstancesInOne.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/soap_tests.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/soap_tests.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/schema_validation.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/schema_validation.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[tests/benchmark.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/benchmark.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[setup.py](https://github.com/geopython/pywps/blob/pywps-3.2/setup.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Exceptions.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Exceptions.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Grass.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Grass.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Template.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Template.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Ftp.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Ftp.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Templates/1_0_0/inc/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Templates/1_0_0/inc/__init__.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Templates/1_0_0/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Templates/1_0_0/__init__.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Templates/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Templates/__init__.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Wps/GetCapabilities.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Wps/GetCapabilities.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Wps/Wsdl.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Wps/Wsdl.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Wps/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Wps/__init__.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Wps/Execute/UMN.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Wps/Execute/UMN.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Wps/Execute/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Wps/Execute/__init__.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Wps/DescribeProcess.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Wps/DescribeProcess.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Parser/GetCapabilities.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Parser/GetCapabilities.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Parser/Execute.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Parser/Execute.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Parser/Get.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Parser/Get.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Parser/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Parser/__init__.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Parser/Post.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Parser/Post.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Parser/DescribeProcess.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Parser/DescribeProcess.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/processes/tests.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/processes/tests.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/processes/moreInOne.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/processes/moreInOne.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/processes/dummyprocess.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/processes/dummyprocess.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/processes/ultimatequestionprocess.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/processes/ultimatequestionprocess.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/processes/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/processes/__init__.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/processes/moreInstancesInOne.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/processes/moreInstancesInOne.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/XSLT/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/XSLT/__init__.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/config.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/config.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/__init__.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/response.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/response.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Process/Process.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Process/Process.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Process/InAndOutputs.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Process/InAndOutputs.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Process/Lang.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Process/Lang.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Process/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Process/__init__.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[pywps/Soap.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Soap.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[doc/source/conf.py](https://github.com/geopython/pywps/blob/pywps-3.2/doc/source/conf.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[wps.py](https://github.com/geopython/pywps/blob/pywps-3.2/wps.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[webservices/tomcat/PywpsServlet.py](https://github.com/geopython/pywps/blob/pywps-3.2/webservices/tomcat/PywpsServlet.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[webservices/wsgi/wsgiwps.py](https://github.com/geopython/pywps/blob/pywps-3.2/webservices/wsgi/wsgiwps.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[webservices/mod_python/wps.py](https://github.com/geopython/pywps/blob/pywps-3.2/webservices/mod_python/wps.py)|GNU/GPL 2.0|OSGeo|yes|no|yes||
|[webservices/cgi/pywps.cgi](https://github.com/geopython/pywps/blob/pywps-3.2/webservices/cgi/pywps.cgi)|GNU/GPL 2.0|OSGeo|yes|no|yes||

## <a name="docs"></a>3b. Documentation

Documentation is expected to be under a license such as Creative Commons by Attribution:

- Docs are in https://github.com/geopython/pywps/blob/pywps-3.2/docs
- licensed under a Creative Commons Attribution 4.0 International License: https://github.com/geopython/pywps/blob/pywps-3.2/docs/conf.py#L49

## <a name="data"></a>3c. Data

No data is included as part of the source code.

# <a name="autorev"></a>4. Automated Review

The manual review should be backed up with an automated QA check.

**Searches Used**
```bash
# find all code files
find . -type f -name "*.py"
# find all code files that do not have copyright assigned
find . -name "*.py" | xargs egrep -L -i -H '(.+)Copyright \(c\) '
# find all code files with potential code snippets lifted from elsewhere
find . -type f -name "*.py" | xargs egrep "\#.*http"
```

# <a name="copyhold"></a>5. Copyright Holders / Committers

This is a list compiled through the Provenance Review, of all copyright holders listed in the source files.
This list is of essentially everyone who would need to agree to relicense the project.

A list of contributors can be found in [#124](../issues/124).

# <a name="further-issues"></a>6. Further Issues
*List or reference a list of any outstanding issues not already listed above. Typically link to issues in project's issue tracker.*
