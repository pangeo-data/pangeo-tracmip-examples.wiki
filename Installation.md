There are a variety of different ways to access the TRACMIP data stored on the cloud, all of which revolve around Python-based environments which can read the [Zarr](https://zarr.readthedocs.io/en/stable/) stores which the data are stored in; the primary three methods are:

- Through a Binder such as the one associated with this repository
- Through a cloud-based JupyterHub such as Pangeo's [OceanHub](https://ocean.pangeo.io/hub/spawn)
- Through any JupyterHub or JupyterLab environment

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

## Pangeo JupyterHubs

Though there are a variety of different ways a user might have access to a JupyterHub, we will focus primarily on how a user can gain access to one of Pangeo's cloud-based JupyterHubs, such as OceanHub:

- https://ocean.pangeo.io

When visiting this page for the first time, we are greeted with a login prompt for Globus.
To make an account with Globus, a user can sign up using either a Google or [ORCID](https://orcid.org) account.
Once this is done, spawner options will be brought up, allowing a user to specify how much resources they will require for their computational work; in most cases, the default option should be sufficient.

Once logged in, users will have access to the pre-configured environment, which should have all required packages _except_ [qgrid](https://github.com/quantopian/qgrid); to install this final package, open up an instance of the terminal in this environment and enter the following:

```
conda install -c conda-forge qgrid
git clone --depth=1 https://github.com/qzchenwl/qgrid qgrid.git
jupyter labextension install qgrid.git/js/
```

This will download qgrid and install an accompanying Jupyter widget; more information on what this means for the user can be found here (make page for additional package info).

## Other JupyterHubs

If we are working with a different instance of JupyterHub, we will need to download all the required packages; this can be done using the [environment.yml](https://github.com/charlesbluca/pangeo-tracmip-examples/blob/master/binder/environment.yml) provided in the repository:

```
wget https://github.com/charlesbluca/pangeo-tracmip-examples/blob/master/binder/environment.yml
conda env create -f environment.yml
```

Once this environment has been created, we can make a kernel out of it so that it is easily accessible in JupyterLab:

```
source activate tracmip
python -m ipykernel install --name tracmip --display-name TRACMIP
```

Finally, we install the associated Jupyter extensions:

```
git clone --depth=1 https://github.com/qzchenwl/qgrid qgrid.git
jupyter labextension install @jupyter-widgets/jupyterlab-manager \
                             @pyviz/jupyterlab_pyviz \
                             jupyter-leaflet \
                             dask-labextension \
                             qgrid.git/js/
```

Now, we can access our new TRACMIP environment by selecting "TRACMIP" from the kernel selection available in the upper right corner of any iPython notebook view.