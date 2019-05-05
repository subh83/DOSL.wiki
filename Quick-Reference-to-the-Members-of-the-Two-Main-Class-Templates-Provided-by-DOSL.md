
### Full reference to the `AStar` class

The primary member functions in `AStar::Algorithm` class (and their default definition) that can be over-written by the user-derived search problem class:

```C++
class AStar {
public:
    declare_alg_name("AStar"); // macro from '_planner_bits'

    class LineageDataType
    {
    public:
        bool defined;
        int id, generation;
        
        LineageDataType () : defined(false) { }
        LineageDataType (int i, int g=0) : defined(true), id(i), generation(g) { }
        
        bool is_set (void) { return (defined); }
        LineageDataType next_generation(void) { LineageDataType ret(*this); ++(ret.generation); return (ret); }
    };

    
    enum DataClearingMode {
        // for nodes:
        CLEAR_NODE_SUCCESSORS = 1, // bit 0
        CLEAR_NODE_LINEAGE = 2, // bit 1
        CLEAR_NODE_DATA = 3,
        // search data
        CLEAR_NODES_HEAP = 4, // bit 2
        CLEAR_NODES_HASHTABLE = 8 // bit 3
    };
    
    // To be derived by user node type
    template <class NodeType, class _CostType=double> // CRTP
    class Node : public BinaryHeapElement
    {
    public:
        typedef _CostType  CostType;
        
        // Utility for looking up algorithm name:
        declare_alg_name("AStar"); // macro from '_planner_bits'
        
        // For keeping track of hash insertion (new node creation)
        bool post_hash_insert_initiated;
        
        // Node specific variables
        CostType f_score, g_score;
        bool expanded; // Whether in closed list or not
        LineageDataType lineage_data; // stores which start node the node came from
        
        // successors
        _DOSL_SMALL_MAP<NodeType*,CostType> successors;
        bool successors_created;
        
        // for reconstruction
        NodeType* came_from;
        
        // -------------------------------------
        // constructors
        Node() : post_hash_insert_initiated(false),
                      expanded(false), successors_created(false), came_from(NULL), lineage_data(LineageDataType()) { }
        
        void clear_search_data (unsigned int mode = CLEAR_NODE_SUCCESSORS) {
                    // to be used in getSuccessors. TODO: do this in copy constructor and operator== instead
            post_hash_insert_initiated = false; expanded = false; came_from = NULL;
            heap_pos = -1; g_score = (CostType)0.0; f_score = (CostType)0.0;
            if (mode & CLEAR_NODE_SUCCESSORS) { successors.clear(); successors_created = false; }
            if (mode & CLEAR_NODE_LINEAGE) lineage_data = LineageDataType();
        }
        
        // Define virtual functions of derived class
        inline CostType HeapKey() { return (f_score); }
        
        // ----------------------------------------------------------------------
        // Functions to be overwritten by user node type
        inline int getHashBin (void) { return (0); }
        bool operator==(const NodeType& n)
            { _dosl_default_fun_warn("'AStar::Node::operator==' OR 'AStar::Algorithm::equalTo'"); }
        inline void getSuccessors (std::vector<NodeType>* s, std::vector<CostType>* c)
            { _dosl_default_fun_warn("AStar::[Algorithm|Node]::getSuccessors"); }
        inline CostType getHeuristics (void) { return ((CostType)0.0); }
        inline bool bookmarkNode (void) { return (false); }
        inline bool stopSearch (void) { return (false); }
        #if _DOSL_EVENTHANDLER
        void nodeEvent (unsigned int e) { }
        #endif
        inline void print (std::string head="", std::string tail="") {
            _dosl_printf(_GREEN "%s (%x) %s" GREEN_, head.c_str(), this, tail.c_str());
        }
        // Derived functions. Can also be directly overwritten.
        inline CostType getHeapKey (double subopEps) { return (g_score + (CostType)(subopEps*getHeuristics())); }
    };


    template <class AlgDerived, class NodeType, class _CostType=double>  // CRTP
    class Algorithm
    {
    public:
        typedef _CostType  CostType;
        NodeType dummy_node; // forces compiler to generate code for the possibly template class 'NodeType'
        
        // Utility for looking up algorithm name:
        declare_alg_name("AStar"); // macro from '_planner_bits'
        
        // Constants
        #if _DOSL_EVENTHANDLER
        enum NodeEventType {
            // expanded: bit 0
                EXPANDED = 1,
            // Heap event: bits 1, 2
                HEAP = 2+4,
                PUSHED = 2, UPDATED = 4, POPPED = 2+4,
            // for compatibility with S-star
                UNEXPANDED = 0,
            // errors
                ERROR = 16 // error if bit 4 is on. bit 0-3 will then contain information about the error.
        };
        #endif
        
        // user definable parameters for problem
        double subopt_eps;
        
        // counters
        int expand_count;
        // only for verbode:
        int progress_show_interval;
        ChronoTimer timer;
        
        // Member variables
        std::vector<NodeType> start_nodes;
        std::vector<NodeType*> bookmarked_node_pointers;
        
        // =====================================================
        // Main search data containers.
        
        // ---------------------------
        // Node Hash
        
        FUNCTOR_BEGIN (NodeHasherFunc, AlgDerived) // declares 'data_p' of type AlgDerived*
            unsigned int operator()(NodeType& n) { return data_p->getHashBin(n); }
        FUNCTOR_END (node_hasher_instance) // instanciates Node_hasher
        
        FUNCTOR_BEGIN (NodeEqualToFunc, AlgDerived) // declares 'data_p' of type AlgDerived*
            bool operator()(NodeType& n1, NodeType& n2) { return data_p->equalTo(n1,n2); }
        FUNCTOR_END (node_equal_to_instance) // instanciates Node_equal_to
        
        typedef _DOSL_LARGE_UNORDERED_SET<NodeType, NodeHasherFunc, NodeEqualToFunc>  NodesSetType;
        std::shared_ptr<NodesSetType>  all_nodes_set_p;
        
        // ---------------------------
        // Heaps
        
        FUNCTOR_BEGIN (NodeKeyLessThanFunc, AlgDerived) // declares 'data_p' of type AlgDerived*
            bool operator()(NodeType*& np1, NodeType*& np2) { return (data_p->getHeapKey(*np1) < data_p->getHeapKey(*np2)); }
        FUNCTOR_END (node_key_less_than_instance) // instanciates Node_hasher
        
        typedef _DOSL_HEAP <NodeType*, NodeKeyLessThanFunc>  NodeHeapType;
        std::shared_ptr<NodeHeapType>  node_heap_p;
        
        // =====================================================
        // ---------------------------
        // Constructors and initiators
        Algorithm (AlgDerived* shared_instance_p = NULL) : _this (static_cast<AlgDerived*>(this))
        {
            // Copy pointers to containers
            if (shared_instance_p)
                all_nodes_set_p = shared_instance_p->all_nodes_set_p;
            else {
                node_hasher_instance = NodeHasherFunc (_this);
                node_equal_to_instance = NodeEqualToFunc (_this);
                all_nodes_set_p = std::shared_ptr<NodesSetType>(new NodesSetType(4096, node_hasher_instance, node_equal_to_instance) );
            }
            
            if (shared_instance_p)
                node_heap_p = shared_instance_p->node_heap_p;
            else {
                node_key_less_than_instance = NodeKeyLessThanFunc (_this);
                node_heap_p = std::shared_ptr<NodeHeapType>(new NodeHeapType(node_key_less_than_instance) );
            }
            
            subopt_eps = 1.0;
            progress_show_interval = 10000;
        }
        
        // ---------------------------
        // Main search functions
        void search (void);
        void clear (unsigned int mode = CLEAR_NODE_DATA | CLEAR_NODES_HEAP);
        
        // Functions for reading paths to arbitrary nodes
        std::vector < std::unordered_map <NodeType*, CostType> > reconstruct_weighted_pointer_path (NodeType n); // for compatibility with SStar
        std::vector<NodeType*> reconstruct_pointer_path (NodeType n);
        // access other node data
        inline NodeType* get_node_pointer (NodeType n) { return (all_nodes_set_p->get(n)); }
        inline CostType get_costs_to_nodes (NodeType n) { return (all_nodes_set_p->get(n)->g_score); }
        // bookmark nodes
        inline std::vector<NodeType*> get_bookmark_node_pointers (void) { return (bookmarked_node_pointers); }
        
        // =====================================================
        // -----------------------------------------------------
        // functions to be overwritten by user problem instance. Should be called with "_this->"
        // Also in node class
        unsigned int getHashBin (NodeType &n) { return (n.getHashBin()); }
        bool equalTo (NodeType &n1, NodeType &n2) { return (n1==n2); }
        void getSuccessors (NodeType &n, std::vector<NodeType>* const s, std::vector<CostType>* const c) 
                                            { return (n.getSuccessors(s,c)); }
        inline CostType getHeuristics (NodeType& n) { return (n.getHeuristics()); }
        inline std::vector<NodeType> getStartNodes (void)
            { _dosl_default_fun_warn("AStar::Algorithm::getStartNodes"); return (std::vector<NodeType>()); }
        inline bool bookmarkNode (NodeType &n) { return (n.bookmarkNode()); }
        inline bool stopSearch (NodeType &n) { return (n.stopSearch()); }
        #if _DOSL_EVENTHANDLER
        inline void nodeEvent (NodeType &n, unsigned int e) { n.nodeEvent(e); }
        #endif
        inline virtual void print (NodeType &n, std::string head) { n.print(head); }
        // Derived functions. Can also be directly overwritten.
        CostType getHeapKey (NodeType& n) { return (n.g_score + (CostType)(subopt_eps * _this->getHeuristics(n))); }
        
        // -------------------------------------------------
    private:
        AlgDerived* _this;
        
        // Derived and helper functions
        void generate_successors (NodeType* node_in_hash_p);
        
        // Temporary variables
        std::vector<NodeType> this_successors;
        std::vector<CostType> this_transition_costs;
        int a;
        
        // Preventing making copies of an instance of the search class
        Algorithm (const Algorithm& alg);
        Algorithm& operator=(const Algorithm& alg);
    };

};
```
