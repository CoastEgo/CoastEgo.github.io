---
title: Software
description: "Open-source tools for modeling gravitational microlensing events."
---

## microlux

I develop `microlux`, an open-source Python package for computing binary microlensing light curves and their derivatives with JAX. Its adaptive contour integration algorithm controls numerical errors in both the magnification and its gradients.

[Quick start](https://haibinren.com/microlux/quick-start/) · [Documentation](https://haibinren.com/microlux/) · [GitHub](https://github.com/CoastEgo/microlux)

```sh
pip install microlux
```

### Modeling a real event

The [KB-19-0371 example](https://haibinren.com/microlux/example/KB0371/) walks through fitting an observed light curve. For the numerical method and its accuracy tests, see the [microlux paper](/works/microlux/).
