# Class `AStar::Node`

Template Declaration in DOSL:
```C++
template <class nodeType, class costType=double>  class AStar::Node;
```

**Use:** Derive user-defined node type from `AStar::Node` using [CRTP](https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern) template parameters.

*Example:*
```C++
class myNode : public AStar::template Node<myNode,int> { /* ... */ }
```
