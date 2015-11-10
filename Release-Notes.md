**GoogleMapsGeocoder adheres to [Semantic Versioning](http://semver.org).**

2.4.0
-----

_November 10, 2015_

*   Added support for a stream context to be passed to `geocode`. This helps when working with a proxy, for example. Thanks to [Genti Saliu](https://github.com/gentisaliu) for the original pull request!

2.3.0
-----

_September 3, 2015_

*   Added support for result type. Thanks to [Alexei Plotnikov](https://github.com/pasxel) for the pull request!
*   Added support for location type.
*   Added newer status constant: `STATUS_UNKNOWN_ERROR`.
*   Added newer address type constants: `TYPE_ADMIN_AREA_4`, `TYPE_ADMIN_AREA_5`, `TYPE_WARD`, `TYPE_ESTABLISHMENT`, `TYPE_PARKING`, `TYPE_POSTAL_TOWN`, `TYPE_BUS_STATION`, `TYPE_TRAIN_STATION`, and `TYPE_TRANSIT_STATION`.
*   Sensor-related parameters (`$sensor` in `__construct`) and methods (`setSensor`, `getSensor`) are now deprecated, as it's no longer required by the Google Maps API. They will continue to work as usual until v3, at which point they will be removed.

2.2.1
-----

_June 25, 2015_

*   Fixed bug in `setBounds` that caused the northeast latitude to be used for the longitude. Thanks to [Kaitlin Jaffe](https://github.com/dancingshell) for the pull request!

2.2.0
-----

_June 24, 2015_

*   Added support for API key. Thanks to [Mike Joseph](https://github.com/mikejoseph) and others for the pull requests!

2.1.0
-----

_December 29, 2013_

*   Added support for Business clients! New methods: [setClientId](http://jstayton.github.io/GoogleMapsGeocoder/classes/GoogleMapsGeocoder.html#method_setClientId), [getClientId](http://jstayton.github.io/GoogleMapsGeocoder/classes/GoogleMapsGeocoder.html#method_getClientId), [setSigningKey](http://jstayton.github.io/GoogleMapsGeocoder/classes/GoogleMapsGeocoder.html#method_setSigningKey), [getSigningKey](http://jstayton.github.io/GoogleMapsGeocoder/classes/GoogleMapsGeocoder.html#method_getSigningKey), and [isBusinessClient](http://jstayton.github.io/GoogleMapsGeocoder/classes/GoogleMapsGeocoder.html#method_isBusinessClient). Thanks to [Ben Speakman](https://github.com/Ben-Speakman) for the pull request!
*   Added new constants: [URL_DOMAIN](http://jstayton.github.io/GoogleMapsGeocoder/classes/GoogleMapsGeocoder.html#constant_URL_DOMAIN) and [URL_PATH](http://jstayton.github.io/GoogleMapsGeocoder/classes/GoogleMapsGeocoder.html#constant_URL_PATH).

2.0.3
-----

_November 18, 2013_

*   Composer now autoloads GoogleMapsGeocoder. Thanks to [cbschuld](https://github.com/cbschuld) for the pull request!

2.0.2
-----

_May 2, 2013_

*   Fixed mis-typed `$his` instead of `$this`. Thanks to [Wolg](https://github.com/Wolg) for the pull request!

2.0.1
-----

_September 17, 2012_

*   Code cleanup and updated links to Google documentation.
*   Added the ability to install with [Composer](http://getcomposer.org).

2.0.0
-----

_November 5, 2011_

*   Completely overhauled to work with v3 of the Google Maps Geocoding API.

1.0.0
-----

_January 16, 2010_

*   First public release!