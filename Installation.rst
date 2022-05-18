
Installation
============

Get a copy of
`SeisComP/seiscomp <https://github.com/SeisComP/seiscomp>`_\ :

.. code-block:: bash

   $ git clone https://github.com/SeisComP/seiscomp.git && cd seiscomp/src/extras/

Next, clone SCDetect:

.. code-block:: bash

   $ git clone https://github.com/damb/scdetect.git

Dependencies
^^^^^^^^^^^^

Besides of
the `SeisComP core dependencies <https://github.com/SeisComP/seiscomp#prerequisites>`_
the following packages must be installed to compile SCDetect:


* ``libsqlite3-dev`` (Debian, Ubuntu)
* ``sqlite-devel`` (RedHat, Fedora, CentOS)
* ``dev-db/sqlite`` (Gentoo)

For compiling SeisComP (including SCDetect), please refer to
https://github.com/SeisComP/seiscomp#build.

Tests
=====

In order to run all SeisComP tests (including those of ``scdetect-cc`` and
possibly additionally installed third party modules), either execute

.. code-block:: bash

   $ make test

in the build directory, or use the
`ctest <https://cmake.org/cmake/help/latest/manual/ctest.1.html>`_ executable from
`cmake <https://cmake.org/>`_ (also within the build directory). E.g. in order to
run only SCDetect related tests, invoke

.. code-block:: bash

   $ ctest -R "^test_scdetect.*"

For additional information, please also refer to
SeisComP's `unit testing guide <https://docs.gempa.de/seiscomp/current/base/tests.html>`_
