# Xpublish

**Useful links:** [Installation](getting-started/installation) | [Source Repository](https://github.com/xpublish-community/xpublish/) | [Issue Tracker](https://github.com/xpublish-community/xpublish/issues) | [Q&A Support](https://github.com/xpublish-community/xpublish/discussions/categories/q-a?discussions_q=category%3AQ%26A+) | [Slack Channel](./ecosystem/index.md#slack)

```{include} ../../README.md
---
start-after: <!-- badges-start -->
end-before: <!-- badges-end -->
---
```

## Xpublish is

````{grid} 3

```{grid-item-card} A quick way to serve a single Xarray Dataset or DataTree over HTTP using FastAPI
:link: getting-started/tutorial/introduction
:link-type: doc

Get started with `ds.rest.serve()` or `dt.rest.serve()` to explore serving flat or hierarchical data with Xpublish
```

```{grid-item-card} An extendable core of a dataset server
:link: getting-started/why-xpublish
:link-type: doc

By building a server around Xarray's Dataset and DataTree types, we can build on top of the rapid progress of Xarray and the greater PyData ecosystem — including native support for hierarchical Zarr/Icechunk data.
```

```{grid-item-card} A community and ecosystem of plugins, servers, and their builders and users
:link: ecosystem/index
:link-type: doc

Explore the [Xpublish ecosystem](./ecosystem/index.md).
```

````

## I want to

- [Quickly serve a single dataset for my own use](getting-started/tutorial/introduction)
- Serve a collection of datasets with pre-configured server
- [Serve a hierarchical DataTree and navigate its groups over HTTP](getting-started/tutorial/datatrees)
- [Build plugins to serve datasets in new ways](getting-started/tutorial/dataset-router-plugin)
- [Connect to a new source of datasets](getting-started/tutorial/dataset-provider-plugin)
- [Migrate an existing server or plugin to the DataTree API](user-guide/migrating-to-datatree)
- [Discuss Xpublish with others](ecosystem/index.md#connect)

````{grid} 1 1 2 2
---
gutter: 2
---
```{grid-item-card} Getting started
:link: getting-started/index
:link-type: doc

New to _Xpublish_? Check out the getting started guides. They contain an introduction
to _Xpublish's_ main concepts.
```

```{grid-item-card} User guide
:link: user-guide/index
:link-type: doc

The user guide contains in-depth information on the key concepts of Xpublish
with useful background information and explanation.
```

```{grid-item-card} API Reference
:link: api/index
:link-type: doc

The reference guide contains a detailed description of the Xpublish API/
The reference describes how the methods work and which parameters can be used.
It assumes that you have an understanding of the key concepts.
```

```{grid-item-card} Developer guide
:link: contributing
:link-type: doc

Saw a typo in the documentation? Want to improve existing functionalities?
The contributing guidelines will guide you through the process of improving Xpublish.
```

````

## A quick intro

_You can run a short example application in a live session here:_ [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/xpublish-community/xpublish/master)

On the server-side, one or more datasets or DataTrees can be published using
the {class}`xpublish.Rest` class, the {attr}`xarray.Dataset.rest` accessor, or
the {attr}`xarray.DataTree.rest` accessor, e.g.,

```{include} ../../README.md
---
start-after: <!-- server-example-start -->
end-before: <!-- server-example-end -->
---
```

```{include} ../../README.md
---
start-after: <!-- client-example-start -->
end-before: <!-- client-example-end -->
---
```

```{toctree}
---
caption: Documentation Contents
hidden: true
maxdepth: 2
---
getting-started/index
user-guide/index
api/index
ecosystem/index
Contributing <contributing>
```

## Feedback

If you encounter any errors or problems with **Xpublish**, please open an issue
on [GitHub](http://github.com/xpublish-community/xpublish), or ask questions in [Github Discussions](https://github.com/xpublish-community/xpublish/discussions/categories/q-a?discussions_q=category%3AQ%26A+) or on our [Slack Channel](./ecosystem/index.md#slack).
