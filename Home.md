# About

SCDetect is a [SeisComP](https://github.com/SeisComP) package. With the
extension module `scdetect-cc` it implements both real-time and classical
offline earthquake detection based on waveform cross-correlation, also called
matched filtering or template matching. Again, the underlying cross-correlation
algorithm is based on computing
the [Pearson Correlation Coefficient](https://en.wikipedia.org/wiki/Pearson_correlation_coefficient)
.

The module allows both single-stream and multi-stream earthquake detection.

In case the detection parameters exceed the configured thresholds, `scdetect-cc`
declares a new origin.

Besides, magnitudes may be estimated based on multiple magnitude estimation
methods (i.e. regression, amplitude ratios).

# Content

- [[Installation|Installation]]
- [[Getting Started|Getting Started]]
- [[SCDetect for Dummies|SCDetect for Dummies]]
- [[Theoretical Background|Theoretical Background]]
- [[Configuration|Configuration]]
- [[Commandline|Commandline]]
- [[Data and Resources|Data and Resources]]
- [[Architecture|Architecture]]
- [[References|References]]

# Cite

If you intend to use SCDetect please cite as:

<em>Armbruster, D., Mesimeri, M., Kästli, P., Diehl, T., Massin, F., and Wiemer,
S.</em> (2022)<br>
SCDetect: Near real-time computationally efficient waveform cross-correlation
based earthquake detection during intense earthquake sequences<br>
<em>EGU General Assembly 2022, Vienna, Austria, 23–27 May 2022</em>,
EGU22-12443<br>
DOI: https://doi.org/10.5194/egusphere-egu22-12443

> **NOTE**: A manuscript is currently in preparation.

# Issues & Contributions

Please report bugs, issues, feature requests, etc on
[GitHub](https://github.com/damb/scdetect/issues).

Contributions are very welcome. Made with :two_hearts: :rainbow:.

# Help & Feedback

Contact us:

*Daniel Armbruster*: daniel.armbruster [at]
sed.ethz.ch [GitHub](https://github.com/damb)

*Maria Mesimeri*: maria.mesimeri [at]
sed.ethz.ch [Github](https://github.com/mmesim) [Twitter](https://twitter.com/QuakeMary) [Gscholar](https://scholar.google.gr/citations?user=Za5cbYUAAAAJ&hl=en)