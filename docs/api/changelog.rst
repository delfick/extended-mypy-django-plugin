.. _changelog:

Changelog
---------

.. _release-0.10.2:

0.10.2 - 4 December 2026

    * Make it possible to inject how we determine if a module is importable
    * Make it possible to make the `__version__` we set from the plugin provider only be the version of this
      library rather than all the hashes from the virtual dependencies (essentially disable dmypy support)

.. _release-0.10.1:

0.10.1 - 14 July 2026

    * Returned mypy and django-stubs to being optional dependencies

.. _release-0.10.0:

0.10.0 - 14 July 2026

    * Resolve incompatibility with mypy 2.2 by defining virtual dependency aliases with the
      ``type`` keyword.
    * This plugin is now mypy2.2+ and django-stubs 6.0.5+ only.

.. _release-0.9.1:

0.9.1 - 29 May 2026

    * Fixed ``hide_queryset_annotations`` to support django-stubs 6.0.1 and less specific
      value types

.. _release-0.9.0:

0.9.0 - 29 May 2026

    * Dropped support for mypy<2.1.0
    * Dropped support for python<3.13
    * Dropped support for django-stubs<6.0.5,django<6.0.5
    * Added ``extended_mypy_django_plugin.hide_queryset_annotations`` helper

.. _release-0.8.2:

0.8.2 - 2 December 2025
    * Small changes to be compatible with mypy 1.19
      (`#69 <https://github.com/delfick/extended-mypy-django-plugin/pull/69>`_
      and `#70 <https://github.com/delfick/extended-mypy-django-plugin/pull/70>`_)

.. _release-0.8.1:

0.8.1 - 2 June 2025

    * Dropped support for mypy<1.16.0
    * Virtual dependency reports now de-duplicate queryset unions

.. _release-0.8.0:

0.8.0 - 25 November 2024

    * Dropped support for django-stubs<5.1.1 and mypy<1.13.0

.. _release-0.7.2:

0.7.2 - 9 September 2024

    * Fix a bug where the virtual dependency for a module containing an abstract
      model wouldn't change if the concrete children changed in a way that
      didn't also result in changing the abstract model.

.. _release-0.7.1:

0.7.1 - 5 August 2024

    * The machinery this plugin uses for implementing mypy plugin hooks will now do less
      work unnecessarily instantiating classes.

.. _release-0.7.0:

0.7.0 - 8 July 2024

    * The ``Concrete.cast_as_concrete`` helper is now handled by a different mypy plugin
      hook. This lets the helper understand type vars and it lets it handle more
      complicated inputs.

      However it means that in methods when using it to override ``self`` and ``cls``
      that we can no longer override those variables. In these cases use a different
      variable name as the result.
    * Removed Concrete.type_var. Can use
      ``TypeVar("T_Model", bound=Concrete[Model])`` instead
    * Previous versions would create an implicit ``# type: ignore[return-value]`` on the
      return statement of methods/functions that returned a concrete annotation of a
      type var. This is no longer the case.
    * Removed the ability to annotate type vars

.. _release-0.6.4:

0.6.4 - 4 July 2024
    * Improved error messages when using ``Concrete.cast_as_concrete`` and ``Concrete.type_var``
    * Ensure that ``Concrete.type_var`` is only used in the module scope
    * Fixed a bug where it's possible for virtual dependency cleanup to try remove a file
      that doesn't exist
    * Various small cleanups

.. _release-0.6.3:

0.6.3 - 1 June 2024
    * Fixed a bug with resolving Concrete annotations at the module scope

.. _release-0.6.2:

0.6.2 - 27 June 2024
    * Make sure that mypy/dmypy clear caches when a new version of the plugin is installed.
    * Using ``Concrete.cast_as_concrete`` with something that isn't a NameExpr will give an explicit error
    * Some of the mypy specific code was cleaned up, but should remain functionally the same

.. _release-0.6.1:

0.6.1 - 26 June 2024
    * Fix bug where ``Concrete.type_var("T_Name", model.Name)`` wouldn't work because the plugin
      couldn't resolve ``model.Name``
    * Fix bug where untyped arguments in a function that returns a concrete type var would crash
      the plugin
    * Improved mypy performance by realising we can give drastically less additional deps for files

.. _release-0.6.0:

0.6.0 - 20 June 2024
    * The extra configuration now relies on the config using a ``$MYPY_CONFIG_FILE_DIR``
      marker rather than assuming the paths are relative to the configuration.
    * Removed the need to specify a script for determining django state
    * The plugin provider now takes in an object that will be used to determine django state
      and this is used for both the plugin itself and for what the determine state script was
      doing.
    * Fixed a bug where using a concrete annotation on a model where that model is defined would
      mean that additional concrete models are not seen when they are added

.. _release-0.5.5:

0.5.5 - 6 June 2024
    * Make it possible to restart dmypy if settings names/types change

.. _release-0.5.4:

0.5.4 - 4 June 2024
    * Will now check return types for methods and functions more thorouhgly
    * Will throw errors if a type guard is used with a concrete annotation that uses
      a type var (mypy plugin system is limited in a way that makes this impossible to implement)
    * The concrete annotations understand ``type[Annotation[inner]]`` and ``Annotation[type[inner]]``
      better now and will do the right thing
    * When an annotation would transform into a Union of one item, now it becomes that one item
    * Removed ``ConcreteQuerySet`` and made ``DefaultQuerySet`` take on that functionality
    * Concrete annotations now work with the Self type
    * Implemented Concrete.cast_as_concrete
    * Concrete.type_var can now take a forward reference to the model being represented
    * Implemented more scenarios where Concrete.type_var may be used
    * Handle failure of the script for determining the version without crashing dmypy

.. _release-0.5.3:

0.5.3 - 25 May 2024
    * Resolve Invalid cross-device link error when default temporary folder
      is on a different device to the scratch path.
    * Add a fix for a weird corner case in django-stubs where a certain pattern
      of changes after a previous dmypy run would crash dmypy

.. _release-0.5.2:

0.5.2 - 22 May 2024
    * Add more confidence get_function_hook doesn't steal from django-stubs

.. _release-0.5.1:

0.5.1 - 21 May 2024
    * Providing a return code of 2 from the installed_apps script will make dmypy not
      change version to cause a restart.
    * Changed the ``get_installed_apps`` setting to be ``determine_django_state``
    * Changed the name in pyproject.toml to use dashes instead of underscores

.. _release-0.5.0:

0.5.0 - 19 May 2024
    * ``Concrete``, ``ConcreteQuerySet``, ``DefaultQuerySet`` and ``Concrete.type_var``
    * Better support for running the plugin in the ``mypy`` daemon.
