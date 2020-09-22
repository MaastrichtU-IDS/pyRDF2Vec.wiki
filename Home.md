Welcome to the pyRDF2Vec wiki!

## Install and run pyRDF2Vec

Run JupyterLab with Spark in Docker:

```bash
docker run -it --rm -p 8888:8888 -v $(pwd):/home/jovyan -e JUPYTER_ENABLE_LAB=yes -e JUPYTER_TOKEN=12345 jupyter/pyspark-notebook 
```

> Access on http://localhost:8888

Start the terminal in the JupyterLab and install the requirements:

```bash
pip install -r requirements.txt 
```

## Try it

Checkout `test.ipynb` notebook