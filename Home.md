graph TD
    subgraph "Data Source"
        Binance[Binance API]
    end

    subgraph "Computational Core (Cython/C++)"
        Core_Calc[Fast Indicator Engine]
        RV[Realized Volatility]
        VRP[Vol Risk Premium]
        Z_Score[Vol Z-Score]
    end

    subgraph "Execution & Alerting"
        Strategy[8R Strategy Engine]
        TG_Bot[Telegram Service]
    end

    Binance --> Core_Calc
    Core_Calc --> RV
    Core_Calc --> VRP
    Core_Calc --> Z_Score
    RV --> Strategy
    VRP --> Strategy
    Z_Score --> Strategy
    Strategy --> TG_Bot
    TG_Bot --> Trader((Trader))
