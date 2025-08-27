# graficos_de_gantt
Aula de Histórico de gerenciamento de projetos de software
```mermaid
flowchart TD
    A(["Inicio"])
    A --> B{"Faça uma escolha"}
    B --> C["OP1"]
    B --> D["OP2"]
    B --> E["OP3"]
 
```
```mermaid
graph TD;
    A[Inicio] --> B{Nota >6};
    B --> |Sim| C[Aprovado];
    B --> |Não| D[Reprovado];
```

```mermaid
gantt
  title Exemplo de Gráfico de Gantt
  dateFormat  YYYY-MM-DD
  axisFormat  %d/%m

  section 1º Semestre
  1º Bimestre   :a1, 2025-02-02, 60d
  2º Bimestre   :a2, after a1, 60d

  section 2º Semestre
  3º Bimestre   :a3, after a2, 60d
  4º Bimestre   :a4, after a3, 60d


```
