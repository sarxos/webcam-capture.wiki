1. In your own project, create package "com.github.sarxos.webcam.i18n"
2. In this package, create fiele WebcamPanel_[language]_[country].properties (e.g. _WebcamPanel_pl_PL.properties_) where:
  * [language] - is two letter language code (e.g. _en, de, pl, ru_),
  * [country] - is two letter country code (e.g _US, CN, TR_)

For complete list of supported Java locales, check [this](http://docs.oracle.com/javase/1.5.0/docs/guide/intl/locale.doc.html) site.

Put this content in the file you have created:

```plain
INITIALIZING_DEVICE = [your translation of "device initialization"]
NO_IMAGE = [your translation of "no image"]
DEVICE_ERROR = [your translation of "device error"]
```

(of course you have include _real_ translation instead of above strings)