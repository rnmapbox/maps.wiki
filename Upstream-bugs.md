Collection of upstream bugs:


|*id*|*has workaround*|*blocked feature*|
|--|----|----|
|~[iOS - #1599](https://github.com/mapbox/mapbox-maps-ios/issues/1599)~ fixed+workaround removed|yes|Selecting a MarkerView|
|[Android - #1723](https://github.com/mapbox/mapbox-maps-android/issues/1723)|yes|Removal of MarkerView cause a crash|
|[iOS - #1571](https://github.com/mapbox/mapbox-maps-ios/issues/1571)|no|Setting clusterProperties to a reduce expression like `[["+", ["accumulated"], ["get", "sum"]], ["get", "scalerank"]]` on ShapeSource|
|[iOS - #1641](https://github.com/mapbox/mapbox-maps-ios/issues/1641)|no|Changing GeoJSONSource properties like `clusterMaxZoom` with setSourceProperty doesn't work|
|[iOS - #1751](https://github.com/mapbox/mapbox-maps-ios/issues/1751)|no|using url as linePattern will not render correctly on initial zoom level - Recommended workaround: download the image manually and use the images component to add|
|[Android - #1923](https://github.com/mapbox/mapbox-maps-android/issues/1923)|yes|clear filter on layers|


