There are a variety of different ways to access the TRACMIP data stored on the cloud, all of which revolve around Python-based environments which can read the [Zarr](https://zarr.readthedocs.io/en/stable/) groups which the data are stored in - the primary three methods are:

- Through a Binder such as the one associated with this repository: [![Binder](https://binder.pangeo.io/badge_logo.svg)](https://binder.pangeo.io/v2/gh/charlesbluca/pangeo-tracmip-examples/master)
- Through a cloud-based JupyterHub such as Pangeo's [OceanHub](https://ocean.pangeo.io/hub/spawn)
- Through any generic Python environment equipped with the proper packages

For users who want a quick look at the data and ways to use it, the Binder offers a pre-configured environment with static iPython notebook files that **cannot be edited**.
For users looking to make their own scripts that can be edited and kept in their own home directories, the other two methods offer a more robust experience, although they require more time to configure the environment.

## Binder
