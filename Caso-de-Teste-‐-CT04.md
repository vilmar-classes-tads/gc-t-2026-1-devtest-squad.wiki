**ID:** CT-04

**Título:** Impedir criação de projeto por servidor sem perfil de coordenador

**Pré-condições:** 
* O sistema deve estar acessível.
* O servidor que tenta criar o projeto deve estar cadastrado, mas **não** deve possuir o perfil `ROLE_COORDENADOR`.

**Dados:**
* Título: Titulo
* Resumo: Resumo
* Objetivo: Objetivo
* Metodologia: Metodologia
* Área Temática: CIENCIAS_DA_SAUDE
* Campus: RECIFE
* ODS: ODS_4_EDUCACAO_QUALIDADE
* Ativo: true
* Servidor: Servidor sem perfil de coordenador

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Um servidor sem a devida permissão de coordenador tenta criar um projeto. | O sistema identifica a falta de privilégios do usuário. |
| 2 | O sistema bloqueia a criação do projeto. | A operação é abortada e uma `SecurityException` é lançada. |