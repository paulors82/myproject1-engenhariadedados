# myproject1-engenhariadedados

🚀 Projeto de Engenharia de Dados na Prática

Este projeto tem como objetivo simular um pipeline de dados completo utilizando conceitos fundamentais de Engenharia de Dados, incluindo ingestão, transformação e modelagem analítica, seguindo a arquitetura em camadas (Medallion Architecture).

📌 Contexto do Projeto

Foi utilizado um conjunto de dados em formato .csv, simulando uma tabela de produtos exportada de um sistema ERP. A partir dessa fonte, foi desenvolvido um fluxo de dados estruturado em três camadas: Bronze, Silver e Gold.

⸻

🥉 Camada Bronze – Ingestão de Dados
	•	Ingestão de dados brutos provenientes de arquivos .csv
	•	Armazenamento sem transformações
	•	Criação de scripts de ingestão
	•	Preservação da integridade dos dados originais

⸻

🥈 Camada Silver – Tratamento e Padronização
	•	Remoção de registros duplicados
	•	Tratamento de múltiplos arquivos (mantendo apenas o registro mais recente)
	•	Padronização de nomes de colunas
	•	Ajuste de tipos de dados
	•	Garantia de qualidade e consistência

⸻

🥇 Camada Gold – Modelagem Analítica
	•	Criação de tabela refinada para consumo analítico
	•	Construção de dimensão de produtos
	•	Seleção de colunas relevantes para análise
	•	Estrutura otimizada para consultas

⸻

🧩 Tecnologias e Conceitos Utilizados
	•	SQL (DDL, DML, subqueries)
	•	Modelagem de dados (dimensão)
	•	Arquitetura de dados em camadas (Bronze, Silver, Gold)
	•	Processamento de dados batch
	•	Git e GitHub para versionamento
	•	Fluxo de trabalho com branches e Pull Requests

⸻

🔄 Versionamento e Boas Práticas
	•	Criação de branch de desenvolvimento
	•	Implementação incremental das transformações
	•	Abertura de Pull Request para revisão
	•	Integração com a branch principal (main)

⸻

🎯 Principais Aprendizados
	•	Estruturação de pipelines de dados de ponta a ponta
	•	Aplicação de boas práticas de engenharia de dados
	•	Garantia de qualidade e consistência dos dados
	•	Separação de responsabilidades por camada
	•	Uso de SQL para transformação e modelagem
	•	Versionamento e colaboração em projetos de dados

⸻

📊 Resultado Final

O projeto resultou em uma base de dados estruturada e pronta para consumo analítico, permitindo consultas eficientes e suporte à tomada de decisão.



