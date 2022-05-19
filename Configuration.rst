
Template configuration
======================

In order to run ``scdetect-cc`` a *template configuration* must be provided. That
is, either by means of the ``templatesJSON`` configuration option in one of
``scdetect-cc``\ '
s `module configuration files <https://www.seiscomp.de/doc/base/concepts/configuration.html#module-configuration>`_
or by means of using ``scdetect-cc``\ 's ``--templates-json path/to/templates.json``
CLI flag.

The template configuration itself is a `JSON <https://www.json.org>`_
configuration file and contains an array of *detector configuration* JSON
objects (each detector refers to a template origin identified by its
``"originId"``\ ). An exemplary multi-stream detector configuration (for the
streams ``CH.GRIMS..HHZ`` and ``CH.HASLI..HHZ``\ ) may look like:

.. code-block:: json

   [
     {
       "detectorId": "detector-01",
       "createArrivals": true,
       "createTemplateArrivals": true,
       "gapInterpolation": true,
       "gapThreshold": 0.1,
       "gapTolerance": 1.5,
       "triggerDuration": -1,
       "triggerOnThreshold": 0.98,
       "triggerOffThreshold": 0,
       "originId": "smi:ch.ethz.sed/sc3a/origin/NLL.20201026144442.91156.194937",
       "filter": "",
       "streams": [
         {
           "templateId": "template-01",
           "initTime": 10,
           "templateWaveformStart": -2,
           "templateWaveformEnd": 2,
           "waveformId": "CH.GRIMS..HHZ",
           "templatePhase": "Pg"
         },
         {
           "templateId": "template-02",
           "initTime": 10,
           "templateWaveformStart": -3,
           "templateWaveformEnd": 1,
           "waveformId": "CH.HASLI..HHZ",
           "templatePhase": "Pg"
         }
       ]
     }
   ]

That is, a detector configuration defines besides the detector specific
configuration parameters a list of stream configurations and optionally some
`stream configuration defaults <#stream-configuration-defaults>`_. Again, the list
of detector configurations is wrapped into a JSON array.

Note that if a configuration parameter is not explicitly defined a module
specific global default is used instead. Global defaults may be configured
following SeisComP's
standard `module configuration <https://www.seiscomp.de/doc/base/concepts/configuration.html#module-configuration>`_
approach. That is, by means of either global or module specific configuration
files (\ ``global.cfg``\ , ``scdetect-cc.cfg`` located at corresponding configuration
directory paths).

In order to validate the template configuration, with
`templates.schema.json <src/apps/scdetect/json-schema/templates.schema.json>`_ a
rudimentary `JSON schema <https://json-schema.org/>`_ is provided.

Detector configuration parameters
---------------------------------

A detector configuration allows to set the following detector specific
configuration parameters:

**General**\ :


* 
  ``"detectorId"``\ : A string defining the detector identifier. If not defined a
  random unique identifier will be generated, automatically. Declared origins
  will contain a comment with a reference to the detector identifier. Besides,
  the detector identifier is used in the context of the template family
  amplitude-magnitude regression based magnitude estimation.

  Note also that since ``scdetect-cc`` implements hierarchical logging explicitly
  defining the detector identifier may be of particular use while debugging.

* 
  ``"maximumLatency"``\ : The maximum data latency in seconds tolerated with regard
  to ``NOW``. If data arrive later than the value specified it is not used,
  anymore. Note that data latency is not validated if ``scdetect-cc`` is run in
  `playback mode <Data-and-Resources/#playback>`_.

* 
  ``"methodId"``\ : The origin method identifier which will be added to declared
  origins.

* 
  ``"originId"``\ : Required. The origin identifier of the template origin the
  detector is referring to. The origin identifier is used for extracting
  template related data such as template waveforms, etc. Usually, the origin
  identifier corresponds to a *seismic metadata resource identifier*
  (\ ``smi``\ ). The relationship between a detector configuration and an origin is
  one-to-one.

