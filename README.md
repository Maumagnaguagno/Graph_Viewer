# Graph Viewer
**Graph visualization tool**

This is a template to simplify graph visualization tool creation, converting a [DOT](https://www.graphviz.org/doc/info/lang.html) graph description to be client-rendered using [d3-graphviz](https://github.com/magjac/d3-graphviz).
The content of textarea ``input`` is used as data to be converted as a DOT input and to ``render`` a graph.
In this example the value of ``input`` is directly passed to ``dot`` and rendered.
There are already buttons to generate a new graph and to download the DOT and SVG elements.

Each generated description modifies the URL to simplify sharing.  
To load from a description encoded URL:

```
https://maumagnaguagno.github.io/Graph_Viewer?param=digraph%20%7Ba-%3Ec%7D
```

For visualization projects that follow this template, see:
- [Timeline](../../../Timeline)
- [HTN Plan Viewer](../../../HTN_Plan_Viewer)
- [Classical Plan Viewer](../../../Classical_Plan_Viewer)
- [PDDL Typing Viewer](../../../PDDL_Typing_Viewer)