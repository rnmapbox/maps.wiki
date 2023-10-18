In fabric type spec we use `compassEnabled?: OptionalProp<boolean>` instead of `compassEnabled?: boolean`.
Fabric converts those optional to boolean, with default values, but when we render MapView without `compassEnabled` we want it to be rendered what's the default by Mapbox, so null. 

See [discussion](https://github.com/rnmapbox/maps/pull/3082#discussion_r1339858750)

