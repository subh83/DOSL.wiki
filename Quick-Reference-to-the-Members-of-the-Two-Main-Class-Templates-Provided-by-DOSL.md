
### Exemplified using ```AStar``` algorithm:

The class template from which user-defined node should be derived:

```C++
template <class nodeType, class costType=double>
class AStarNode
{
public:
    typedef costType  CostType;
    typedef nodeType  NodeType;
    
    // -----------------------------------------------------
    // Functions to be overwritten by user node type
    //      (need not be virtual since calls are only on derived class instances).
    inline int getHashBin (void) { return (0); }
    inline void getSuccessors (std::vector<nodeType>* s, std::vector<CostType>* c) { }
    inline CostType getHeuristics (void) { return ((CostType)0.0); }
    inline bool bookmarkNode (void) { return (false); }
    inline bool stopsearch (void) { return (false); }
    // event handler
    void Event (unsigned int e) { }
    // printing
    inline void print (std::string head="", std::string tail="") {  _dosl_printf(_GREEN "%s (%x) %s" GREEN_, head.c_str(), this, tail.c_str()); }
    // Derived functions. Can also be directly overwritten.
    inline CostType getHeapKey (double subopEps) { return (G + (CostType)(subopEps*getHeuristics())); }
    
    // -----------------------------------------------------
    // other member functions not to be over-written by user...
};
```

The class template from which the main search problem class should be derived:

```C++
template <class nodeType, class costType=double>
class AStarProblem
{
public:
    typedef costType  CostType;
    typedef nodeType  NodeType;

    // -----------------------------------------------------
    // parameters for problem
    double SubopEps;
    
    // -----------------------------------------------------
    // Functions to be overwritten by user problem instance.
    //     If defined, these supersede node class' members.
    inline virtual unsigned int getHashBin (NodeType &n) { return (n.getHashBin()); }
    inline virtual void getSuccessors (NodeType &n, std::vector<NodeType>* const s, std::vector<CostType>* const c) { return (n.getSuccessors(s,c)); }
    inline virtual CostType getHeuristics (NodeType& n) { return (n.getHeuristics()); }
    inline virtual std::vector<NodeType> getStartNodes (void) { return (std::vector<NodeType>()); }
    inline virtual bool bookmarkNode (NodeType &n) { return (n.bookmarkNode()); }
    inline virtual bool stopsearch (NodeType &n) { return (n.stopsearch()); }
    // event handler
    inline virtual void nodeEvent (NodeType &n, unsigned int e) { n.Event(e); }
    // print
    inline virtual void print (NodeType &n, std::string head) { n.print(head); }
    // Derived functions. Can also be directly overwritten.
    inline virtual CostType getHeapKey (NodeType& n) { return (n.G + (CostType)(SubopEps*getHeuristics(n))); }
    
    // -----------------------------------------------------
    // used by the 'nodeEvent' member:
    enum nodeEventType {
        // Expanded: bit 0
            EXPANDED = 1,
        // Heap event: bits 1, 2
            HEAP = 2+4,
            PUSHED = 2, UPDATED = 4, POPPED = 2+4,
        // for compatibility with S-star
            UNEXPANDED = 0
    };
    
    // -----------------------------------------------------
    // other member functions not to be over-written by user...
};
```
