### 1.DESCRIÇÃO DO PROJETO 

O projeto Contact_Now é uma simulação realista de operações num call center de médio porte, cobrindo um período de dois anos de atividades. O objetivo principal é modelar e estruturar um banco de dados relacional que permita analisar e monitorar o desempenho dos atendimentos realizados, fornecendo insights estratégicos para a empresa. Por meio da estruturação eficiente dos dados e das consultas SQL otimizadas, o banco de dados pode fornecer informações avançadas para a gestão operacional, como tempo de atendimento, taxas de resolução de problemas, volume de chamadas, e análise sazonal de desempenho.  

### MODELAGEM DO BANCO DE DADOS EMPRESA Contact_Now 

O projeto é composto por uma tabela fato, chamada fato_atendimento, e cinco tabelas dimensões, sendo elas: dim_cliente, dim_agente, dim_canal_atendimento, dim_categoria_atendimento e dim_tempo. O Modelo Entidade-Relacionamento (MER) do banco de dados ilustra claramente os relacionamentos entre essas tabelas, garantindo a normalização e a eliminação de redundâncias de dados.  

### 2.ELUCIDAÇÃO SOBRE A ESTRUTURA DO BANCO DE DADOS 

O MER criado para o banco de dados da empresa Contact_Now segue um padrão de modelagem Star Schema (Esquema Estrela), uma abordagem amplamente utilizada em sistemas de Data Warehouse e BI (Business Intelligence) devido à sua simplicidade, eficiência em consultas analíticas e facilidade de otimização para dashboards.  

A modelagem Star Schema consiste em uma tabela fato centralizada que captura os eventos de negócios (neste caso, atendimentos de um call center), enquanto as tabelas de dimensões fornecem o contexto descritivo para esses eventos. Essa abordagem facilita a criação de relatórios gerenciais e consultas analíticas de forma eficiente. 

