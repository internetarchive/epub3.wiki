# Overview

In production, the latest version of `epub3` is installed to our `petabox` cluster by issuing a [`pi`](pi.archive.org/control/pi.php) to `datanodes` (for on the fly epub generation) and/or `workers` (for ACS derives). A `pi` to either of these targets runs `petabox/sw/bin/install.sh` which calls a method `ebook-file-fmt-generation` to pull the latest blessed `epub3` code from Internet Archive's internal PyPI [`devpi`](https://devpi.archive.org) server.

Deploying to production thus requires the latest `epub3` code to be uploaded to our `devpi` server -- which is described in the [deployment](#deployment) section -- and then that the appropriate `pi` be issued to (a) a specific `datanode`, (b) all `datanodes`, and/or (c) `workers`.

# Devpi

[`devpi`](https://devpi.net/docs/devpi/devpi/stable/%2Bd/index.html) is a self-hosted PyPI server and packaging/testing/release tool which is the equivalent of hosting your own https://pypi.python.org/pypi (i.e. the official python package repository). Internet Archive runs an devpi server at (https://devpi.archive.org).

# Pre-requisites

Before following this deployment guide, verify that all `tests` succeed by running `py.test` from the root of the `epub` repo:

`$ py.test`

In order to deploy code to our `devpi` server, we need to first get the `devpi-client` which can be installed with:

`$ pip3 install devpi-client`

# Deployment

The first step before deploying code to `devpi` is to bump the `__version__` of the `epub3` package in `__init__.py`. This will become the version of `epub3` on `devpi`.

Next, from within our Internet Archive network, use the `devpi-client` to set and authenticate against our `devpi.archive.org` endpoint and then select the `books/formats` index (which is the designated home for the `epub3` library):

```
devpi use https://devpi.archive.org/
devpi login books  # authenticate using our `books` user when prompted
devpi use books/formats
```

Finally, make sure you are in the root of the `epub3` repository (i.e. the directory containing `setup.py`) and upload your tested `epub3` code to our `devpi`:

```
devpi upload
```

# Verification

You can test that the package has been installed correctly by going to https://devpi.archive.org or by running:

`$ pip3 install --upgrade -i https://petaboxdevpi:{PASSWORD}@devpi.archive.org/books/formats abbyy_to_epub3`

Note that `petaboxdevpi:{PASSWORD}` is not needed if run within Internet Archive's network