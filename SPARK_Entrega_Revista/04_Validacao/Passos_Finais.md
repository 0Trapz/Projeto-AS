# Confirmações finais

## Já confirmado

- O CDM abriu no PowerDesigner com 35 entidades; o PDM abriu com 35 tabelas.
- SQL Server 2022 Express LocalDB 16.0.1000.6, compatibilidade 110: 35 tabelas, 236 colunas, 84 chaves estrangeiras ativas/verificadas, 37 restrições de validação e 6 triggers.
- A base de ensaio passou 28 de 28 cenários. O CSV discrimina ações aceites e rejeições esperadas. Os ensaios não provam a implementação da aplicação.
- O diagrama lógico e a lista de chaves resultam de consultas ao catálogo de sistema da base limpa; não incluíram dados de utilizadores.

## Obter o diagrama nativo do SQL Server

1. Abrir o [SQL Server Management Studio](https://learn.microsoft.com/ssms/install/install), se já estiver instalado, ou instalar a versão oficial quando conveniente.
2. Ligar por **Windows Authentication** a `(localdb)\SPARK_Validacao_71d8f6b4` e abrir a base **SPARK_Modelo_Testado**.
3. Na árvore da base, expandir **Database Diagrams**. Se for pedido configurar o suporte a diagramas, aceitar **nessa base de teste**. Não fazer isto numa base de produção.
4. Escolher **New Database Diagram**. Adicionar tabelas por módulo para garantir legibilidade: Identidade, Catálogo, Aprovação, Ranking/Formação/Notícias, Interação e Extras.
5. Guardar as vistas. Em cada vista, clicar com o botão direito na zona em branco e escolher **Copy Diagram to Clipboard**; inserir a figura no relatório Word junto às vistas lógicas, voltar a exportar PDF e substituir esse PDF na revisão do ZIP.

Documentação Microsoft: [criar vista](https://learn.microsoft.com/en-us/ssms/visual-db-tools/create-a-new-database-diagram-visual-database-tools) e [copiar imagem](https://learn.microsoft.com/en-us/ssms/visual-db-tools/copy-an-image-of-a-database-diagram-to-the-clipboard-visual-database-tools).

## PowerDesigner

Abre o workspace que está na pasta `02_PowerDesigner`, seleciona cada modelo e corre **Tools → Check Model (F4)**. Não confundas abertura com ausência de avisos ou erros. A execução por automação não mostrou a lista. A lista nativa deve ser lida e qualquer aviso deve ser compreendido antes de se alterar o modelo.

## Regra em aberto

Os documentos indicam encaminhamento para o Comité quando Prática **e** Service Line são «Não Aplicável». Não fecham o percurso quando só uma é não aplicável. O relatório separa a dúvida das regras já confirmadas e não declara uma decisão em nome do grupo.
