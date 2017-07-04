***

## Class `AStar::Node`
Template Declared by DOSL:
```C++
template <class nodeType, class costType=double>  class AStar::Node;
```

**Use:** Derive user-defined node type from `AStar::Node<>` using [CRTP](https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern) template parameters.

*Example:*
```C++
class userDefinedNode : public AStar::Node <userDefinedNode,int>
{ /* (user code) */ }
```

### Functions to be Overwritten
`AStar::Node<>` contains declaration of member functions that can or should be overwritten by the derived user-defined node type. These functions are used by DOSL.

**Functions that should be defined in the derived user-defined node type:**

* `operator==` give the recipe for comparing two instances of the user-defined node type:
```C++
bool userDefinedNode::operator==(const userDefinedNode& n) const;
```

* An efficient hash function for the node is desired, but not necessary:
```C++
int userDefinedNode::getHashBin (void); // optional, but highly recommended.
```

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

### Functions to be Overwritten
`AStar::Algorithm<>` contains declaration of member functions that can or should be overwritten by the derived user-defined class. These functions are used by DOSL.

**Functions that should be defined in the derived user-defined search class:**

In the prototypes below, `CostType` is the second template parameter used with `AStar::Algorithm<>` or `AStar::Node<>`.

* `getSuccessors` should describe the structure of the graph. It takes in a node, `n` and generates the successors of that node (the vector pointer `s`) and the costs/lengths of edges connecting to those:
```C++
void userSearchProblemClass::getSuccessors (userDefinedNode &n, std::vector<userDefinedNode>* const s, std::vector<CostType>* const c);
```

* `getStartNodes` should return a vector of nodes with which the algorithm should start the search:
```C++
std::vector<userDefinedNode> userSearchProblemClass::getStartNodes (void);
```
