## The Moving Parts

### User Interface
The UI is written mostly in plain JavaScript (with the help of jQuery). The network visualizations are done using [Vis.js](http://visjs.org/docs/network/). Why Vis.js instead of, say, D3.js? Vis.js offered many useful operations out of the box and offered a very easy-to-use network-centric API.

### Backend
The backend is written in Python. We use [Flask](http://flask.pocoo.org/) as the web framework. Both the graph preprocessing (e.g. computing the Hierarchy Tree) and UI endpoints that require on-the-fly computations use [https://graph-tool.skewed.de/](https://graph-tool.skewed.de/), a powerful Python graph library.