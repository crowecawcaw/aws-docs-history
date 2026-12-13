

# Specifying dependencies using a requirements file on Elastic Beanstalk

This topic describes how to configure you application to install other Python packages that it requires. A typical Python application has dependencies on other third-party Python packages. With the Elastic Beanstalk Python platform, you have multiple ways to specify Python packages that your application depends on.

## Use `pip` and `requirements.txt`
<a name="python-configuration-requirements.txt"></a>

The standard tool for installing Python packages is `pip`. It has a feature that allows you to specify all the packages you need (as well as their versions) in a single requirements file. For more information about the requirements file, see [Requirements File Format](https://pip.pypa.io/en/latest/reference/requirements-file-format/#requirements-file-format) on the pip documentation website.

Create a file named `requirements.txt` and place it in the top-level directory of your source bundle. The following is an example `requirements.txt` file for Django.

```text
Django==5.2.19
mysqlclient==2.3.2
```

The `mysqlclient` package needs the MariaDB client development libraries to build. To install them, see [Downloading a driver](create-deploy-python-rds.md#python-rds-drivers).

In your development environment, you can use the `pip freeze` command to generate your requirements file.

```bash
~/my-app$ pip freeze > requirements.txt
```

To ensure that your requirements file only contains packages that are actually used by your application, use a [virtual environment](python-development-environment.md#python-common-setup-venv) that only has those packages installed. Outside of a virtual environment, the output of `pip freeze` will include all `pip` packages installed on your development machine, including those that came with your operating system.

**Note**  
On Amazon Linux AMI Python platform versions, Elastic Beanstalk doesn't natively support Pipenv or Pipfiles. If you use Pipenv to manage your application's dependencies, run the following command to generate a `requirements.txt` file.  

```bash
~/my-app$ pipenv lock -r > requirements.txt
```
To learn more, see [Generating a requirements.txt](https://pipenv.readthedocs.io/en/latest/advanced/#generating-a-requirements-txt) in the Pipenv documentation.

Elastic Beanstalk runs `pip install -r requirements.txt`, which installs every listed package. Keep development packages in a separate file. pip and Pipenv don't receive your [environment properties](create-deploy-python-container.md#create-deploy-python-custom-container-envprop). To configure pip, use an `/etc/pip.conf` file or options in `requirements.txt`, such as `--index-url`.

On AL2023 platform versions 4.15.0 and later, set the `EB_PYTHON_INSTALLER` [environment property](create-deploy-python-container.md#create-deploy-python-custom-container-envprop) to `uv` to install with `uv pip install -r requirements.txt` instead. uv receives your environment properties and secrets (for example, `UV_INDEX_URL`), but doesn't read `pip.conf`. See [Compatibility with pip](https://docs.astral.sh/uv/pip/compatibility/) in the uv documentation.

## Use Pipenv and `Pipfile`
<a name="python-configuration-requirements.pipenv"></a>

Pipenv is a modern Python packaging tool. It combines package installation with the creation and management of a dependency file and a virtualenv for your application. For more information, see [Pipenv: Python Dev Workflow for Humans](https://pipenv.readthedocs.io/en/latest/).

Pipenv maintains two files: 
+ `Pipfile` — This file contains various types of dependencies and requirements.
+ `Pipfile.lock` — This file contains a version snapshot that enables deterministic builds.

You can create these files on your development environment and include them in the top-level directory of the source bundle that you deploy to Elastic Beanstalk. For more information about these two files, see [Example Pipfile and Pipfile.lock](https://pipenv.pypa.io/en/latest/basics/#).



The following example uses Pipenv to install Django and the Django REST framework. These commands create the files `Pipfile` and `Pipfile.lock`.

```bash
~/my-app$ pipenv install django
~/my-app$ pipenv install djangorestframework
```

Elastic Beanstalk installs only the packages in the `[packages]` section. It doesn't install packages from the `[dev-packages]` section.

## Use uv with `pyproject.toml` and `uv.lock`
<a name="python-configuration-requirements.uv"></a>

uv is a Python package and project manager. It records your project's dependencies in `pyproject.toml`, and their resolved versions in `uv.lock`. For more information, see the [uv documentation](https://docs.astral.sh/uv/).

On AL2023 platform versions 4.15.0 and later, include both files in the top-level directory of your source bundle. Elastic Beanstalk installs the dependencies from the lock file into the environment's virtual environment. It runs **uv sync** with the following options.

```bash
uv sync --locked --inexact --no-install-project --no-editable --no-dev
```

The `--locked` and `--no-dev` options have the following effects:
+ `--locked` – uv doesn't update the lock file. If `uv.lock` is out of date with `pyproject.toml`, the deployment fails. To fix it, run **uv lock** and deploy again.
+ `--no-dev` – uv doesn't install the `dev` group. If you set the environment property `UV_DEV` or `UV_NO_DEV` to any value, Elastic Beanstalk doesn't add `--no-dev` and uv interprets the value. To install the `dev` group, set `UV_DEV` to `1`.

Elastic Beanstalk passes your environment properties and [secrets](AWSHowTo.secrets.md) to uv, so you can use uv environment variables such as `UV_INDEX_URL`, or `UV_INDEX_{{NAME}}_USERNAME` and `UV_INDEX_{{NAME}}_PASSWORD` for a private package index. Create `uv.lock` with the same index configuration that you set on the environment.

**Note**  
If your source bundle includes only one of `pyproject.toml` and `uv.lock`, Elastic Beanstalk doesn't install any dependencies. If your environment uses a [custom AMI](using-features.customenv.md) that you created from an earlier platform version, uv isn't installed on it. Create the AMI again from a current platform version.

## Precedence
<a name="python-configuration-requirements.precedence"></a>

If you include more than one of the requirements files described in this topic, Elastic Beanstalk uses just one of them. The following list shows the precedence, in descending order.

1. `requirements.txt` – `pip install -r requirements.txt` (or `uv pip install -r requirements.txt` if `EB_PYTHON_INSTALLER` is set to `uv`)

1. `Pipfile.lock` – `pipenv sync`

1. `Pipfile` – `pipenv install --skip-lock`

1. `pyproject.toml` and `uv.lock` (AL2023 platform versions 4.15.0 and later) – `uv sync`, as described in [Use uv with `pyproject.toml` and `uv.lock`](#python-configuration-requirements.uv)

If none of these files are found, Elastic Beanstalk doesn't install any application dependencies. If the installation fails, the deployment fails. For when this step runs and log locations, see [Instance deployment workflow](platforms-linux-extend.workflow.md).