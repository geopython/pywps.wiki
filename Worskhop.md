This workshop is 
# Workshop Programme

## Introduction

* About PyWPS http://pywps.org
* Documentation http://geopython.github.io/pywps/docs/_build/html/index.html
* PyWPS vs. PyWPS-Demo http://geopython.github.io/pywps-demo/docs/_build/html/index.html

## PyWPS Concept

* http://geopython.github.io/pywps/docs/_build/html/pywps.html

## Installation

* http://geopython.github.io/pywps/docs/_build/html/install.html

## Configuration
* http://geopython.github.io/pywps/docs/_build/html/configuration.html

## Testing PyWPS-Demo

* http://geopython.github.io/pywps-demo/docs/_build/html/index.html

## Process writing

* http://geopython.github.io/pywps/docs/_build/html/process.html

## Process deployment

* http://geopython.github.io/pywps/docs/_build/html/process.html#process-deployment
* Process examples http://geopython.github.io/pywps-demo/docs/_build/html/processes.html

## Testing

* [GetCapabilities](http://localhost:5000/wps?service=wps&request=getcapabilities)
* [DescribeProcess](http://localhost:5000/wps?service=wps&request=DescribeProcess&version=1.0.0&identifier=demobuffer)
* [Execute -- GET](http://localhost:5000/wps?service=wps&request=Execute&version=1.0.0&identifier=demobuffer&datainputs=vector=@href=http%3A//localhost%3A5000/static/data/point.gml;size=20)

### POST requests

`wget --post-file file.xml --content-on-error -O - "http://localhost:5000/wps"`

#### GetCapabilities
```xml
<?xml version="1.0" encoding="UTF-8"?>
<wps:GetCapabilities language="cz" service="WPS" xmlns:ows="http://www.opengis.net/ows/1.1" xmlns:wps="http://www.opengis.net/wps/1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsGetCapabilities_request.xsd">
  <wps:AcceptVersions>
    <ows:Version>1.0.0</ows:Version>
  </wps:AcceptVersions>
</wps:GetCapabilities>
```

#### DescribeProcess
```xml
<?xml version="1.0" encoding="UTF-8"?>
<wps:DescribeProcess service="WPS" version="1.0.0" xmlns:ows="http://www.opengis.net/ows/1.1" xmlns:wps="http://www.opengis.net/wps/1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsDescribeProcess_request.xsd">
  <ows:Identifier>demobuffer</ows:Identifier>
</wps:DescribeProcess>
```

## Closing

Final words