* 
  ``"streams"``\ : Required. An array of stream configuration JSON objects, also
  called a *stream set*. The stream set describes the streams to be covered by a
  detector. In a single-stream detector configuration the stream set contains
  just a single stream configuration, while a multi-stream detector
  configuration requires multiple stream configurations.

**Gap interpolation**\ :


* 
  ``"gapInterpolation"``\ : A boolean value which enables/disables gap interpolation
  which allows interpolating gaps linearly.

* 
  ``"gapThreshold"``\ : Threshold in seconds to recognize a gap.

* 
  ``"gapTolerance"``\ : Maximum gap length in seconds to tolerate and to be handled.

**Amplitude calculation**\ :

In order to perform a magnitude estimation later on, the corresponding
amplitudes must be computed beforehand. On detector configuration level the
following amplitude related configuration parameters may be provided:


* ``"createAmplitudes"``\ : Boolean value which
  enables/disables `amplitude calculation <#amplitude-calculation>`_ for this
  detector configuration. Note also that amplitudes are calculated only for
  those sensor locations
  where `bindings configuration <https://www.seiscomp.de/doc/base/concepts/configuration.html#bindings-configuration>`_
  is supplied.

..

   **NOTE**\ : Magnitudes are computed only for those detectors with amplitude calculation enabled.


**Magnitude estimation**\ :

Magnitude related configuration options which may be defined within a detector
configuration include:


* ``"createMagnitudes"``\ : Boolean value which
  enables/disables `magnitude estimation <#magnitude-estimation>`_ for this
  detector configuration. Magnitudes are only computed for those sensor
  locations where
  both `bindings configuration <https://www.seiscomp.de/doc/base/concepts/configuration.html#bindings-configuration>`_
  is available and amplitude calculation is enabled (
  i.e. ``"createAmplitudes": true``\ ).

**Detections and arrivals**\ :


* 
  ``"arrivalOffsetThreshold"``\ : Maximum arrival offset in seconds (i.e. with
  regard to the template arrival) to tolerate when associating an arrival with
  an *association*. Note that the threshold is only relevant for a multi-stream
  detector setup.

* 
  ``"minimumArrivals"``\ : Defines the minimum number of arrivals w.r.t. streams
  within the stream set configured which must be part of an association to
  qualify for a detection.

* 
  ``"mergingStrategy"``\ : Defines the merging strategy applied before linking
  cross-correlation results. Possible configuration options are:


  * ``"greaterEqualTriggerOnThreshold"``\ : cross-correlation results with regard
    to the configured streams must be greater or equal to the configured
    ``"triggerOnThreshold"`` in order to be taken into account for linking.
    Results lower than the ``"triggerOnThreshold"`` are dropped.
  * ``"greaterEqualMergingThreshold"``\ : cross-correlation results with regard to
    the configured streams must be greater or equal to the stream specific
    configured ``"mergingThreshold"`` in order to be taken into account for
    linking. Results lower than the ``"mergingThreshold"`` are dropped.
  * ``"all"``\ : all cross-correlation results with regard to the configured
    streams are taken into account while linking. Trying to merge all incoming
    cross-correlation results is computationally quite expensive.

..

   **NOTE**\ : The configured merging strategy may have a significant performance
   impact in a multi-stream detector setup.



* 
  ``"createArrivals"``\ : A boolean value which defines if detections should
  include *detected arrivals*\ , i.e. arrivals with regard to the streams included
  within the stream set. If enabled, origins will be created with detected
  arrivals being associated, else origins are created not containing any
  reference to detected arrivals. In a multi-stream detector configuration setup
  detections will include only arrivals of those streams which contributed. For
  further details, please refer to ``"createTemplateArrivals"`` and
  ``"minimumArrivals"`` configuration parameters.

* 
  ``"createTemplateArrivals"``\ : A boolean value which defines if detections should
  include so called *template arrivals*. Template arrivals refer to streams
  which are not part of the detector configuration's stream set, but contain
  valid picks as part of the template origin.

