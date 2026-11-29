HandsMen Threads Project Explaination demo video link :

https://drive.google.com/file/d/17KO8yzlbb5xPai4_QGIG6_dSX3N8q4k4/view?usp=drive_link

1. Project Workflow

flowchart TD
    A([Start]) --> B[HandsMen Threads]
    B --> C[Customer Management]
    B --> D[Product Management]
    B --> E[Order Management]
    B --> F[Inventory Management]
    C --> G[Salesforce Platform]
    D --> G
    E --> G
    F --> G
    G --> H[Reports and Tracking]
    H --> I([End])

2. Order Management Workflow

flowchart TD
    A([Start]) --> B[Create Customer Order]
    B --> C[Check Product Details]
    C --> D[Check Inventory]
    D --> E{Stock Available?}
    E -->|Yes| F[Process Order]
    E -->|No| G[Notify Low Stock]
    F --> H[Update Order Status]
    G --> I([End])
    H --> J[Send Order Confirmation]
    J --> I

3. Salesforce Automation Workflow

flowchart TD
    A([Start]) --> B[Record Created or Updated]
    B --> C[Salesforce Flow Triggered]
    C --> D[Check Conditions]
    D --> E[Perform Automation]
    E --> F[Update Records]
    F --> G[Send Email Notification]
    G --> H([End])
