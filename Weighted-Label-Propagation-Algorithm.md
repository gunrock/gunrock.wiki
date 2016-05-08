Overview
========

Label propagation algorithm can be served as a way to detect communities in a directed/undirected graph. In a traditional label propagation algorithm, each node chooses the label occurring with the highest frequency among its neighbor list. This operation is very difficult to implement in parallel on the GPU. Instead, we use weighted label propagation, which assigns the label of the neighbor node that connects with the source node with the largest weighted edge.

Edge Weight Assign
==================

edge weight can be assigned using the following equation:

weight(e(s,d)) = tc_count(e(s,d))/ sum_{k \in neighbor(s)} tc_count(e(s,k))

tc_count(e) is the number of triangles with one edge as e. This can be acquired by running a triangle counting and keep the tc_count for each edge, then do reduce by key according to source node ID.

Per-Vertex and Per-Edge Data
============================

`// per-vertex`

`label[vid] = vid // result community label (starting with vid)`

`reduced_vid[vid] = GR_INVALID_NODE_VAL //initialized as invalid`

`// per-edge`

`weight[eid] = compute_edge_weight() // pre-compute edge weights`

Functor and Operator
====================
The algorithm uses an advance with reduce_by_key and a parallel compute:

Advance: reduce_op is argmax of edge weight, key is vertex ID.
{Cond,Apply}Edge both default one (keep all edges)

Compute Apply code (for all vertices):

`if (label[vid] != label[reduced_vid[vid]])`

`label[vid] = label[reduced_vid[vid]]`

Stop Condition
==============

reached max step or all labels are stable. This is the same as Pagerank.

Enactor
=======

`f = Frontier.Init(All_Edges)`

`while (!all_label_stable && iteration < max_step)`

`{`

  `Advance_with_Reduce(f, f_out)`

  `Compute(f_out)`

`}`