* 
  ``"timeCorrection"``\ : Defines the time correction in seconds for both detections
  and arrivals. That is, this allows shifting a detection in time.

**Trigger facilities**\ :

An *association* is considered as a *detected association*\ , also called a
*detection* if it surpasses the value specified by the ``"triggerOnThreshold"``
configuration parameter.

In a multi-stream detector setup, ``scdetect-cc`` uses the *mean* correlation
coefficient of all streams within the stream set. In future, further methods may
be provided in order to compute this *score*.

Besides, ``scdetect-cc`` implements trigger facilities, i.e. a detection may not
be published, immediately, but put *on-hold* for the duration defined by the
value of the ``"triggerDuration"`` configuration parameter. If a *better*
detection arrives within this period, the previous one is not used, anymore.


* 
  ``"triggerDuration"``\ : Defines the trigger duration in seconds. A negative value
  disables triggering facilities.

* 
  ``"triggerOnThreshold"``\ : Defines the threshold (\ ``[-1, 1]``\ ) to trigger the
  detector.

* 
  ``"triggerOffThreshold"``\ : Defines the lower threshold (\ ``[-1, 1]``\ ) to emit a
  detection once the detector is triggered. Note that the configured value is
  only taken into account if trigger facilities are enabled.

..

   **NOTE**\ : With trigger facilities enabled a detection is processed only once
   there is the *next* detection already available. Since processing a detection
   may involve calculating amplitudes the ``processing.waveformBufferSize`` must
   cover the corresponding duration in order to successfully compute amplitudes
   (fetching historical data is currently not implemented, yet).


Stream configuration parameters
-------------------------------

A stream set must contain at least a single stream configuration. For a
multi-stream detector setup multiple stream configurations may be provided. A
stream configuration JSON object allows setting the following template specific
configuration parameters:

**General**\ :


* 
  ``"templateId"``\ : A string defining the stream related template identifier. The
  identifier must be unique in the context of a detector configuration. If
  undefined a unique identifier will be generated, automatically.
  Since ``scdetect-cc`` implements hierarchical logging specifying the template
  identifier may be of particular use while debugging.

* 
  ``"waveformId"``\ : Required. A string defining the waveform stream identifier of
  the stream to be processed. Usually, this refers to
  a `FDSN Source Identifier <http://docs.fdsn.org/projects/source-identifiers/>`_.
  Note that the string is parsed and matched against ``NET``\ , ``STA``\ , ``LOC``\ , ``CHA``
  codes.

  By default, the template waveform is created based on the same waveform stream
  identifier. See also ``"templateWaveformId"``.

* 
  ``"mergingThreshold"``\ : Optionally defines a stream configuration specific
  threshold (\ ``[-1, 1]``\ ) which is used exclusively if ``"mergingStrategy"`` is set
  to ``"greaterEqualMergingThreshold"``. If ``"mergingThreshold"`` is not configured
  it is set to the value provided by ``"triggerOnThreshold"``.

**Template waveform**\ :


* ``"templateWaveformId"``\ : A string defining an alternative waveform stream
  identifier referring to the stream used for the template waveform creation. If
  not defined, the template waveform is used as defined by the ``"waveformId"``
  configuration parameter. While for the phase code lookup the *sensor location*
  is used (i.e. the ``CHA``
  component of the waveform stream identifier is neglected) for template
  waveform creation all waveform stream identifier components are taken into
  account.

..

   **NOTE**\ : When specifying a ``"templateWaveformId"`` different from
   ``"waveformId"``\ , ``scdetect-cc`` will not correct potentially differing sensor
   responses.



* 
  ``"templatePhase"``\ : Required. A string defining the template phase code used
  for the template waveform creation. It is the phase code which defines the
  *reference time* for the actual template waveform creation.

  Note that for the template phase lookup, only the sensor location related part
  is used of waveform stream identifier configured.

* 
  ``"templateWaveformStart"``\ : The template waveform start in seconds with regard
  to the template reference time. A negative value refers to a template waveform
  start *before* the template reference time, while a positive value means
  *after* the reference time.

