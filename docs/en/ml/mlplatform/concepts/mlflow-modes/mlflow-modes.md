To work with MLflow you have to create a client server, which contains preset settings for working with the service.

The MLflow instance can operate in two modes:

- in connection with JupyterHub
- separately, in Standalone mode

## Connection with JupyterHub {params[anchor=with_jh]}

In this mode, when creating an MLflow client server, you have to select the already created JupyterHub server for the bundle. Only one MLflow instance can be associated with one JupyterHub instance.

If MLflow works in connection with the JupyterHub instance, [users creating](../../jupyterhub/instructions) and authentication is performed via JupyterHub.

## Standalone mode {params[anchor=standalone]}

MLflow Standalone is a separate instance with MLflow installed on it and basic authentication without binding to JupyterHub.

Features of Standalone mode:

- No link between MLflow and JupyterHub.
- User authentication is based on the built-in MLflow Authentication plugin, independent of JupyterHub.
- An authentication-based role model allows for each user to customize individual access to each specific experiment and model.

This mode is useful for accessing the service via the ML Platform client library.

In Standalone mode, the instance administrator is added when [creating an instance](../../mlflow/instructions/create), use tokens for other users access.

## Deploy the model in Standalone mode

The client library uses MLflow environment variables to create the deployment server as well as to deploy the model itself. Environment variables contain `mlflow uri`, `mlflow username`, `mlflow password` for authentication.

A model deployment process:

1. The client library generates and adds a header for `http basic auth` to the request. The user name and password for the header are taken from the environment variables used for MLflow authentication.
1. The deployment server sends a request to MLflow and receives the model to be deployed.
1. The model is lifted in the docker container and the [Traefik](https://traefik.io/traefik/) proxy is configured to open the model access to the external network.
