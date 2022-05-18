

.. raw:: html

   <p align="center">
     <img border="-1" src="https://github.com/damb/scdetect/blob/master/doc/diagrams/sc-system-scdetect.svg" title="SCDetect and SeisComP" />
   </p>


Above, the modular organization of SeisComP
with `messaging system <https://docs.gempa.de/seiscomp/current/base/concepts/messaging.html>`_
(mediator),
`RecordStream <https://docs.gempa.de/seiscomp/current/base/concepts/recordstream.html>`_
interface (waveform server) and
`database <https://docs.gempa.de/seiscomp/current/base/concepts/database.html>`_
including ``scdetect-cc``\ 's role in the SeisComP overall architecture. In SeisComP
language ``scdetect-cc`` is a representative for
a `trunk module <https://www.seiscomp.de/doc/base/glossary.html#term-trunk>`_.

From an architectural point of view ``scdetect-cc`` is positioned somewhere
between
`scautopick <https://docs.gempa.de/seiscomp/current/apps/scautopick.html>`_ and
`scautoloc <https://docs.gempa.de/seiscomp/current/apps/scautoloc.html>`_. That
is, ``scdetect-cc`` fetches waveform data by means of
the `RecordStream <https://docs.gempa.de/seiscomp/current/base/concepts/recordstream.html>`_
interface, but it also uses data products (i.e. EventParameters) for template
generation. If connected to the messaging system, results (i.e. declared
origins (including station magnitudes), picks and amplitudes) are sent to the
messaging system.

For further information with regard to the SeisComP architecture please refer to
the `SeisComP documentation <https://docs.gempa.de/seiscomp/current/base/overview.html>`_
