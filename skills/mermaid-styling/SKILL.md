---
name: enhanced-mermaid-style-guide
description: This guide provides several Visio-like design themes with pastel colors for your Mermaid diagrams, making them visually appealing and professional.
license: Complete terms in LICENSE.txt
---

## Table of Contents
1. [Basic Usage](#basic-usage)
2. [Theme Gallery](#theme-gallery)
   - [Pastel Sunset](#pastel-sunset)
   - [Cool Breeze](#cool-breeze)
   - [Spring Garden](#spring-garden)
   - [Lavender Dream](#lavender-dream)
   - [Corporate Clean](#corporate-clean)
   - [Corporate Waterfall](#corporate-waterfall)
3. [Layout Options](#layout-options)
4. [Styling Elements](#styling-elements)
5. [Advanced Techniques](#advanced-techniques)
6. [Best Practices](#best-practices)

## Basic Usage

To use any of these styles, copy and paste the style definitions at the beginning of your Mermaid diagram, and apply the class to your nodes at the end.

```mermaid
flowchart TB
    %% Style definitions (copy from theme section)
    classDef myTheme fill:#FFDAB9,stroke:#FF8C00,color:#000
    
    A[Start] --> B[Process]
    B --> C[End]
    
    %% Apply styling to nodes
    class A,B,C myTheme
```

## Theme Gallery

### Pastel Sunset
Warm orange and peach tones that create a sunset-like appearance.

```mermaid
flowchart TB
    %% Style definitions
    classDef sunsetNode fill:#FFDAB9,stroke:#FF8C00,color:#333,rounded:true
    classDef sunsetStart fill:#FFB347,stroke:#FF8C00,color:#333,rounded:true
    classDef sunsetEnd fill:#FFA07A,stroke:#FF6347,color:#333,rounded:true
    
    Start([Start]) --> Process1[Process Data]
    Process1 --> Decision{Decision Point}
    Decision -- Yes --> Process2[Continue Process]
    Decision -- No --> End([End])
    Process2 --> End
    
    %% Apply styling
    class Start sunsetStart
    class End sunsetEnd
    class Process1,Process2,Decision sunsetNode
    
    %% Link styling
    linkStyle default stroke:#FF8C00,stroke-width:2px
```

#### Usage:
```
classDef sunsetNode fill:#FFDAB9,stroke:#FF8C00,color:#333,rounded:true
classDef sunsetStart fill:#FFB347,stroke:#FF8C00,color:#333,rounded:true
classDef sunsetEnd fill:#FFA07A,stroke:#FF6347,color:#333,rounded:true
class regularNodes sunsetNode
class startNodes sunsetStart
class endNodes sunsetEnd
linkStyle default stroke:#FF8C00,stroke-width:2px
```

### Cool Breeze
Calming blue and teal pastel tones.

```mermaid
flowchart TB
    %% Style definitions
    classDef breezeNode fill:#E0F7FA,stroke:#4DD0E1,color:#00838F,rounded:true
    classDef breezeStart fill:#B2EBF2,stroke:#00BCD4,color:#006064,rounded:true
    classDef breezeEnd fill:#80DEEA,stroke:#00ACC1,color:#006064,rounded:true
    classDef breezeDecision fill:#E0F7FA,stroke:#4DD0E1,color:#00838F
    
    Start([Begin]) --> Process1[Analyze Data]
    Process1 --> Decision{Review}
    Decision -- Approved --> Process2[Implement]
    Decision -- Rejected --> Revise[Revise Plan]
    Process2 --> End([Complete])
    Revise --> Process1
    
    %% Apply styling
    class Start breezeStart
    class End breezeEnd
    class Process1,Process2,Revise breezeNode
    class Decision breezeDecision
    
    %% Link styling
    linkStyle default stroke:#4DD0E1,stroke-width:2px
```

#### Usage:
```
classDef breezeNode fill:#E0F7FA,stroke:#4DD0E1,color:#00838F,rounded:true
classDef breezeStart fill:#B2EBF2,stroke:#00BCD4,color:#006064,rounded:true
classDef breezeEnd fill:#80DEEA,stroke:#00ACC1,color:#006064,rounded:true
classDef breezeDecision fill:#E0F7FA,stroke:#4DD0E1,color:#00838F
class regularNodes breezeNode
class startNodes breezeStart
class endNodes breezeEnd
class decisionNodes breezeDecision
linkStyle default stroke:#4DD0E1,stroke-width:2px
```

### Spring Garden
Fresh green and soft yellow pastel tones.

```mermaid
flowchart TB
    %% Style definitions
    classDef gardenNode fill:#E8F5E9,stroke:#81C784,color:#2E7D32,rounded:true
    classDef gardenStart fill:#C8E6C9,stroke:#66BB6A,color:#1B5E20,rounded:true
    classDef gardenEnd fill:#A5D6A7,stroke:#4CAF50,color:#1B5E20,rounded:true
    classDef gardenDecision fill:#F1F8E9,stroke:#AED581,color:#33691E
    
    Start([Initialize]) --> Setup[Setup Environment]
    Setup --> Process[Process Request]
    Process --> Decision{Validate}
    Decision -- Valid --> Output[Generate Output]
    Decision -- Invalid --> Error[Handle Error]
    Output --> End([Finish])
    Error --> End
    
    %% Apply styling
    class Start gardenStart
    class End gardenEnd
    class Setup,Process,Output,Error gardenNode
    class Decision gardenDecision
    
    %% Link styling
    linkStyle default stroke:#81C784,stroke-width:2px
```

#### Usage:
```
classDef gardenNode fill:#E8F5E9,stroke:#81C784,color:#2E7D32,rounded:true
classDef gardenStart fill:#C8E6C9,stroke:#66BB6A,color:#1B5E20,rounded:true
classDef gardenEnd fill:#A5D6A7,stroke:#4CAF50,color:#1B5E20,rounded:true
classDef gardenDecision fill:#F1F8E9,stroke:#AED581,color:#33691E
class regularNodes gardenNode
class startNodes gardenStart
class endNodes gardenEnd
class decisionNodes gardenDecision
linkStyle default stroke:#81C784,stroke-width:2px
```

### Lavender Dream
Soft purple and lavender pastel tones.

```mermaid
flowchart TB
    %% Style definitions
    classDef lavenderNode fill:#F3E5F5,stroke:#BA68C8,color:#6A1B9A,rounded:true
    classDef lavenderStart fill:#E1BEE7,stroke:#AB47BC,color:#4A148C,rounded:true
    classDef lavenderEnd fill:#CE93D8,stroke:#9C27B0,color:#4A148C,rounded:true
    classDef lavenderDecision fill:#F3E5F5,stroke:#BA68C8,color:#6A1B9A
    
    Start([Begin]) --> Input[Collect Input]
    Input --> Validate[Validate Data]
    Validate --> Decision{Is Valid?}
    Decision -- Yes --> Process[Process Data]
    Decision -- No --> Reject[Reject Input]
    Process --> Output[Display Results]
    Reject --> End([Exit])
    Output --> End
    
    %% Apply styling
    class Start lavenderStart
    class End lavenderEnd
    class Input,Validate,Process,Reject,Output lavenderNode
    class Decision lavenderDecision
    
    %% Link styling
    linkStyle default stroke:#BA68C8,stroke-width:2px
```

#### Usage:
```
classDef lavenderNode fill:#F3E5F5,stroke:#BA68C8,color:#6A1B9A,rounded:true
classDef lavenderStart fill:#E1BEE7,stroke:#AB47BC,color:#4A148C,rounded:true
classDef lavenderEnd fill:#CE93D8,stroke:#9C27B0,color:#4A148C,rounded:true
classDef lavenderDecision fill:#F3E5F5,stroke:#BA68C8,color:#6A1B9A
class regularNodes lavenderNode
class startNodes lavenderStart
class endNodes lavenderEnd
class decisionNodes lavenderDecision
linkStyle default stroke:#BA68C8,stroke-width:2px
```

### Corporate Clean
Professional light gray and blue tones for business diagrams.

```mermaid
flowchart TB
    %% Style definitions
    classDef corpNode fill:#F5F5F5,stroke:#90A4AE,color:#455A64,rounded:true
    classDef corpStart fill:#E3F2FD,stroke:#64B5F6,color:#1565C0,rounded:true
    classDef corpEnd fill:#BBDEFB,stroke:#42A5F5,color:#0D47A1,rounded:true
    classDef corpDecision fill:#F5F5F5,stroke:#90A4AE,color:#455A64
    
    Start([Start]) --> Plan[Create Plan]
    Plan --> Implement[Implement Solution]
    Implement --> Review{Review}
    Review -- Approve --> Deploy[Deploy Solution]
    Review -- Revise --> Plan
    Deploy --> Monitor[Monitor Results]
    Monitor --> End([End])
    
    %% Apply styling
    class Start corpStart
    class End corpEnd
    class Plan,Implement,Deploy,Monitor corpNode
    class Review corpDecision
    
    %% Link styling
    linkStyle default stroke:#90A4AE,stroke-width:2px
```

#### Usage:
```
classDef corpNode fill:#F5F5F5,stroke:#90A4AE,color:#455A64,rounded:true
classDef corpStart fill:#E3F2FD,stroke:#64B5F6,color:#1565C0,rounded:true
classDef corpEnd fill:#BBDEFB,stroke:#42A5F5,color:#0D47A1,rounded:true
classDef corpDecision fill:#F5F5F5,stroke:#90A4AE,color:#455A64
class regularNodes corpNode
class startNodes corpStart
class endNodes corpEnd
class decisionNodes corpDecision
linkStyle default stroke:#90A4AE,stroke-width:2px
```

### Corporate Waterfall
Enhanced corporate styling optimized for vertical waterfall methodology diagrams.

```mermaid
flowchart TB
    %% Corporate Waterfall styling
    classDef startEndNode fill:#E1F5FE,stroke:#29B6F6,color:#01579B,stroke-width:2px,rounded:true
    classDef processNode fill:#FAFAFA,stroke:#90A4AE,color:#37474F,rounded:true
    classDef decisionNode fill:#E8EAF6,stroke:#7986CB,color:#283593,stroke-width:1.5px
    classDef dataNode fill:#E0F2F1,stroke:#26A69A,color:#004D40,rounded:true
    classDef errorNode fill:#FFEBEE,stroke:#EF5350,color:#B71C1C,rounded:true
    
    Start([Project Start]) --> Phase1[Phase 1]
    Phase1 --> Review1{Review}
    Review1 -->|Pass| Phase2[Phase 2]
    Review1 -->|Fail| Revise1[Revise]
    Revise1 --> Phase1
    Phase2 --> Review2{Review}
    Review2 -->|Pass| Phase3[Phase 3]
    Review2 -->|Fail| Revise2[Revise]
    Revise2 --> Phase2
    Phase3 --> End([Project End])
    
    %% Documentation track
    Phase1 --> Doc1[Documentation]
    Phase2 --> Doc2[Documentation]
    Phase3 --> Doc3[Documentation]
    Doc1 --> Repo[(Repository)]
    Doc2 --> Repo
    Doc3 --> Repo
    
    %% Apply styles
    class Start,End startEndNode
    class Phase1,Phase2,Phase3,Revise1,Revise2 processNode
    class Review1,Review2 decisionNode
    class Doc1,Doc2,Doc3,Repo dataNode
    
    %% Link styling
    linkStyle default stroke:#78909C,stroke-width:1.5px
    %% Document links
    linkStyle 10,11,12,13,14,15 stroke:#78909C,stroke-width:1px,stroke-dasharray: 5 5
```

#### Usage:
```
classDef startEndNode fill:#E1F5FE,stroke:#29B6F6,color:#01579B,stroke-width:2px,rounded:true
classDef processNode fill:#FAFAFA,stroke:#90A4AE,color:#37474F,rounded:true
classDef decisionNode fill:#E8EAF6,stroke:#7986CB,color:#283593,stroke-width:1.5px
classDef dataNode fill:#E0F2F1,stroke:#26A69A,color:#004D40,rounded:true
classDef errorNode fill:#FFEBEE,stroke:#EF5350,color:#B71C1C,rounded:true

class startNodes startEndNode
class processNodes processNode
class decisionNodes decisionNode
class dataNodes dataNode
class errorNodes errorNode

linkStyle default stroke:#78909C,stroke-width:1.5px
```

## Layout Options

Mermaid supports various layout directions to best suit your diagram's purpose:

### Direction Options

1. **TB (Top to Bottom)** - Default vertical flow
   ```
   flowchart TB
   ```

2. **BT (Bottom to Top)** - Reverse vertical flow
   ```
   flowchart BT
   ```

3. **LR (Left to Right)** - Horizontal flow
   ```
   flowchart LR
   ```

4. **RL (Right to Left)** - Reverse horizontal flow
   ```
   flowchart RL
   ```

### Layout Strategy

#### Waterfall Layout (TB)
Ideal for:
- Sequential processes with clear phases
- Traditional project methodologies
- Hierarchical organizational charts
- Step-by-step procedures

```mermaid
flowchart TB
    A([Start]) --> B[Phase 1]
    B --> C[Phase 2]
    C --> D[Phase 3]
    D --> E([End])
```

#### Horizontal Process Flow (LR)
Ideal for:
- Business process flows
- Data flows 
- Complex decision trees
- Value streams
- When space constraints favor horizontal layout

```mermaid
flowchart LR
    A([Start]) --> B[Process 1]
    B --> C{Decision}
    C -->|Yes| D[Process 2]
    C -->|No| E[Process 3]
    D --> F([End])
    E --> F
```

#### Combined Approach
For complex diagrams, you can use subgraphs with different orientations:

```mermaid
flowchart TB
    subgraph Horizontal_Section
        direction LR
        A[Step 1] --> B[Step 2]
        B --> C[Step 3]
    end
    
    D[Before] --> Horizontal_Section
    Horizontal_Section --> E[After]
```

## Styling Elements

### Node Shapes

Various shapes can be used for different diagram elements:

- **Default**: `[Text]` - Rectangle
- **Rounded**: `(Text)` - Rounded rectangle
- **Stadium**: `([Text])` - Stadium-shaped
- **Subroutine**: `[[Text]]` - Subroutine shape
- **Cylindrical**: `[(Text)]` - Database/cylinder
- **Circle**: `((Text))` - Circle
- **Rhombus/Diamond**: `{Text}` - Decision diamond
- **Hexagon**: `{{Text}}` - Hexagon
- **Parallelogram**: `[/Text/]` - Parallelogram
- **Trapezoid**: `[\\Text\\]` or `[/\\Text/\\]` - Trapezoid

### Links/Arrows

- **Regular arrow**: `-->` 
- **Open arrow**: `--o`
- **Circle arrow**: `--x`
- **Dotted line**: `-.->`
- **Thick line**: `==>`
- **With text**: `-- Text -->` or `-- Text --->`
- **Lines with different styles**:
  ```
  linkStyle 0 stroke:#ff3,stroke-width:4px,stroke-dasharray: 5 5
  ```

## Advanced Techniques

### Subgraphs for Grouping

Subgraphs can group related nodes:

```mermaid
flowchart TB
    %% Style definitions
    classDef myNode fill:#E0F7FA,stroke:#4DD0E1,color:#00838F,rounded:true
    
    subgraph ProcessGroup["Processing Phase"]
        A[Input] --> B[Process]
        B --> C[Output]
    end
    
    subgraph ReviewGroup["Review Phase"]
        D[Inspect] --> E[Approve]
    end
    
    ProcessGroup --> ReviewGroup
    
    %% Apply styling
    class A,B,C,D,E myNode
    
    %% Subgraph styling
    style ProcessGroup fill:#E0F7FA,stroke:#4DD0E1,color:#00838F
    style ReviewGroup fill:#E3F2FD,stroke:#64B5F6,color:#1565C0
```

### Interaction Annotations

Add interaction details to your flows:

```mermaid
flowchart TB
    %% Style definitions
    classDef sunsetNode fill:#FFDAB9,stroke:#FF8C00,color:#333,rounded:true
    
    User([User]) --> UI[Web Interface]
    UI -- HTTP Request --> API[API Server]
    API -- Query --> DB[(Database)]
    DB -- Results --> API
    API -- JSON Response --> UI
    UI -- Display Results --> User
    
    %% Apply styling
    class UI,API,DB sunsetNode
    
    %% Annotations
    %% Add notes for specific interactions
```

## Best Practices

1. **Choose the Right Layout**:
   - Use **TB** (top-to-bottom) for:
     - Waterfall methodologies
     - Sequential processes
     - Hierarchical structures
   - Use **LR** (left-to-right) for:
     - Business process flows
     - When vertical space is limited
     - Complex processes with many decision points

2. **Consistent Theme**: Choose one theme and apply it consistently throughout your diagram.

3. **Meaningful Node Shapes**: Use different shapes to convey different types of elements:
   - Rounded/stadium shapes for start/end nodes
   - Rectangles for processes
   - Rhombus/diamonds for decisions
   - Cylinders for databases

4. **Direction and Flow**:
   - Keep the primary flow direction consistent
   - Avoid crossing lines when possible
   - Group related nodes to minimize link distances

5. **Grouping**:
   - Use subgraphs to group related functionality
   - Add clear titles to subgraphs
   - Consider color-coding subgraphs by department or phase

6. **Edge Labels**:
   - Use the `-- text -->` syntax for edge labels to avoid gray backgrounds
   - Keep edge labels concise
   - Consider using `|Yes|`, `|No|` for decision paths

7. **Readability**:
   - Don't overcrowd your diagrams
   - Use descriptive labels
   - Add comments with `%%` to improve code readability
   - Consider breaking very complex diagrams into multiple linked diagrams

8. **Styling Links**:
   - Use different link styles to indicate different types of relationships
   - Consider using thicker lines for primary flow paths
   - Use dotted lines for secondary or indirect connections

9. **Color Contrast**:
   - Ensure text is readable against your chosen background colors
   - Test your diagram in both light and dark modes if possible
   - Use color to emphasize important paths or highlight critical nodes

10. **Naming Conventions**:
    - Use consistent ID naming across nodes
    - Use camelCase or snake_case for node IDs

11. **Documentation**:
    - Add a title or description as a comment
    - Include a legend if you're using multiple node or link styles
    - Document the meaning of different colors and shapes used

12. **Layout Optimization**:
    - Keep diagrams as simple as possible while conveying needed information
    - Position key decision points prominently
    - Place start and end nodes in intuitive positions (top/bottom for TB, left/right for LR)
    - Use consistent spacing between nodes