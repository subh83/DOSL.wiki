***

## Class `AStar::Node`
Template Declared by DOSL:
```C++
template <class nodeType, class costType=double>  class AStar::Node;
```

**Use:** Derive user-defined node type from `AStar::Node<>` using [CRTP](https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern) template parameters.

*Example:*
```C++
class userDefinedNode : public AStar::Node <userDefinedNode,int> { /* (user code) */ }
```

### Functions to be Overwritten
`AStar::Node<>` contains declaration of member functions that can or should be overwritten by the user-defined node type:

**Functions that Should be Defined in user-defined node type:**
```C++
bool userDefinedNode::operator==(const userDefinedNode& n) const;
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
class userSearchProblemClass : public AStar::Algorithm <userDefinedNode,int> { /* (user code) */ }
```

