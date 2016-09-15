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

|**Key**           | Definition |
|--------------------|------------|
| :grey_question:    | not checked yet |
| :question:         |check in progress |
| :question: :heavy_exclamation_mark: | check is stuck, header or license requires developer attention |
| :white_check_mark: :heavy_check_mark: | checked, all clear |
| :white_check_mark: :heavy_exclamation_mark: | checked, warning (missing information) |
| :white_check_mark: :bangbang: | checked, fix me! requires developer attention |

# <a name="manrev"></a>3. Manual Review

## Overview

This review is based on the PyWPS stable branch ([pywps-3.2](https://github.com/geopython/pywps/tree/pywps-3.2)).  While PyWPS 4 is near final, we choose review the stable code.

|**Key**           | Definition |
|--------------------|------------|
| :grey_question:    | not checked yet |
| :question:         |check in progress |
| :question: :heavy_exclamation_mark: | check is stuck, header or license requires developer attention |
| :white_check_mark: :heavy_check_mark: | checked, all clear |
| :white_check_mark: :heavy_exclamation_mark: | checked, warning (missing information) |
| :white_check_mark: :bangbang: | checked, fix me! requires developer attention |

A typical PyWPS header can be found in TBD

## <a name="source"></a>3a. Source Code

|File|Licence|Copyright Holder|Licenced?|Issue(s)?|Ok?|Comments|
|---|---|---|---|---|---|---|
|[tests/Templates/1_0_0/inc/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/Templates/1_0_0/inc/__init__.py)|unknown|no|needs source code header with copyright|no|||
|[tests/Templates/1_0_0/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/Templates/1_0_0/__init__.py)|unknown|no|needs source code header with copyright|no|||
|[tests/Templates/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/Templates/__init__.py)|unknown|no|needs source code header with copyright|no|||
|[tests/exceptions.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/exceptions.py)|unknown|no|needs source code header with copyright|no|||
|[tests/envvars_tests.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/envvars_tests.py)|unknown|no|needs source code header with copyright|no|||
|[tests/parser.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/parser.py)|unknown|no|needs source code header with copyright|no|||
|[tests/exception.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/exception.py)|unknown|no|needs source code header with copyright|no|||
|[tests/perform_requests.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/perform_requests.py)|unknown|no|needs source code header with copyright|no|||
|[tests/process_inits.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/process_inits.py)|unknown|no|needs source code header with copyright|no|||
|[tests/processes/returner.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/processes/returner.py)|unknown|no|needs source code header with copyright|no|||
|[tests/processes/tests.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/processes/tests.py)|unknown|no|needs source code header with copyright|no|||
|[tests/processes/buffer.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/processes/buffer.py)|unknown|no|needs source code header with copyright|no|||
|[tests/processes/moreInOne.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/processes/moreInOne.py)|unknown|no|needs source code header with copyright|no|||
|[tests/processes/dummyprocess.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/processes/dummyprocess.py)|unknown|no|needs source code header with copyright|no|||
|[tests/processes/ultimatequestionprocess.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/processes/ultimatequestionprocess.py)|unknown|no|needs source code header with copyright|no|||
|[tests/processes/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/processes/__init__.py)|unknown|no|needs source code header with copyright|no|||
|[tests/processes/moreInstancesInOne.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/processes/moreInstancesInOne.py)|unknown|no|needs source code header with copyright|no|||
|[tests/soap_tests.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/soap_tests.py)|unknown|no|needs source code header with copyright|no|||
|[tests/schema_validation.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/schema_validation.py)|unknown|no|needs source code header with copyright|no|||
|[tests/benchmark.py](https://github.com/geopython/pywps/blob/pywps-3.2/tests/benchmark.py)|Jorge de Jesus|yes|needs proper source code header with copyright|?|||
|[setup.py](https://github.com/geopython/pywps/blob/pywps-3.2/setup.py)|unknown|no|needs source code header with copyright|no|||
|[pywps/Exceptions.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Exceptions.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Grass.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Grass.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Template.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Template.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Ftp.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Ftp.py)|Soeren Gebbert and Jachym Cepicky|yes|no|yes|||
|[pywps/Templates/1_0_0/inc/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Templates/1_0_0/inc/__init__.py)|unknown|no|needs source code header with copyright|no|||
|[pywps/Templates/1_0_0/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Templates/1_0_0/__init__.py)|unknown|no|needs source code header with copyright|no|||
|[pywps/Templates/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Templates/__init__.py)|unknown|no|needs source code header with copyright|no|||
|[pywps/Wps/GetCapabilities.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Wps/GetCapabilities.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Wps/Wsdl.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Wps/Wsdl.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Wps/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Wps/__init__.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Wps/Execute/UMN.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Wps/Execute/UMN.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Wps/Execute/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Wps/Execute/__init__.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Wps/DescribeProcess.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Wps/DescribeProcess.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Parser/GetCapabilities.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Parser/GetCapabilities.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Parser/Execute.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Parser/Execute.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Parser/Get.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Parser/Get.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Parser/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Parser/__init__.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Parser/Post.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Parser/Post.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Parser/DescribeProcess.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Parser/DescribeProcess.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/processes/tests.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/processes/tests.py)|unknown|no|needs source code header with copyright|no|||
|[pywps/processes/moreInOne.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/processes/moreInOne.py)|unknown|no|needs source code header with copyright|no|||
|[pywps/processes/dummyprocess.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/processes/dummyprocess.py)|unknown|no|needs source code header with copyright|no|||
|[pywps/processes/ultimatequestionprocess.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/processes/ultimatequestionprocess.py)|unknown|no|needs source code header with copyright|no|||
|[pywps/processes/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/processes/__init__.py)|unknown|no|needs source code header with copyright|no|||
|[pywps/processes/moreInstancesInOne.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/processes/moreInstancesInOne.py)|unknown|no|needs source code header with copyright|no|||
|[pywps/XSLT/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/XSLT/__init__.py)|unknown|no|needs source code header with copyright|no|||
|[pywps/config.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/config.py)|unknown|no|needs source code header with copyright|no|||
|[pywps/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/__init__.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/response.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/response.py)|unknown|no|needs source code header with copyright|no|||
|[pywps/Process/Process.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Process/Process.py)|unknown|no|needs source code header with copyright|no|||
|[pywps/Process/InAndOutputs.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Process/InAndOutputs.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Process/Lang.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Process/Lang.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Process/__init__.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Process/__init__.py)|Jachym Cepicky|yes|no|yes|||
|[pywps/Soap.py](https://github.com/geopython/pywps/blob/pywps-3.2/pywps/Soap.py)|Jachym Cepicky|yes|no|yes|||
|[doc/source/conf.py](https://github.com/geopython/pywps/blob/pywps-3.2/doc/source/conf.py)|unknown|no|needs source code header with copyright|no|||
|[wps.py](https://github.com/geopython/pywps/blob/pywps-3.2/wps.py)|Jachym Cepicky|yes|no|yes|||
|[webservices/tomcat/PywpsServlet.py](https://github.com/geopython/pywps/blob/pywps-3.2/webservices/tomcat/PywpsServlet.py)|unknown|no|needs source code header with copyright|no|||
|[webservices/wsgi/wsgiwps.py](https://github.com/geopython/pywps/blob/pywps-3.2/webservices/wsgi/wsgiwps.py)|Jachym Cepicky|yes|no|yes|||
|[webservices/mod_python/wps.py](https://github.com/geopython/pywps/blob/pywps-3.2/webservices/mod_python/wps.py)|Jachym Cepicky|yes|no|yes|||
|[webservices/cgi/pywps.cgi](https://github.com/geopython/pywps/blob/pywps-3.2/webservices/cgi/pywps.cgi)|Jachym Cepicky|yes|needs source code header with copyright|no|yes||

## <a name="docs"></a>3b. Documentation

## <a name="data"></a>3c. Data

No data is included as part of the source code.

# <a name="autorev"></a>4. Automated Review

The manual review should be backed up with an automated QA check.

**Searches Used**
```bash
# find all code files
find . -type f -name "*.py"
# find all code files that do not have copyright assigned
find . -name "*.py" | xargs egrep -L -i -H '(.+)Copyright \(c\) 2015 (.+)'
# find all code files with code snippets which are lifted from elsewhere
find . -type f -name "*.py" | xargs egrep "\#.*http"
```

# <a name="copyhold"></a>5. Copyright Holders / Committers

This is a list compiled through the Provenance Review, of all copyright holders listed in the source files.
This list is of essentially everyone who would need to agree to relicense the project.

|**Copyright Holder**           | Component|
|--------------------|------------|
| foo| bar |

# <a name="further-issues"></a>6. Further Issues
*List or reference a list of any outstanding issues not already listed above. Typically link to issues in project's issue tracker.*