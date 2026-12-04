# Mermaid

## Learning Objective

Understand how Mermaid can be used to create diagrams from text and visualise technical structures, processes and relationships.

## Understanding Mermaid

[Mermaid](https://github.com/CodeJou/glossary/blob/main/entries/M.md#mermaid) is a text-based diagramming language that allows users to create diagrams without drawing them manually.
It can be integrated into Markdown documents on GitHub, making it particularly useful for technical documentation.

## Understanding Mermaid Syntax

Mermaid uses a specific [syntax](https://github.com/CodeJou/glossary/blob/main/entries/S.md#syntax) to describe diagrams.
The basic elements of a [flowchart](https://github.com/CodeJou/glossary/blob/main/entries/F.md#flowchart) include:

- **[Nodes](https://github.com/CodeJou/glossary/blob/main/entries/N.md#node):** Individual elements within a diagram.
- **[Edges](https://github.com/CodeJou/glossary/blob/main/entries/E.md#edge):** Connections between nodes.
- **Labels:** Text displayed within or alongside diagram elements.
- **Direction:** The orientation of the diagram.
- **Subgraphs:** Groups of related elements within a diagram.

The process of converting the text-based description into a graphical representation is called [rendering](https://github.com/CodeJou/glossary/blob/main/entries/R.md#rendering).

## Creating a Flowchart

The following example demonstrates the basic structure of a Mermaid flowchart.

```mermaid
flowchart TD
    A[Start] --> B[Process]
    B --> C[End]
```

- `flowchart` defines the diagram type.
- `TD` defines the direction from top to bottom (Top Down).
- `A`, `B` and `C` are unique node identifiers.
- Square brackets define the labels of rectangular nodes.
- `-->` creates a directed connection between two nodes.

## Practical Exploration

Throughout my learning journey, I have used Mermaid to visualise various technical concepts and system structures.
My practical applications include:

- Visualising the Linux boot process.
- Representing disk partitioning and storage architecture.
- Illustrating the Btrfs file system and its subvolumes.
- Visualising the relationship between disk encryption and file systems.
- Illustrating LUKS2 keyslots, passphrases and recovery keys.

I have also gained experience using the Mermaid Live Editor, integrating diagrams into GitHub Markdown documents and investigating rendering issues.
I particularly enjoy working with Mermaid because I find its syntax easy to understand and apply. Creating diagrams helps me understand complex technical relationships and makes documenting my learning journey more enjoyable.
I hope to continue using Mermaid in future projects, expand my knowledge of its syntax and discover more of its possibilities.

## Key Takeaways

- Mermaid creates graphical diagrams from text-based descriptions.
- Nodes and edges are fundamental elements of flowcharts.
- Mermaid can be integrated into GitHub Markdown documents.
- Visualisation can make complex technical concepts easier to understand.
- Mermaid is a useful tool for learning and technical documentation.

## Sources

<sub>[Mermaid – Official Documentation](https://mermaid.js.org/intro/)</sub>
<br>
<sub>[Mermaid – Flowchart Syntax](https://mermaid.js.org/syntax/flowchart.html)</sub>
<br>
<sub>[GitHub Documentation – Creating Diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)</sub>
