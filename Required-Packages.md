While installing the Python packages required to access TRACMIP data is relatively simple, understanding each of these packages and its role can be a daunting task.
This section is dedicated to enumerating the various packages listed in [environment.yml](https://github.com/charlesbluca/pangeo-tracmip-examples/blob/master/binder/environment.yml), their role in accessing TRACMIP data, and any other relevant additional information.

## Dask
Dask is a flexible library used for parallel computing in Python.
Alongside Kubernetes, this package is used to launch _Kubernetes clusters_ (for all intents and purposes a group of virtual "computers") and perform computational tasks with them in parallel.
While the use of Dask isn't always necessary, it can be especially helpful when performing more computationally expensive operations, such as writing data to disk or taking averages over especially large datasets (such as any of the 3-hourly data).
To start up a Dask distributed client on your local machine:

```python
from dask.distributed import Client

client = Client()
client
```

This will create a local cluster running from your machine, along with a dashboard from which we can view the status of this cluster; the link to this dashboard will be provided when we call the `client` we created in the code above.
To start up a Dask client from the cloud:


```python
from dask.distributed import Client
from dask_kubernetes import KubeCluster

cluster = KubeCluster()
client = Client(cluster)
client
```

Additionally, by installing dask-labextension we have access to the Dask dashboard directly from our JupyterLab environment; just look out for the Dask logo in the left sidebar.
Further documentation for Dask can be found [here](https://docs.dask.org/en/latest/).

## GCSFS
GCSFS (for Google Cloud Storage FileSystem) adds a Python-based file interface to access Google Cloud storage.
In particular, it gives us a means of browsing the bucket holding the TRACMIP data directly, and even allows us to open zarr stores by path.
To initialize GCSFS in the bucket containing our data:

```python
import gcsfs

fs = gcsfs.GCSFileSystem(project='pangeo-181919')
```

From here, we can use `fs` to perform the equivalents to a variety of basic terminal commands:

```python
fs.ls("gs://pangeo-data/tracmip/") # check the contents of the TRACMIP containing folder
fs.glob("gs://pangeo-data/tracmip/*/*/CALTECH/*/*/") # search TRACMIP folder for all Caltech data
```

Finally, we can use the `get_mapper()` method in conjunction with xarray to open a zarr store using its absolute path in the Google Cloud filesystem:

```python
import xarray as xr

for path in fs.glob("gs://pangeo-data/tracmip/*/*/CALTECH/hfls/*/"): # get all Caltech hfls data
    mapper = fs.get_mapper(path)
    xr.open_zarr(mapper) # open zarr store using mapper
```

## Intake
## qgrid
## xarray
## zarr