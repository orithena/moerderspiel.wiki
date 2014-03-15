Welcome to the moerderspiel wiki!

# Install

Packages needed: apache2 libapache2-mod-python

Take an Apache with mod_python and mod_rewrite enabled. Put the moerderspiel files in some virtual host's DocumentRoot where AllowOverride is enabled (a subdir of a DocumentRoot might also work, but is not tested yet).

Here's a sample Virtual Host Config:

    <VirtualHost IP.ADD.R.ESS:80>
        ServerAdmin me@example.org
        # the moerderspiel.py needs to reside directly in the docroot
        DocumentRoot /path/to/docroot/
        ServerName 3rdld.sld.tld
        Options ExecCGI Includes MultiViews SymLinksIfOwnerMatch
        AddDefaultCharset utf-8
        IndexOptions +SuppressHTMLPreamble
        HeaderName /.header.html
        <Directory /path/to/docroot/>
                # check whether you checked out the .htaccess, else this is useless
                AllowOverride All
        </Directory>            
        # or AllowOverride None and copy the contents of the project's .htaccess here
    </VirtualHost>

# Dependencies

Needed non-standard Python modules: `genshi, yapgvb, twython, dateutil, email, smtplib`

Needed debian/ubuntu packages: `python-dateutil python-genshi python-yapgvb texlive-xetex ttf-sil-gentium graphviz`

### Dependency problems that may arise

Some python modules may not be packaged for your distribution (I suspect `yapgvb` and `twython`). Use `pip` (from package python-pip) to install these modules. If you find `yapgvb` packaged for using the Boost lib, use it (this means less bugs in the graph generation).

    # pip install twython
    # pip install yapgvb
