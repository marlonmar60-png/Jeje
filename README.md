graph TD
    %% Estilos de Nodos
    classDef principal fill:#f44336,stroke:#333,stroke-width:2px,color:#fff;
    classDef proceso fill:#fff,stroke:#f44336,stroke-width:2px;
    classDef logistica fill:#e1f5fe,stroke:#01579b,stroke-width:1px;

    %% Nivel 1: Origen y Producción de Materia Prima
    SubGraph_A[<b>Fase 1: The Coca-Cola Company</b>]
    A1[Producción del Concentrado]:::principal --> A2[Marketing Global y Gestión de Marca]:::proceso
    A1 --> B1

    %% Nivel 2: Embotelladores (Socios Estratégicos)
    subgraph SubGraph_B [Fase 2: Plantas Embotelladoras Regionales]
        B1[Recepción de Concentrado]:::proceso
        B2[Tratamiento de Agua y Edulcorantes]:::proceso
        B3[Proceso de Mezclado y Carbonatación]:::proceso
        B4[Envasado y Etiquetado]:::proceso
        B1 --> B2 --> B3 --> B4
    end
    B4 --> C1

    %% Nivel 3: Almacenamiento y Logística Primaria
    subgraph SubGraph_C [Fase 3: Macro-Distribución]
        C1[Almacén de Producto Terminado]:::logistica
        C2[Transporte Primario - Tráileres T1]:::logistica
        C3[Centros de Distribución - CEDIS]:::logistica
        C1 --> C2 --> C3
    end
    C3 --> D1

    %% Nivel 4: Ventas y Distribución Secundaria
    subgraph SubGraph_D [Fase 4: La Última Milla]
        D1[Preventa: Toma de pedidos digital]:::proceso
        D2[Carga de Camiones de Reparto]:::logistica
        D3[Rutas de Distribución Secundaria]:::logistica
        D1 --> D2 --> D3
    end

    %% Nivel 5: Canales de Venta (Puntos de Entrega)
    subgraph SubGraph_E [Fase 5: Puntos de Venta]
        E1[Canal Moderno: Supermercados/Convenio]:::proceso
        E2[Canal Tradicional: Tiendas de Barrio]:::proceso
        E3[Canal On-Premise: Restaurantes/Cines]:::proceso
        D3 --> E1
        D3 --> E2
        D3 --> E3
    end

    %% Nivel 6: Consumidor y Retorno
    E1 & E2 & E3 --> F1[<b>Consumidor Final</b>]:::principal
    F1 -.->|Logística Inversa| G1[Recolección de Envases Retornables]:::logistica
    G1 -.-> B1