* 
  ``"templateWaveformEnd"``\ : The template waveform end in seconds with regard to
  the template reference time. A negative value refers to a template waveform
  start *before* the template reference time, while a positive value means
  *after* the reference time.

**Filtering and resampling**\ :


* 
  ``"initTime"``\ : The initialization time in seconds for that the stream related
  processor is blind after initialization. Setting this configuration parameter
  allows taking filter related artifacts during initialization into account.

* 
  ``"filter"``\ : A string defining the filter to be applied to the processed
  stream. The filter must be specified following the
  SeisComP's `filter grammar <https://www.seiscomp.de/doc/base/filter-grammar.html>`_
  syntax. Filtering may be disabled by means of explicitly defining the empty
  string i.e. ``""``. If no module default is configured, by default the filter
  associated with the *template pick* is applied.

* 
  ``"templateFilter"``\ : A string defining the filter during the template waveform
  generation. If ``"templateFilter"`` is undefined, but ``"filter"`` is
  defined ``"templateFilter"`` is automatically configured to the value set
  by ``"filter"``.

  For further information, please refer to the description of the ``"filter"``
  configuration parameter.

* 
  ``"targetSamplingFrequency"``\ : Optionally, defines the target sampling
  frequency. Both the template waveform and the stream to be processed may be
  required to be resampled to the sampling frequency specified. Note that data
  is resampled **before** being filtered.

Stream configuration defaults
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The following stream configuration default parameters may be defined within the
scope of a detector configuration:


* ``"filter"``
* ``"initTime"``
* ``"mergingThreshold"``
* ``"targetSamplingFrequency"``
* ``"templateFilter"``
* ``"templatePhase"``
* ``"templateWaveformStart"``
* ``"templateWaveformEnd"``

That is, if not explicitly overridden by stream configurations the corresponding
fallback values will be used.

**Example:**

.. code-block:: json

   [
     {
       "detectorId": "detector-01",
       "createArrivals": true,
       "createTemplateArrivals": true,
       "gapInterpolation": true,
       "gapThreshold": 0.1,
       "gapTolerance": 1.5,
       "triggerDuration": -1,
       "triggerOnThreshold": 0.98,
       "triggerOffThreshold": 0,
       "originId": "smi:ch.ethz.sed/sc3a/origin/NLL.20201026144442.91156.194937",
       "templatePhase": "Pg",
       "filter": "",
       "initTime": 0,
       "streams": [
         {
           "templateId": "template-01",
           "templateWaveformStart": -2,
           "templateWaveformEnd": 2,
           "waveformId": "CH.GRIMS..HHZ"
         },
         {
           "templateId": "template-02",
           "templateWaveformStart": -3,
           "templateWaveformEnd": 1,
           "waveformId": "CH.HASLI..HHZ",
           "templatePhase": "Sg"
         }
       ]
     }
   ]

In the example above, the stream configuration default ``"templatePhase"`` is used
indicating a default phase code ``"Pg"``. While this stream configuration default
value is used by the stream configuration object identified by the template
identifier ``"template-01"``\ , it is overridden by the stream configuration
identified by ``"template-02"`` (i.e. it uses ``"Sg"`` instead).

Besides, filtering is explicitly disabled for all stream configurations within
the stream set.

Bindings configuration
======================

This section contains a detailed description how to set up the configuration
required for amplitude calculation.

For those users already familiar with
SeisComP's `bindings configuration <https://www.seiscomp.de/doc/base/concepts/configuration.html#bindings-configuration>`_
an important note:

..

   **NOTE**\ : At the time being, SeisComP's
   `bindings configuration <https://www.seiscomp.de/doc/base/concepts/configuration.html#bindings-configuration>`_
   allows configuration to be provided for stations, only. In order to allow
   users to supply configuration on sensor location granularity, ``scdetect-cc``
   makes use of so called *sensor location profiles*.


