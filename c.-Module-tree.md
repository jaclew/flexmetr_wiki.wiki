The tree-module is used to prune and collapse phylogenetic trees. Pruning can be done based on distance and metadata. Branch-nodes with >2 leaf-nodes can be collapsed based on distance and can use metadata to avoid collapsing leaf-nodes that have different classifications. Disclaimer: the input tree below was generated using mash-tree, providing a rough phylogeny with limited accuracy.

# Prune and collapse based on distance
* Collapse tree based on distance:
```
tree.py --input test_genomes.dnd --prune 0.05
```

* Collapse tree based on distance and collapse nodes:
```
tree.py --input test_genomes.dnd --prune 0.05 --collapse
```

> ![image](https://github.com/jaclew/flexmetr_wiki/assets/42406523/eb12133e-3de6-4fa5-b4f7-66268216ab66)\
> Phylogenetic trees showing the raw tree (left), the pruned tree (middle), and collapsed tree (right)

# Prune and collapse based on metadata
In this example, metadata will be used to collapse the tree. The accession nodes will be annotated using `assign` to help visualisation.

* Display the raw tree as family_genus_species_accession-number:
```
tree.py --input test_genomes.dnd | assign.py --input - --metadata_file metadata.tsv --columns "#family_#genus_#species_#accession"
```

* Prune tree based on genus
```
tree.py --input test_genomes.dnd --metadata_file metadata.tsv --column genus | assign.py --input - --metadata_file metadata.tsv --columns "#family_#genus_#species_#accession"

```

* Collapse tree
```
tree.py --input test_genomes.dnd --metadata_file metadata.tsv --column genus --collapse | assign.py --input - --metadata_file metadata.tsv --columns "#family_#genus_#species_#accession"
```

> ![image](https://github.com/jaclew/flexmetr_wiki/assets/42406523/a06f2cb2-b86a-419f-8271-2b96a7cd2c4c)\
> Phylogenetic trees showing raw (left) and pruned tree (right)

> ![image](https://github.com/jaclew/flexmetr_wiki/assets/42406523/31770086-9d98-4176-a9be-1f37ceaca139)\
> The final collapsed tree

