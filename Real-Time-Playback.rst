
This example requires a bit more of experience
with `SeisComP <https://www.seiscomp.de/>`_. If you're not familiar with
the `SeisComP <https://www.seiscomp.de/>`_\ , or ``scdetect-cc``\ , yet, we recommend
you to start with the `Offline Playback <Offline-Playback>`_ tutorials, before.

This section will describe how to use ``scdetect-cc`` in order to process data in
a real-time playback fashion.

For further information on playback archived waveform data in general, please
refer to
the `SeisComP playback tutorial <https://www.seiscomp.de/doc/base/tutorials/waveformplayback.html>`_
.

Inventory
---------

We assume that
the `inventory <https://www.seiscomp.de/doc/base/concepts/inventory.html>`_\ ,
and `bindings configuration <https://www.seiscomp.de/doc/base/concepts/configuration.html?highlight=bindings%20configuration#bindings-configuration>`_
for the network of interest are configured. For example, if we want to work with
the Swiss Seismological Network (i.e. network code ``CH``\ ) you need to


* 
  download
  the `inventory <https://www.seiscomp.de/doc/base/concepts/inventory.html>`_ data
  with, e.g.

  .. code-block:: bash

     wget "http://eida.ethz.ch/fdsnws/station/1/query?net=CH&sta=*&channel=H??&level=response" -O stations.xml

* 
  import
  the `inventory <https://www.seiscomp.de/doc/base/concepts/inventory.html>`_ into
  the SeisComP database

  .. code-block:: bash

     $SEISCOMP_ROOT/bin/seiscomp exec import_inv fdsnxml stations.xml && \
     $SEISCOMP_ROOT/bin/seiscomp exec scinv sync

Bindings configuration
----------------------


* 
  Global bindings are required for each sensor in order to display the waveform
  data
  with `\ ``scrttv`` <https://www.seiscomp.de/doc/base/tutorials/waveformplayback.html>`_
  .

* 
  Also, create `\ ``seedlink`` <https://www.seiscomp.de/doc/apps/seedlink.html>`_
  bindings configuration and configure the *mseedfifo - mseedfifo_plugin*
  source.

* 
  Finally, create bindings configuration for ``scdetect-cc`` in order to be able
  to successfully compute
  both `amplitudes <Theoretical-Background#amplitude-calculation>`_ and
  estimate `magnitudes <Theoretical-Background#magnitude-estimation>`_.

Template EventParameters
------------------------

Make sure that the template EventParameter data is available in your SeisComP
database. Template EventParameter data may be imported to the SeisComP database
with e.g. `\ ``scdispatch`` <https://www.seiscomp.de/doc/apps/scdispatch.html>`_.

Waveform data
-------------

Download both the waveform data the template waveforms are generated from and
the data to be processed.

..

   **NOTE**\ : it is imported that the data to be processed is sorted by end time.


SeisComP configuration
----------------------


* 
  Enable the `\ ``seedlink`` <https://www.seiscomp.de/doc/apps/seedlink.html>`_ module
  configuration option ``msrtsimul``.

* 
  Set the ``scdetect-cc`` ``templatesJSON`` module configuration parameter if you
  don't want to specify the parameter on the commandline.

* 
  Configure `\ ``scevent`` <https://www.seiscomp.de/doc/apps/seedlink.html>`_
  according to your needs.

Playback
--------


* Restart SeisComP with

.. code-block:: bash

   $SEISCOMP_ROOT/bin/seiscomp restart


* Open a few GUIs to
  monitor `\ ``scmaster`` <https://docs.gempa.de/seiscomp/current/apps/scevent.html>`_
  and events

.. code-block:: bash

   $SEISCOMP_ROOT/bin/seiscomp exec scrttv & \
   $SEISCOMP_ROOT/bin/seiscomp exec scmm & \
   $SEISCOMP_ROOT/bin/seiscomp exec scesv & \
   $SEISCOMP_ROOT/bin/seiscomp exec scolv &


* Finally, start the playback:

.. code-block:: bash

   $SEISCOMP_ROOT/bin/seiscomp exec msrtsimul \
     -m historic \
     -v data.mseed & \
   $SEISCOMP_ROOT/bin/seiscomp exec scdetect-cc \
     --playback \
     --start-stop-msg=1 \
     --debug

In practice, to process data with ``scdetect-cc`` in real-time playback fashion
you need:


* a miniseed file sorted by end time
* a ``template.json`` configuration file which contains the information about the
  detectors and the templates, and
* a fully configured SeisComP system.

Optionally, in case you'd like to fetch the earthquake template EventParameter
data from the database they must be imported, beforehand.
