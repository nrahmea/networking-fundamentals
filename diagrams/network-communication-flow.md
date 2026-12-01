# Network Communication Flow

These Mermaid diagrams provide visual summaries of concepts covered in the notes.

## Same-subnet communication

\`\`\`mermaid
flowchart TD
    A["PC A"] --> B["Checks destination IP against local subnet"]
    B --> C{"Destination local?"}
    C -->|Yes| D["Resolve destination MAC if needed"]
    D --> E["Send Ethernet frame through switch"]
    E --> F["PC B receives frame"]
    C -->|No| G["Send frame to default gateway"]
\`\`\`

## Communication between different networks

\`\`\`mermaid
flowchart TD
    A["Source host"] --> B["Creates IP packet"]
    B --> C["Sends frame to default gateway"]
    C --> D["Router checks routing table"]
    D --> E{"Matching route found?"}
    E -->|Yes| F["Forwards packet via next hop or outgoing interface"]
    F --> G["Destination network"]
    E -->|No| H["Uses default route if available"]
    H --> G
    E -->|No route| I["Packet cannot be forwarded"]
\`\`\`

## Switch learning and forwarding

\`\`\`mermaid
flowchart TD
    A["Frame arrives at switch port"] --> B["Learn source MAC and incoming port"]
    B --> C["Look up destination MAC in the VLAN"]
    C --> D{"Destination known?"}
    D -->|Yes| E["Forward to learned port"]
    D -->|No| F["Flood eligible ports in the VLAN, excluding incoming port"]
\`\`\`

Use these diagrams as study aids. They are simplified models; real networks may include additional devices, policies, encapsulation and routing features.