# Python API Reference

The functions below are the pure-Python helpers of the `itk` package,
generated from the docstrings of the latest `itk-core` release on PyPI.
Wrapped C++ classes, such as `itk.Image` or `itk.MedianImageFilter`, are
documented in the
[Doxygen API reference](https://docs.itk.org/projects/doxygen/en/stable/index.html);
see the [Python quick start](python_quick_start.md) for how they are used
from Python.

Most snake_case functions also have a CamelCase alias, for example
`itk.GetArrayFromImage` for `itk.array_from_image`.

## Input and output

```{eval-rst}
.. autofunction:: itk.imread
.. autofunction:: itk.imwrite
.. autofunction:: itk.meshread
.. autofunction:: itk.meshwrite
.. autofunction:: itk.transformread
.. autofunction:: itk.transformwrite
```

## NumPy arrays

```{eval-rst}
.. autofunction:: itk.array_from_image
.. autofunction:: itk.array_view_from_image
.. autofunction:: itk.image_from_array
.. autofunction:: itk.image_view_from_array
.. autofunction:: itk.array_from_vector_container
.. autofunction:: itk.array_view_from_vector_container
.. autofunction:: itk.vector_container_from_array
.. autofunction:: itk.array_from_matrix
.. autofunction:: itk.matrix_from_array
.. autofunction:: itk.array_from_vnl_vector
.. autofunction:: itk.array_view_from_vnl_vector
.. autofunction:: itk.vnl_vector_from_array
.. autofunction:: itk.array_from_vnl_matrix
.. autofunction:: itk.array_view_from_vnl_matrix
.. autofunction:: itk.vnl_matrix_from_array
```

## Python dictionaries

```{eval-rst}
.. autofunction:: itk.dict_from_image
.. autofunction:: itk.image_from_dict
.. autofunction:: itk.dict_from_mesh
.. autofunction:: itk.mesh_from_dict
.. autofunction:: itk.dict_from_pointset
.. autofunction:: itk.pointset_from_dict
.. autofunction:: itk.dict_from_polyline
.. autofunction:: itk.polyline_from_dict
.. autofunction:: itk.dict_from_transform
.. autofunction:: itk.transform_from_dict
```

## Other libraries

```{eval-rst}
.. autofunction:: itk.xarray_from_image
.. autofunction:: itk.image_from_xarray
.. autofunction:: itk.vtk_image_from_image
.. autofunction:: itk.image_from_vtk_image
```

## Image information

```{eval-rst}
.. autofunction:: itk.size
.. autofunction:: itk.physical_size
.. autofunction:: itk.spacing
.. autofunction:: itk.origin
.. autofunction:: itk.index
.. autofunction:: itk.region
.. autofunction:: itk.image_intensity_min_max
```

## Types and templates

```{eval-rst}
.. autofunction:: itk.template
.. autofunction:: itk.class_
.. autofunction:: itk.ctype
.. autofunction:: itk.python_type
.. autofunction:: itk.down_cast
.. autofunction:: itk.search
.. autoclass:: itk.templated_class
.. autoexception:: itk.TemplateTypeError
```

## Pipelines and threads

```{eval-rst}
.. autofunction:: itk.output
.. autofunction:: itk.set_inputs
.. autoclass:: itk.pipeline
   :members:
.. autoclass:: itk.auto_pipeline
.. autofunction:: itk.set_nthreads
.. autofunction:: itk.get_nthreads
.. autofunction:: itk.echo
```
