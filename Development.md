## The Moving Parts

### User Interface

The UI is written mostly in plain JavaScript (with the help of jQuery). The network visualizations are done using [Vis.js](http://visjs.org/docs/network/). Why Vis.js instead of, say, D3.js? Vis.js offered many useful operations out of the box and offered a very easy-to-use network-centric API.

### Backend

The backend is written in Python. We use [Flask](http://flask.pocoo.org/) as the web framework. Both the graph preprocessing (e.g. computing the Hierarchy Tree) and UI endpoints that require on-the-fly computations use [https://graph-tool.skewed.de/](https://graph-tool.skewed.de/), a powerful Python graph library.

The project structure follows the typical Flask paradigm  [as defined here](http://exploreflask.com/en/latest/organizing.html)

### Net Clustering

Clustering graph views uses a technique called `Net Clustering`. This portion of the project is written in C++ and a separate repo can be found here: [Net Clustering](https://github.com/KirtimanS/Net-Clustering)

## Functional Documentation

All `.py` files have docstrings or help menus where deemed necessary. Run the following to view docstrings:

```pydoc <name_of_file>.py```

## Known Bugs

TODO