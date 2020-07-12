>**NB**: This is a draft. Its contents will be moved to cylc-doc or to another repository.

Customizing JupyterHub is a common task, with recurrent threads in the JupyterHub gitter channel, and in their Discourse list. Unfortunately, for some customizations, users may have to edit JupyterHub source code.

## Logo

The `c.JupyterHub.logo_file` configuration key in `jupyterhub_config.py` customizes the logo. Allowing users
to use their own project logo.

```
c.JupyterHub.logo_file = '../cylc.png'
```

## Spawn form

JupyterHub provides a form that can be used to override the configured spawner settings.

## Display notes to users

To display notes to users, such as security warnings for example, 

