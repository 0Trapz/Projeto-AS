# SPARK — Pasta de entrega revista

A pasta foi criada em separado. Os ficheiros originais do grupo não foram substituídos.

| Pasta | Conteúdo |
|---|---|
| 01_Relatorio | Relatório integrado em Word e PDF: casos de uso, CDM, modelo lógico, PDM e validação. |
| 02_PowerDesigner | Modelos revistos e workspace. Abre primeiro `SPARK_Revisto.sws`. |
| 03_SQL_Server | SQL de criação, diagrama lógico derivado da base de teste, dicionário e chaves. |
| 04_Validacao | Resultados dos 28 testes SQL Server, verificações estruturais e passos para fechar a validação. |
| 05_Diagramas | Diagramas em SVG para editar, rever e inserir no relatório. |

`SPARK_Moodle_Revisao.zip` reúne os quatro ficheiros pedidos nas notas da cadeira (PDF, CDM, PDM e SQL). É uma **revisão**, não uma submissão efetuada. Confirma os dois pontos abaixo antes de usar este ZIP como entrega.

## O que falta confirmar

1. **PowerDesigner:** as cópias abrem. Corrê-las em **Tools → Check Model** (F4) e ler a lista de avisos/erros sem aceitar correções automáticas às cegas.
2. **SSMS:** o relatório contém um diagrama por áreas desenhado dos metadados reais da base. Não é uma exportação do **Database Diagram Designer**. Se a entrega exigir esse formato exato, capturar no SSMS e acrescentar ao relatório, conforme `04_Validacao/Passos_Finais.md`.

O motor instalado é SQL Server 2022 Express LocalDB. A base limpa é `SPARK_Modelo_Testado`, no servidor `(localdb)\SPARK_Validacao_71d8f6b4`, com autenticação Windows. Os dados fictícios ficam em `SPARK_Cenarios_Teste`, separadamente. Não executar o script por cima da base limpa já criada nem numa base real.
