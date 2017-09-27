# Welcome to the Region-Graph-Exploration wiki!

Let's get started right away.

## What Exactly is the Input?

The input to this region graph exploration platform is just a **collection of sets**. From this collection of sets, various scripts will find 'regions' within the set intersections. And through some choice from a variety of techniques, these regions are connected. The result is a graph whose vertices are the regions of the set intersections and whose edges represent some type of adjacency/relationship between regions. Like noted earlier, these edges can be determined through several different methods.

### How Should I Format My Input File?

Each line in the input file will represent a set. It is your choice whether or not you would like to provide a unique label to sets. If you do not provide one, a set on line number _N_ will be assigned id _N-1_ (zero indexed). Each line should have a space separated list of elements (or rather, element ID's). An example input file will be shown in the USAGE section.

****Tips****:
* Since we delimit on spaces, please ensure that element ID's do not contain white space.

### Do I Need to Provide Anything Else?

Yes, actually. Aside from providing the input file as a set on each line, you must also label each element with a unique identifier. For example, if our sets were text documents and our elements the words in the documents, you should have ready their IDs. Indeed, this implies that you know the entire element space (or [Universe](https://en.wikipedia.org/wiki/Universe_(mathematics))) a priori (which isn't actually difficult if you just union each set in your collection). In the following example, the first column represents a unique identifier and the second column the corresponding element.

```
0 "Hello"
1 "two words"  
2 {"complex": "dictionary"}
3 "foo"
```
All you need to do is make a new database in MongoDB and provide a collection named ``elements`` with at least the following fields (you may add more for your own use, but they will not be used in the platform):

```
{
    '_id': 'unique_identifier',
    'content': 'anything you want'
}
```
The ``content`` field can itself be another object, string, integer, whatever. Please ensure that the ``_id`` field is a string.

Optionally, you may also load into MongoDB your set metadata and set ids in a collection called ``sets``. While this collection won't be accessed on the platform, it may be beneficial to you, the end user, to quickly pull up data.

## Usage Example

Consider a set of students at a university. Each student plans to take some number of courses from the university's course catalog. Call these courses a student's study plan. The input file, say ``study_plan.txt`` may look like the following:

```
101 111 201 245 300
101 112 201 300 305 401
...
```
In this example, the first student takes a set of 5 courses and the second student takes a set of 6 courses. These students compose sets 0 and 1, respectively, and so forth. Alternatively, you could provide provide set IDs within the input file as such:

```
Alice >> 101 111 201 245 300
Bob >> 101 112 201 300 305 401
...
```
Note the delimiter `` >> ``.

### Creating the Region Graph

Using the ``create_region_graph.py`` script, we produce:
* ``regions``: set intersections (simplified)
* ``elem_associations``: a reverse map of ``element_id`` to list of ``set_id``'s that contain ``element_id``
* ``adjacency``: connections between regions

Up-to-date usage instructions for this particular script can be found using:

```
python scripts/create_region_graph.py -h
```
For our example, we'll go ahead and run:

```
python scripts/create_region_graph.py \
study_plan.txt study_plan \
--regions-connection next-highest-depth
```

Given these set of command-line arguments, the script will produce these files:

```
study_plan_adjacency.txt   // plain-text adjacency between where vertices are region_id's
study_plan_graph.gt        // the region graph in graph-tool file format
study_plan_regions.pkl     // mapping with data associated with each region
study_plan_elem_assoc.pkl  // reverse mapping of element_id to list of set_id's
```

### Creating the Hierarchy Tree

Using the ``create_tree.py`` script, we will produce a Hierarchical Partitioning Tree that effectively decomposes the input region graph into smaller pieces without loss of information regarding the original graph.

Up-to-date usage instructions for this particular script can be found using:

```
python scripts/create_tree.py -h
```
For our example, we'll go ahead and run:

```
python scripts/create_tree.py \
study_plan_graph.gt study_plan_tree \
--threshold 32
```

Given these set of command-line arguments, the script will produce these files:

```
study_plan_tree.pkl  // pickled Hierarchical Partitioning Tree
```

### Populating MongoDB

We now will populate our database with the newly computed regions. Our running example will use a database named ``study_plan``. At this point, our ``study_plan`` database already has a collection called ``elements`` as described above. Right now, our schema for databse ``study_plan`` is:

```
{
    'elements': {
                    '_id': __
                    'content': __
                }
}
```


To create the ``regions`` collection, run:

```
python scripts/mongo_populate_regions.py study_plan_regions.pkl study_plan
```

For information about the script, run with the ``-h`` flag.

We will also need to load the reverse element mapping contained in ``study_plan_elem_assoc.pkl`` into MongoDB. To do this, simply run:

```
python scripts/mongo_update_elements.py study_plan_elem_assoc.pkl study_plan
```

Please ensure that the ``elements`` collection is, indeed, present in the ``study_plan`` database.

We are now finished with the scripts. The schema should now look something like:

```
{
    'elements': {
                    '_id': ...,
                    'content': { ... }
                    'associations': [ ... ]
                },
    'regions': {
                   '_id': ...,
                   'depth': ...,
                   'size': ...,
                   'elements': { ... },
                   'sets': { ... }
               },
}
```

### Adding Graphs and Trees to the Platform

To have the your graph and hierarchy tree show up on the platform UI, you need to move the graph file, ``study_plan_graph.gt``, to the ``app/data/graphs/`` directory and the tree file, ``study_plan_tree.pkl``, to the ``app/data/trees/`` directory.

### Running Locally

We are ready to run. From the project root directory:

```
python run.py
```
and point your browser (tested on Firefox 50+ and Chrome only) to ``127.0.0.1:5000``.

Don't forget to turn on your MongoDB instance:

```
mongod
```
or
```
mongod --dbpath /path/to/db
```

**IMPORTANT**
At the module-level of `Database_Handlers.py` make a CODE CHANGE to set the database name to your database. This ideally should be done automatically via a flag at runtime, but is not implemented. It should look something like this:
```
db = client['study_plan']
elements_coll = db['elements']
regions_coll = db['regions']
```

## FAQ

### Is there a constraint on what I define my sets to represent?
No. What you choose to be a set is entirely up to you. For example, your sets could be a collection of text documents and the elements of those sets are words (or bigrams or trigrams or n-grams). Any metadata associated with a set is up to you to put into MongoDB; the platform itself only cares about the set IDs.

### Is there a constraint on what I define my elements to represent?
See above.

### How do I use this UI?
See the UI Usage wiki.

### Development
For explanations on code structure, development, known bugs, etc. visit the Development Wiki.