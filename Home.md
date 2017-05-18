## Discrete Optimal Search Library (DOSL): A template based C++ library for discrete optimal search

Welcome to the DOSL wiki! This page is under construction.

Quick Reference to the Members of the Two Main Class Templates Provided by DOSL:
-------------------------------------------------------------------------------

For ```AStar``` algorithm:

```C++
template <class nodeType, class costType=double>
class AStarNode
{
public:
    // ----------------------------------------------------------------------
    // Functions to be overwritten by user node type
    //      (need not be virtual since use is of only derived class members).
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
};
```
