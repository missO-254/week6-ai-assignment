```mermaid
graph TD
    subgraph Data Acquisition & Edge Processing
        A[Sensors: Moisture, Temp, pH, Light] --> B{IoT Gateway / RPi};
        C[Edge Camera] --> B;
        B --> D{CNN Model (TFLite)};
        D --> E[Local Actuation: Immediate Valve ON/OFF];
    end

    subgraph Cloud Analysis & Planning
        F[Cloud Server (Storage / Training)];
        G[LSTM/DNN Regression Model];
        B --> F;
        F --> G;
        G --> H[Optimization Schedule & Alerts];
    end

    H --> I[Actuators: Fertilizer/Pump Control];
    H --> B; % Send schedule back to Edge for local execution
    I --> B; % Actuator feedback loop

    style A fill:#D2E2FB,stroke:#333
    style F fill:#FEEFB3,stroke:#333
    style D fill:#C4E5C4,stroke:#333