In general, bindings are configured the easiest with SeisComP's configuration
and system management
frontend `scconfig <https://www.seiscomp.de/doc/base/concepts/configuration.html#bindings-configuration>`_
. Alternatively, *key files* may be created manually.

**Creating key files** (\ ``scconfig``\ ):


#. 
   Create an *sensor location profile* for a sensor location. As a bare minimum
   specify at least the ``locationCode`` (which may be empty) and ``channelCode``
   attributes.

   **Tip**\ : Although not strictly required, it is recommended to use sensible
   profile names. E.g. for a sensor location profile with ``locationCode`` ``00``
   and ``channelCode`` ``HH`` naming the profile with e.g. ``00_HH`` is recommended.

   In both the ``locationCode`` and the ``channelCode`` the wildcard
   characters ``?`` (which matches any single character) and ``*`` (which matches
   zero to many characters) are allowed.

   **Tip**\ : Make use of wildcard characters in order to create a *default*
   sensor location profile.

#. 
   Add the profile's name to the list of known ``sensorLocationProfiles``. Only
   those profiles are taken into account with a corresponding list entry.

#. 
   (Optional): in case of creating a *binding profile* assign the bindings
   configuration to the corresponding stations.

#. 
   Save the configuration. With that, the bindings configuration is written to
   so called *key files*.

**Dump bindings configurations**\ :

``scdetect-cc`` (and
SeisComP `trunk modules <https://www.seiscomp.de/doc/base/glossary.html#term-trunk>`_
in general) do not work with key files directly. Therefore, key files need to be
dumped either to a database or into
a `SCML <https://docs.gempa.de/seiscomp/current/base/glossary.html#term-scml>`_
formatted configuration file (depending on whether a file-based approach is
desired or not). This is done the easiest with
SeisComP's `bindings2cfg <https://www.seiscomp.de/doc/apps/bindings2cfg.html>`_
utility. E.g.

.. code-block:: bash

   $ bindings2cfg --key-dir path/to/key -o config.scml

will dump the configuration into
a `SCML <https://docs.gempa.de/seiscomp/current/base/glossary.html#term-scml>`_
formatted ``config.scml`` file, while

.. code-block:: bash

   $ bindings2cfg --key-dir path/to/key \
     --plugins dbpostgresql -d postgresql://user:password@localhost/seiscomp

will dump the configuration to a database named ``seiscomp``
(\ `PostgreSQL <https://www.postgresql.org/>`_ backend) on ``localhost``. For further
information, please refer to
the `bindings2cfg <https://www.seiscomp.de/doc/apps/bindings2cfg.html>`_
documentation.

Template family configuration
=============================

The template family configuration defines a group of templates which are usually
generated by a cluster analysis approach. The members of a template family
define which *reference magnitudes* are part of a regression for a certain group
of templates.

The template family configuration must be provided as a JSON configuration file
which includes a JSON array of *template family configuration objects*. An
exemplary template family configuration file containing the definition for a
single template family may look like:

.. code-block:: json

   [
     {
       "id": "e7bc36fc-95e4-45de-a33d-6dcef43ca809",
       "references": [
         {
           "detectorId": "detector-01",
           "streams": [
             {
               "templateWaveformId": "NET.STA00.LOC.HHZ",
               "upperLimit": 2
             }
           ]
         },
         {
           "detectorId": "detector-02",
           "lowerLimit": 0.5,
           "upperLimit": 2.5,
           "streams": [
             {
               "templateWaveformId": "NET.STA01.LOC.HHZ"
             },
             {
               "templateWaveformId": "NET.STA02.LOC.BHE",
               "upperLimit": 2.3
             }
           ]
         },
         {
           "originId": "originPublicId",
           "streams": [
             {
               "templatePhase": "Pg",
               "templateWaveformId": "NET.STA01.LOC.HHZ",
               "templateWaveformStart": -2,
               "templateWaveformEnd": 2
             }
           ]
         }
       ]
     }
   ]

A template family configuration object may have the following attributes:


