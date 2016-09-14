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

**/**

**/doc/source/**

**/pywps/**

**/pywps/**

**/pywps/Parser/**

**/pywps/Process/**

**/pywps/processes/**

**/pywps/Templates/**

**/pywps/Templates/1_0_0/**

**/pywps/Templates/1_0_0/inc/**

**/pywps/Wps/**

**/pywps/Wps/Execute/**

**/pywps/XSLT/**

**/tests/**

**/tests/processes/**

**/tests/Templates/**

**/tests/Templates/1_0_0/**

**/tests/Templates/1_0_0/inc/**

**/webservices/cgi/**

**/webservices/mod_python/**

**/webservices/tomcat/**

**/webservices/wsgi/**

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