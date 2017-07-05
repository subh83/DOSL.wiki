***
For the `AStar` search algorithm, DOSL provides two class templates: `AStar::Node<>` and `AStar::Algorithm<>`. The declarations are as follows:
```C++
template <class nodeType, class costType=double>  class AStar::Node;
template <class nodeType, class costType=double>  class AStar::Algorithm;
```
In order to use DOSL, a user needs to define two classes: _i._ A class describing a node (vertex) type, and, _ii._ a class describing the complete search problem. A user-defined node type should derive from the `AStar::Node<>` template, while the user-defined search problem class should derive from the `AStar::Algorithm<>` template. For example,
```C++
class userNodeClass : public AStar::Node <userNodeClass, int>
{ /* (user code) */ }

class userSearchProblemClass : public AStar::Algorithm <userNodeClass, int>
{ /* (user code) */ }
```
In either of the templates, `AStar::Node<>` or `AStar::Algorithm<>`, the first template parameter is the user-defined node class, while the second parameter is the type of the cost (usually a number type like integer of a floating-point type).

Note how in the declaration of the declaration of the user-defined node class the first template parameter is the name of the class itself which is being declared. This syntax is known as a [Curiously Recurring Template Pattern (CRTP)](https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern), and although it looks strange, it is a valid C++ semantic.

Inside the user-defined node class and the user-defined search problem class, the user needs to define some specific functions that give DOSL information about the problem such as structure of the graph, cost of edges, etc. Below we list the members of each of these classes that should or can be defined inside each of these user-defined classes, along with brief explanation for each:

### Member Functions to be Defined in User-defined Derived Node Class

```C++
/* Required (the user-defined node class should define the following): */
bool operator==(const userDefinedNode& n) const;

/* Optional if defined in user-defined search problem class (superseded 
   by homonymous members of user-defined search problem class, if defined): */
int getHashBin (void); // <- recommended here than in the search problem class
void getSuccessors (std::vector<nodeType>* s, std::vector<CostType>* c);

/* Optional (superseded by homonymous members of user-defined search
   problem class, if defined): */
CostType getHeuristics (void);
CostType getHeapKey (double subopEps);
bool stopSearch (void);
bool bookmarkNode (void);
void nodeEvent (unsigned int e);
void print (std::string head, std::string tail);
```

### Member Functions to be Defined in User-defined Derived Search Problem Class

```C++
/* Required: */
std::vector<NodeType> getStartNodes (void);

/* All the following members, if defined, supersedes any homonymous 
   members in the user-defined node class. */

/* Required, if not defined as a member of the user-defined node class: */
void getSuccessors (NodeType &n, std::vector<NodeType>* const s, std::vector<CostType>* const c);

/* Highly recommended, if not defined as a member of the user-defined node class: */
int getHashBin (NodeType &n);

/* Optional: */
CostType getHeuristics (NodeType& n);
CostType getHeapKey (NodeType& n);
bool stopSearch (NodeType &n);
bool bookmarkNode (NodeType &n);
void nodeEvent (NodeType &n, unsigned int e);
void print (NodeType &n, std::string head);
```


***

**Use:** Derive user-defined node type from `AStar::Node<>` using [CRTP](https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern) template parameters.

*Example:*
```C++
class userDefinedNode : public AStar::Node <userDefinedNode,int>
{ /* (user code) */ }
```

### Member Functions to be Overwritten in User-defined Derived Node Type
`AStar::Node<>` contains declaration of member functions that can or should be overwritten by the derived user-defined node type. These functions are used by DOSL.

* **(Required)** `operator==` gives the recipe for comparing two instances of the user-defined node type:
   ```C++
   bool operator==(const userDefinedNode& n) const;
   ```

* **(Recommended)** `getHashBin` should compute an efficient hash function for the node:
   ```C++
   int getHashBin (void);
   ```
// Required:
bool operator==(const userDefinedNode& n) const;

// Recommended (superseded by members of AStar::Algorithm<>, if defined in ):
int getHashBin (void);

void getSuccessors (std::vector<nodeType>* s, std::vector<CostType>* c);

CostType getHeuristics (void);

bool stopSearch (void);

Event (unsigned int e);

CostType getHeapKey (double subopEps);


***

## Class `AStar::Algorithm`
Template Declared by DOSL:
```C++
template <class nodeType, class costType=double>  class AStar::Algorithm;
```

**Use:** Derive user-defined search class from `AStar::Algorithm<>`..

*Example:*
```C++
class userSearchProblemClass : public AStar::Algorithm <userDefinedNode,int>
{ /* (user code) */ }
```

### Member Functions to be Overwritten in User-defined Derived Search Class
`AStar::Algorithm<>` contains declaration of (virtual) member functions that can or should be overwritten by the derived user-defined search class. These functions are used by DOSL.

_[In the prototypes below, `CostType` is the second template parameter used with `AStar::Algorithm<>` or `AStar::Node<>`.]_

* **(Required)** `getSuccessors` should describe the local structure of the graph for a given node. It takes in a node, `n` and should generate the successors of that node (the vector pointer `s`) and the costs/lengths of edges connecting to those:
   ```C++
   void getSuccessors (userDefinedNode &n, std::vector<userDefinedNode>* const s, std::vector<CostType>* const c);
   ```
   In implementation of `getSuccessors`, assume that `*s` and `*c` are empty vectors.

* **(Required)** `getStartNodes` should return a vector of nodes with which the algorithm should start the search:
   ```C++
   std::vector<userDefinedNode> getStartNodes (void);
   ```

* **(Optional)** `stopSearch` should return true when it is intended to stop the search. The input `n` is the node being expanded by the algorithm:
   ```C++
   bool stopSearch (userDefinedNode &n);
   ```
   If `stopSearch` is not defined, the search will continue until the heap (open list) is empty.

* **(Optional)** `getHeuristics` returns the heuristics or `getHeapKey` returns the heap (open list) key:
   ```C++
   CostType getHeuristics (userDefinedNode& n);
   CostType getHeapKey (userDefinedNode& n);
   ```
   If neither is not defined, a zero heuristics will be used.
