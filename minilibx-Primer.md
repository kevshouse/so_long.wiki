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
    %% Core Initialization
    A[mlx_init] --> B[mlx_new_window]
    B --> C[mlx_new_image]

    %% Display and Rendering
    C --> D[mlx_put_image_to_window]
    C --> E[mlx_pixel_put]
    C --> F[mlx_clear_window]

    %% Event Handling
    B --> G[mlx_hook]
    G --> H[Key Press Event]
    G --> I[Mouse Click Event]
    G --> J[Window Close Event]

    %% Loop and Control
    A --> K[mlx_loop]
    K --> L[Render Loop]
    K --> M[Event Loop]

    %% Styling
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#bbf,stroke:#333,stroke-width:2px
    style E fill:#bbf,stroke:#333,stroke-width:2px
    style F fill:#bbf,stroke:#333,stroke-width:2px
    style G fill:#f96,stroke:#333,stroke-width:2px
    style H fill:#f96,stroke:#333,stroke-width:2px
    style I fill:#f96,stroke:#333,stroke-width:2px
    style J fill:#f96,stroke:#333,stroke-width:2px
    style K fill:#9f9,stroke:#333,stroke-width:2px
    style L fill:#9f9,stroke:#333,stroke-width:2px
    style M fill:#9f9,stroke:#333,stroke-width:2px 
```