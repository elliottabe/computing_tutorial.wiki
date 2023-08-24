# Per-user software installation

**Author:** Modified by Elliott Abe, Originally written by Takafumi Arakaki

It is handy if you know how to install software without system administrator privilege since:

- You can install whatever you want in any places. It is useful in particular at HPC machines in which you don't have the root access.
- You can fix the version of software you are using.  It makes your science reproducible.
- Avoid trouble like "My simulation stopped working when the system administrator update the package!"
- More advanced usage is to change software versions per project.  You can use new features in newer version of the library in a new project while safely continuing to use older known-to-work version of the library in a old project.  Such per-project works by creating isolated **environment** (or **virtual environment**).


Unfortunately, there is no single best solution at the moment for installing scientific software.  My general recommendation is (see blow for the details):

1. If you need to use multiple languages, use Conda.
2. If you use only Python and only need a small set of simple Python packages, use `pip install --user PACKAGES`.
3. If you need to use complex Python packages with binary dependencies like TensorFlow, use Conda.
4. If you want fast Python numerics, use Conda.  Numpy in Conda uses Intel's Math Kernel Library (MKL) which is super fast even for simple dot product (`numpy.dot`).


**[WARNING]**
Do NOT run the commands mentioned below with `sudo`.  See [Software installation](https://github.com/elliottabe/computing_tutorial/wiki#software-installation).

## Programming language agnostic package mangers

### Conda (Anaconda)

[Conda](https://conda.io/docs/) is a multi-platform package manager designed to be used for per-user installation.  It is written in Python but can be used for any languages such as Julia, R, C, C++, Fortran and more.  [Anaconda](https://www.anaconda.com/) is a large set of software bundled with Conda.

#### Which installer to use?

[Miniconda](https://conda.io/miniconda.html) is a minimal set of software including Conda.  The only difference to Anaconda installer is that the default set of software is small.  Since most of software packages in the Anaconda installer are not used and it takes time to upgrading a lot of software packages, I recommend using Miniconda.  It is especially the case in HPC machines in which your `$HOME` is network based file system which is very slow in general.  It also saves disk space so maybe is good for some laptops.

#### Example installation steps

```sh
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```

#### Resources

Anaconda and Miniconda can be downloaded here:

- [Download Anaconda Now! | Continuum](https://www.anaconda.com/download#downloads)
- [Miniconda — Conda](https://conda.io/miniconda.html)

Above pages include install instruction.  Also, take a look at their documentations:

- [Intro to conda — Conda documentation](https://conda.io/docs/intro.html)
- [Anaconda | Continuum Analytics: Documentation](https://docs.continuum.io/anaconda/)

In particular, see the usage of `conda create` for how to create an isolated environment:

- [Managing environments — Conda documentation](https://conda.io/docs/using/envs.html)

Although conda can install many software packages, it does not cover all Python packages out there.  In this case, you may need to install Python packages using `pip`, the Python package manager.  See below for how to combine `conda` and `pip`.


## Package mangers for Python

#### `pip`

[`pip`](https://pip.pypa.io) is the package manger for Python.  In principle, `pip install <PACKAGE>` installs a Python package.  However, since it tries to install in a system directory by default (although it's not the case in Ubuntu...; see below), you need to instruct where the package has to be installed for per-user installation.

The simplest way is to use `pip install --user <PACKAGE>`.  You can also use `pip` either with `virtualenv` or with `conda` environment for per-project (isolated environment) use-case.  See below for detail.


#### General tips

Since there can be many installations of `pip`, it is always a good idea to check which Python is associated with the `pip` command you are using.

A general way to check the location command is `which`.  For example, `which pip` may print...
```console
$ which pip                    # if pip is system's pip
/usr/bin/pip
$ which pip                    # if pip is coming from Miniconda3
/home/<USERNAME>/miniconda3/bin/pip
$ which pip                    # if pip is coming from environment <ENV>
/home/<USERNAME>/miniconda3/envs/<ENV>/bin/pip
```

A more detailed `pip`-specific information can be found via `pip --version`
```console
$ pip --version                # if pip is system's pip
pip 8.1.1 from /usr/lib/python2.7/dist-packages (python 2.7)
$ pip --version                # if pip is coming from Miniconda3
pip 9.0.1 from /home/<USERNAME>/miniconda3/lib/python3.6/site-packages (python 3.6)
$ pip --version                # if pip is coming from environment <ENV>
pip 9.0.1 from /home/<USERNAME>/miniconda3/envs/<ENV>/lib/python3.6/site-packages (python 3.6)
```

#### `pip install --user <PACKAGE>`

(Since [Ubuntu patches `pip`](https://launchpad.net/ubuntu/+source/python-pip/1.5.6-4ubuntu1), `pip install <PACKAGE>` is equivalent to `pip install --user <PACKAGE>` in Ubuntu.)

The option `--user` to `pip install` instructs `pip` to install the package into per-user directory (to be more precise, in `~/.local/`).  Then this package is importable by the Python version returned by `pip --version` (usually Python 2.7 in stability oriented OSes like Ubuntu).  If command `pip3` is available then `pip3 install --user <PACKAGE>` installs the package for `python3`.

##### Ugly details

If the installed package comes with command line programs, they are installed into `~/.local/bin`.  If you want to use those programs, you need to make sure that `echo $PATH` prints that path.  In Ubuntu, it is configured in default `~/.profile` so you don't need to do anything.


#### Using `pip` in Conda environment

(Note that it's better to install a package via `conda install` in general if it's available via conda.  You can check it by `conda search`.)

You can use `pip` once you create an isolated Conda environment using [`conda create`](https://conda.io/docs/using/envs.html).  You just have to run `pip install <PACKAGE>` **after** you run `source activate <ENV>` (and make sure to **not** add `--user`).

##### Ugly details

To be honest, there was a lie.  You *can* use `pip install` even with Conda's default `pip` (i.e., in case `which pip` prints, e.g., `/home/<USERNAME>/miniconda3/bin/pip`) without making an isolated environment.  However, since usually it's not a good idea to mix two kinds of package managing system, I highly discourage using it without isolating an environment.  I'd say it's OK to use this "hack" in an isolated environment since you can safely remove an environment and recreate it.

### `virtualenv` (virtual environment)

[`virtualenv`](https://virtualenv.pypa.io/en/stable/) is a command line tool to create isolated Python environments.  It is very useful in Python development (especially when used via [tox](https://tox.readthedocs.io/en/latest/)) but using `conda create` usually can cover its use-case.  It is worth mentioning that "virtual environment" in Python development usually means `virtualenv` (or `venv` which is more-or-less the same).  So, avoid information related to them when you are for searching something about `conda create`.
