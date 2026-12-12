OpenAPI
=======

Litestar has first class OpenAPI support offering the following features:

- Automatic `OpenAPI 3.1.0 Schema <https://spec.openapis.org/oas/v3.1.0>`_ generation, which is available as both YAML
  and JSON.
- Builtin support for static documentation site generation using several different libraries.
- Full configuration using pre-defined type-safe dataclasses.


Litestar includes a complete implementation of the `latest version of the OpenAPI specification <https://spec.openapis.org/oas/latest.html>`_
using Python dataclasses. This implementation is used as a basis for generating OpenAPI specs,
supporting :func:`~dataclasses.dataclass`, :class:`~typing.TypedDict`,
as well as Pydantic and msgspec models, and any 3rd party entities
for which a :ref:`plugin <plugins>` is implemented.

This is also highly configurable - and users can customize the OpenAPI spec in a variety of ways - ranging from passing
configuration globally to setting
:ref:`specific kwargs on route <usage/openapi/schema_generation:Configuring schema generation on a route handler>`
handler decorators.

.. _openapi-schema-files:

Serving the OpenAPI schema
--------------------------

The OpenAPI schema is served as files below the OpenAPI root path. The root path defaults to ``/schema`` and can be
changed with :attr:`OpenAPIConfig.path`. If a custom router is provided via
:attr:`OpenAPIConfig.openapi_router`, its path is used instead and ``OpenAPIConfig.path`` is ignored.

The following files are available:

- ``$openapi_path/openapi.json`` is always served. If none of the configured render plugins already serve
  ``/openapi.json``, Litestar adds a handler for it automatically. This is the machine-readable document consumed by
  most tools, including the built-in UI plugins.
- ``$openapi_path/openapi.yaml`` and ``$openapi_path/openapi.yml`` are served when
  :class:`YamlRenderPlugin <litestar.openapi.plugins.YamlRenderPlugin>` is included in
  :attr:`OpenAPIConfig.render_plugins` with its default paths. Rendering YAML requires the
  `PyYAML <https://pyyaml.org/wiki/PyYAMLDocumentation>`_ library, which can be installed with the
  ``litestar[yaml]`` package extra.

For example, with the default configuration the JSON schema is available at ``/schema/openapi.json``, while the
Scalar UI is served at ``/schema/scalar`` and at the root path, ``/schema/``.

These files can be imported into API clients and other tooling that consume OpenAPI documents, for example the
collection import feature of the `Scalar API client <https://github.com/scalar/scalar>`_:

.. code-block:: bash

    curl http://localhost:8000/schema/openapi.json

To serve the schema as YAML as well, add :class:`YamlRenderPlugin <litestar.openapi.plugins.YamlRenderPlugin>` to the
render plugins:

.. literalinclude:: /examples/openapi/plugins/yaml_simple.py
    :language: python
    :caption: Serving the schema as JSON and YAML with ``YamlRenderPlugin``

.. toctree::

    schema_generation
    ui_plugins
