## Use

### settings.py
```python
INSTALLED_APPS = [
    ...,
    "django_sidekit"
]

REST_FRAMEWORK = {
    ...,
    "DEFAULT_FILTER_BACKENDS": ["django_sidekit.filters.ModelFilter"],
}
```

## Contributor

### Build package

```shell
python -m build
```
