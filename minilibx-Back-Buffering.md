```mermaid
---
config:
    layout: elk
    elk:
        mergeEdges: false
        nodePlacementStrategy: LINEAR_SEGMENTS
        theme: dark
---
graph TD
    %% Initialization
    A[mlx_init] --> B[mlx_new_window]
    B --> C1[mlx_new_image] --> D1[Back Buffer]
    B --> C2[mlx_new_image] --> D2[Front Buffer]

    %% Rendering Loop
    D1 --> E[Render to Back Buffer]
    E --> F[Swap Buffers]
    F --> G[mlx_put_image_to_window]

    %% Event Handling
    B --> H[mlx_hook]
    H --> I[Key Press Event]
    H --> J[Mouse Click Event]
    H --> K[Window Close Event]

    %% Main Loop
    A --> L[mlx_loop]
    L --> M[Render Loop]
    L --> N[Event Loop]

    %% Styling
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C1 fill:#bbf,stroke:#333,stroke-width:2px
    style C2 fill:#bbf,stroke:#333,stroke-width:2px
    style D1 fill:#bbf,stroke:#333,stroke-width:2px
    style D2 fill:#bbf,stroke:#333,stroke-width:2px
    style E fill:#9f9,stroke:#333,stroke-width:2px
    style F fill:#9f9,stroke:#333,stroke-width:2px
    style G fill:#9f9,stroke:#333,stroke-width:2px
    style H fill:#f96,stroke:#333,stroke-width:2px
    style I fill:#f96,stroke:#333,stroke-width:2px
    style J fill:#f96,stroke:#333,stroke-width:2px
    style K fill:#f96,stroke:#333,stroke-width:2px
    style L fill:#9f9,stroke:#333,stroke-width:2px
    style M fill:#9f9,stroke:#333,stroke-width:2px
    style N fill:#9f9,stroke:#333,stroke-width:2px 

```