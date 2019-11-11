There are a variety of different ways to access the TRACMIP data stored on the cloud, all of which revolve around Python-based environments which can read the [Zarr](https://zarr.readthedocs.io/en/stable/) groups which the data are stored in; the primary three methods are:

- Through a Binder such as the one associated with this repository
- Through a JupyterHub such as Pangeo's [OceanHub](https://ocean.pangeo.io/hub/spawn)
- Through any generic Python environment equipped with the proper packages

For users who want a quick look at the data and ways to use it, the Binder offers a pre-configured environment with static iPython notebook files that **cannot be edited**.
For users looking to make their own scripts that can be edited and kept in their own home directories, the other two methods offer a more robust experience, although they require more time to configure the environment.

## Binder

To access the Binder associated with this repository, simply click the button below:

[![Binder](https://binder.pangeo.io/badge_logo.svg)](https://binder.pangeo.io/v2/gh/charlesbluca/pangeo-tracmip-examples/master)

After taking a few minutes to initialize you will be brought to a JupyterLab environment, from which any of the provided notebooks can be accessed and ran, and new notebooks can be created.
Any new notebooks or changes made to existing notebooks **will not be saved** once the link is closed, so if important work is done in a Binder it is important to save it manually by downloading the iPython notebook file the changes are made in.
The direct link to this Binder is:

- https://binder.pangeo.io/v2/gh/charlesbluca/pangeo-tracmip-examples/master

More information on how a user can make their own Binder will be provided later.

## JupyterHub

Though there are a variety of different ways a user might have access to a JupyterHub, we will focus primarily on how a user can gain access to one of Pangeo's cloud-based JupyterHubs, such as OceanHub:

- https://ocean.pangeo.io

When visiting this page for the first time, we are greeted with a login prompt for Globus.
To make an account with Globus, a user can sign up using either a Google or [ORCID](https://orcid.org) account.
Once this is done, spawner options will be brought up, allowing a user to specify how much resources they will require for their computational work; in most cases, the default option should be sufficient.

Once logged in, users will have access to the pre-configured environment, which should have all required packages _except_ `qgrid`; to install this final package, open up an instance of the terminal in this environment and enter the following:

```
conda install -c conda-forge qgrid && jupyter labextension install qgrid
```

This will install the `qgrid` Python package and install its accompanying Jupyter widget; more information on this can be found here (make page for additional package info)

If we are working with a different JupyterHub, we will need to install all the required packages; this can be done using the