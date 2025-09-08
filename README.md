## 🔍 Matriz de Criticidade - Método Crystal

```mermaid
graph TD

    %% ========= PARTE 1 =========
    subgraph A[Matriz de Impacto – Parte 1]
        AC["1. Ar-condicionado parou (C20)"]:::amarelo
        SB["2. Sistema bancário fora do ar (D100)"]:::vermelho
        HP["3. Hospital sem energia (E100)"]:::vermelho
        AT["4. App de transporte com erro de tarifa (D20)"]:::amarelo
        BE["5. Bairro sem luz por 6h (E50)"]:::laranja
        VD["6. Vazamento de dados e-commerce (D50)"]:::laranja
        EL["7. Elevador parou com pessoas (V100)"]:::vermelho
        IP["8. Iluminação pública apagada (E20)"]:::amarelo
    end

    %% ========= PARTE 2 =========
    subgraph B[Matriz de Impacto – Parte 2]
        PC["9. Perda de conexão em call importante (D50)"]:::laranja
        MP["10. Máquina de pagamento fora do ar (D20)"]:::amarelo
        SC["11. Sistema de controle de tráfego falhou (V100)"]:::vermelho
        CE["12. Cadastro de estudantes indisponível (E50)"]:::laranja
        FI["13. Falha em irrigação agrícola (E20)"]:::amarelo
        VC["14. Vazamento químico em fábrica (V100)"]:::vermelho
        SI["15. Site institucional fora do ar (C8)"]:::branco
        ER["16. Erro em relatório financeiro (D50)"]:::laranja
    end

    %% ========= LEGENDA =========
    subgraph L[Legenda de Criticidade]
        Lb["Baixa • Branco"]:::branco
        Ly["Média • Amarelo"]:::amarelo
        Lo["Alta • Laranja"]:::laranja
        Lr["Crítica • Vermelho"]:::vermelho
    end

    %% ========= ESTILOS =========
    classDef branco fill:#fff,stroke:#000,color:#000;
    classDef amarelo fill:#FFD84D,stroke:#000,color:#000;
    classDef laranja fill:#FFA233,stroke:#000,color:#000;
    classDef vermelho fill:#E64C3C,stroke:#000,color:#000;
