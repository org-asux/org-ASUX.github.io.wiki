In 100% Java mode, do you prefer `java.util.Map` over the `org.yaml.snakeyaml.nodes.Node` classes?

In 100% Java mode, then .. Use the "`--collectionsImpl`"  command-line option,  and switch to `org.ASUX.YAML.CollectionsImpl` instead of `org.ASUX.YAML.NodeImpl` (in above section).

FYI: `CollectionsImpl` is based on `java.util.Map`, and leverages EsotericSoftware.com's YAMLBEANS library.

Attention: `CollectionsImpl` requires Java-classes in your path, to handle `!` &nbsp;&nbsp;  `&`  and other special characters in YAML-files.
