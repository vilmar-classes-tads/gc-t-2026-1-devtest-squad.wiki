**ID:** CT-02

**Título:** Criação de projeto com dados válidos

**Pré-condições:** 
* O sistema deve estar acessível.
* O servidor responsável deve existir e possuir o perfil de coordenador (`ROLE_COORDENADOR`).

**Dados:**
* Título: Titulo
* Resumo: Resumo
* Objetivo: Objetivo
* Metodologia: Metodologia
* Área Temática: CIENCIAS_DA_SAUDE
* Campus: RECIFE
* ODS: ODS_4_EDUCACAO_QUALIDADE
* Ativo: true
* Servidor: Servidor Coordenador cadastrado

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário preenche todos os dados obrigatórios do projeto. | Os dados do projeto são inseridos com sucesso. |
| 2 | O usuário submete a criação do projeto vinculado ao servidor coordenador. | O sistema valida as informações e o projeto é criado com sucesso, sem lançar nenhuma exceção. |