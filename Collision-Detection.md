```mermaid
---
config:
    layout: elk
    elk:
        mergeEdges: true
        nodePlacementStrategy: LINEAR_SEGMENTS
        theme: dark
---
graph TD
    %% Root Node
    A((Collision Detection)) --> B([Broad-Phase Detection])
    A --> C([Narrow-Phase Detection])

    %% Broad-Phase Detection
    B --> D[Axis-Aligned Bounding Boxes - AABB]
    B --> E[Spatial Partitioning]
    E --> F[Grid-Based Partitioning]
    E --> G[Quadtree]
    E --> H[Octree for 3D]
    E --> I[Spatial Hashing]

    %% Narrow-Phase Detection
    C --> J[Precise Collision Checks]
    J --> K[Pixel-Perfect Collision]
    J --> L(((Circle-Circle Collision)))
    J --> M{{Polygon-Polygon Collision}}
    J --> N[Raycasting]

    %% Applications
    A --> O([Applications])
    O --> P((2D Games))
    O --> Q((3D Games))
    O --> R((Physics Simulations))
    O --> S((Robotics))

    %% Styling
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#bbf,stroke:#333,stroke-width:2px
    style C fill:#bbf,stroke:#333,stroke-width:2px
    style D fill:#9f9,stroke:#333,stroke-width:2px
    style E fill:#9f9,stroke:#333,stroke-width:2px
    style F fill:#9f9,stroke:#333,stroke-width:2px
    style G fill:#9f9,stroke:#333,stroke-width:2px
    style H fill:#9f9,stroke:#333,stroke-width:2px
    style I fill:#9f9,stroke:#333,stroke-width:2px
    style J fill:#9f9,stroke:#333,stroke-width:2px
    style K fill:#9f9,stroke:#333,stroke-width:2px
    style L fill:#9f9,stroke:#333,stroke-width:2px
    style M fill:#9f9,stroke:#333,stroke-width:2px
    style N fill:#9f9,stroke:#333,stroke-width:2px
    style O fill:#f96,stroke:#333,stroke-width:2px
    style P fill:#f96,stroke:#333,stroke-width:2px
    style Q fill:#f96,stroke:#333,stroke-width:2px
    style R fill:#f96,stroke:#333,stroke-width:2px
    style S fill:#f96,stroke:#333,stroke-width:2px 
```