# Accessing TRACMIP on Google Cloud

There are a variety of different ways to access the TRACMIP data stored on the cloud, all of which revolve around Python-based environments which can read the [Zarr](https://zarr.readthedocs.io/en/stable/) groups which the data are stored in - the primary three are:

- Through a Binder such as the one associated with this repository
- Through a cloud-based JupyterHub such as Pangeo's [OceanHub](https://ocean.pangeo.io/hub/spawn)
- Through any generic Python environment equipped with the proper packages