* 
  ``"id"``\ : The optional template family identifier. Currently, this identifier
  has no special meaning except of the fact that it is used in log messages. If
  no value is specified a unique identifier is created automatically.

* 
  ``"references"``\ : Required. A JSON array of template family members
  configuration objects. Members may reference detectors (defined by
  the `template configuration <#template-configuration>`_\ ) or third-party
  origins (i.e. origins which are not used for detections but contribute to the
  amplitude-magnitude regression).

**Detector reference configuration**
----------------------------------------

The so-called *detector reference* members reference detector configurations
from the `template configuration <#template-configuration>`_. The reference is
established by means of the ``"detectorId"`` attribute. Detector reference members
imply that


* 
  reference magnitudes are added to the template family. That is, based both on
  the origin identifier (\ ``"originId"``\ ) and the sensor locations (defined by
  corresponding streams (\ ``"streams"``\ )).

* 
  for the sensor locations referenced new magnitudes will be computed in case of
  detections issued by the corresponding detector.

Detector reference configuration objects allow the following attributes to be
specified:


* 
  ``"detectorId"``\ : Required. Detector identifier used for establishing a
  reference to a detector configuration from
  the `template configuration <#template-configuration>`_.

* 
  ``"streams"``\ : Required. A JSON array of so-called *sensor location
  configuration objects*. Again, in the context of a detector reference, a
  sensor location configuration object defines the attributes:


  * 
    ``"templateWaveformId"``\ : Required. The template waveform identifier
    regarding a detector configuration stream configuration. Required, in
    order to fully establish the relation detector - (template) origin -
    sensor location.

    Usually, this refers to
    a `FDSN Source Identifier <http://docs.fdsn.org/projects/source-identifiers/en/v1.0/>`_
    . Note that the part relevant for specifying a sensor location is taken
    into account, only.

  * 
    ``"lowerLimit"``\ : The optional lower limit for magnitudes estimated.
    Magnitudes smaller than the limit specified won't be issued.

  * 
    ``"upperLimit"``\ : The optional upper limit for magnitudes estimated.
    Magnitudes greater than the limit specified won't be issued.

**Detector reference configuration defaults**
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The following sensor location configuration defaults may be defined within the
scope of a detector reference configuration:


* ``"lowerLimit"``
* ``"upperLimit"``

That is, if not explicitly overridden within sensor location configurations the
corresponding fallback values will be used, instead.

**Third-party reference configuration**
-------------------------------------------

The so-called *third-party reference* members reference origins which are not
used for detection, but they contribute to the amplitude-magnitude regression. A
third-party reference configuration object allows the following attributes to be
defined:


* 
  ``"originId"``\ : Required. The origin identifier used to establish a reference to
  an origin in the catalog. Usually, the origin identifier corresponds to a
  *seismic metadata resource identifier* (\ ``smi``\ ).

* 
  ``"streams"``\ : Required. A JSON array of sensor location configuration objects
  (now, in the context of a third-party reference configuration). In the context
  of a third-party reference configuration a sensor location configuration
  allows the following attributes to be specified:


  * 
    ``"templateWaveformId"``\ : Required. The template waveform identifier
    regarding a (template) origin. Required, in order to fully establish the
    relation origin - sensor location.

    Usually, this refers to
    a `FDSN Source Identifier <http://docs.fdsn.org/projects/source-identifiers/en/v1.0/>`_
    . Note that the part relevant for specifying a sensor location taken is
    into account, only.

  * 
    ``"templatePhase"``\ : Required. A string defining the template phase code
    used for amplitude calculation. It is the phase code which actually
    defines the *reference time* used for waveform extraction.

  * 
    ``"templateWaveformStart"``\ : The template waveform start in seconds with
    regard to the reference time. A negative value refers to a waveform
    start *before* the reference time, while a positive value means *after*
    the reference time.

  * 
    ``"templateWaveformEnd"``\ : The waveform end in seconds with regard to the
    reference time. A negative value refers to a waveform start *before* the
    reference time, while a positive value means *after* the reference time.