![MER - ProjetoCallcenter()](https://github.com/user-attachments/assets/57dc4ddd-16c1-4687-b9c9-bed04696b9e5)

Abaixo estão descritas as tabelas e a justificativa para cada campo, bem como as otimizações realizadas. 



### Tabela Fato:fato_atendimento



A tabela fato_atendimento registra cada interação de atendimento ao cliente, e contém os seguintes campos:  

* **AtendimentoID (PK):** Identificador único de cada atendimento. Usado para consultas rápidas sobre um atendimento específico.  

* **ClienteID (FK):** Referência à tabela dim_cliente, associando o atendimento a um cliente específico.  

* **AgenteID (FK):** Referência à tabela dim_agente, associando o atendimento ao agente responsável.  

* **TempoID (FK):** Referência à tabela dim_tempo, associando o atendimento a um intervalo de tempo específico.  

* **CanalID (FK):** Referência à tabela dim_canal_atendimento, indicando por qual canal o atendimento foi realizado.  

* **CategoriaID (FK):** Referência à tabela dim_categoria_atendimento, indicando a categoria do atendimento.  

* **Nivel_Satisfacao:** Valor de 0 a 10 representando a satisfação do cliente com o atendimento. Tipo FLOAT otimizado para permitir cálculos médios precisos.  

* **Resolvido:** Indicador se o atendimento foi resolvido ou não (S ou N). Tipo CHAR(1) minimiza o uso de espaço em disco.  

* **Tempo_Espera:** Tempo de espera antes do início do atendimento, em minutos. Tipo FLOAT permite maior precisão nas análises.  

* **Numero_Chamadas:** Quantidade de chamadas feitas pelo cliente durante o atendimento.  

* **Primeiro_Atendimento:** Indicador se foi a primeira vez que o cliente contatou o call center (S ou N).  

* **DuracaoAtendimento:** Duração total do atendimento em minutos.  

* **Data_Criacao, Data_Alteracao:** Datas de criação e alteração do registro, para fins de auditoria.  

* **Usuario_Criacao, Usuario_Alteracao:** Usuário responsável por criar ou alterar o registro. Tipo VARCHAR(255) para garantir que o nome completo do usuário seja armazenado.  



**Justificativa e Otimizações:**  

* **Chaves Estrangeiras (FKs):** A utilização de FKs para referenciar as dimensões garante integridade referencial e otimiza os JOINs com as tabelas dimensionais.  

* **Índices:** A criação de índices em colunas frequentemente usadas em consultas, como ClienteID, AgenteID, TempoID e CanalID, acelera significativamente as consultas.  

* **Tipo de Dados:** Campos como CHAR(1) e FLOAT foram escolhidos para otimizar o uso de espaço e permitir cálculos rápidos.  

  


### Tabela Dimensional: dim_cliente  



A tabela dim_cliente armazena as informações detalhadas sobre os clientes.  

* **ClienteID (PK):** Identificador único do cliente.  

* **Nome:** Nome completo do cliente.  

* **CPF_CNPJ:** Documento de identificação do cliente, podendo ser CPF (pessoa física) ou CNPJ (pessoa jurídica).  

* **DataNascimento:** Data de nascimento do cliente, útil para segmentações de marketing.  

* **Sexo, Endereco, Estado, Cidade, Telefone, Email:** Detalhes de contato e localização.  

* **Ativo (CHAR(1)):** Indica se o cliente está ativo (S) ou inativo (N).  

* **Data_Inicio_Vigente, Data_Fim_Vigente:** Período de vigência do cliente, útil para analisar quando ele esteve ativo.  

 

**Justificativa e Otimizações:**  

* **Índice em ClienteID:** A presença de índices em ClienteID garante JOINs rápidos com a tabela fato.  

* **Tipo CHAR(1)** para campos binários (como Ativo) minimiza o uso de espaço.  

  


### Tabela Dimensional: dim_agente



A tabela dim_agente armazena informações sobre os agentes responsáveis pelo atendimento.  

* **AgenteID (PK):** Identificador único do agente.  

* **Nome:** Nome completo do agente.  

* **CPF:** Documento de identificação do agente.  

* **Departamento, Turno, Supervisor:** Informações sobre a estrutura de trabalho do agente.  

* **Telefone, Email:** Detalhes de contato.  

* **Ativo:** Indicador se o agente está ativo ou não.  

* **Data_Contratacao:** Data de início do contrato com o agente.  

 

**Justificativa e Otimizações:**  

* **Índice em AgenteID:** Garante eficiência nos JOINs com a tabela fato.  

* **Histórico:** Manutenção de informações de alteração para controle de auditoria.  

  


### Tabela Dimensional: dim_canal_atendimento 

Esta tabela armazena as informações sobre os canais de atendimento utilizados.  

* **CanalID (PK):** Identificador do canal.  

* **Nome_Canal:** Nome do canal de atendimento (ex: telefone, chat, e-mail).  

* **Plataforma:** Plataforma através da qual o atendimento foi feito (ex: aplicativo, web).  

 

**Justificativa e Otimizações:**  


* **Índice em CanalID:** Otimiza consultas que envolvem análise por canal de atendimento.  

* **Auditoria:** Campos de criação e alteração foram incluídos para rastreabilidade. 
  



### Tabela Dimensional: dim_categoria_atendimento



A tabela dim_categoria_atendimento categoriza os tipos de atendimentos prestados.  

* **CategoriaID (PK):** Identificador único da categoria.  

* **Nome_Categoria:** Nome da categoria do atendimento.  

* **Prioridade:** Indica a prioridade da categoria (ex.: Alta, Média, Baixa).  

 

**Justificativa e Otimizações:**  

* **Índice em CategoriaID:** Garantia de rapidez nas consultas de análise por categoria.  

* **Estrutura de Prioridade:** Permite relatórios que segmentam atendimentos por nível de urgência.  

  


### Tabela Dimensional: dim_tempo



Essa tabela contém dados relacionados ao tempo dos atendimentos.  

* **TempoID (PK):** Identificador único do tempo.  

* **Data:** Data do atendimento.  

* **Dia, Mes, Ano:** Desagregações de tempo que facilitam consultas temporais.  

* **Trimestre, Semestre:** Colunas úteis para relatórios de acompanhamento.  

 
**Justificativa e Otimizações:**  

* **Índice em TempoID e Data:** Necessário para otimizar consultas temporais, como análises semanais, mensais ou anuais.  

 
_em andamento..._
 

 

