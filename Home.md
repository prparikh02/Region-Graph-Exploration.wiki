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

The first thing we want to do is create the REGION GRAPH.

## FAQ

### Is there a constraint on what I define my sets to represent?
No. What you choose to be a set is entirely up to you. For example, your sets could be a collection of text documents and the elements of those sets are words (or bigrams or trigrams or n-grams). Any metadata associated with a set is up to you to put into MongoDB; the platform itself only cares about the set IDs.

### Is there a constraint on what I define my elements to represent?
See above.