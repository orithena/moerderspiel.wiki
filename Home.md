Welcome to the moerderspiel wiki!

# Install

Take an Apache with mod_python and mod_rewrite. Put the moerderspiel files in some DocumentRoot where AllowOverride is enabled (a subdir of a DocumentRoot might also work, but is not tested yet).

# Dependencies

Needed non-standard Python modules: genshi, yapgvb, twython, dateutil

Needed debian/ubuntu packages: python-dateutil python-genshi python-yapgvb texlive-xetex ttf-sil-gentium graphviz

Use pip (from package python-pip) to install modules that aren't packaged in your linux distribution. If python-yapgvb is packaged for using the Boost lib, use it!