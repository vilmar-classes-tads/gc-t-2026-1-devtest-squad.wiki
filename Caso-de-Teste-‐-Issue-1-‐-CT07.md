**ID:** CT-07

**Título:** Impedir criação de edital por usuário comum (Sem permissão)

**Pré-condições:** 
* O sistema deve estar acessível.
* O usuário logado deve ser um servidor comum (sem o perfil `ROLE_ADMIN`).

**Dados:**
* Identificador: "003/2024"
* Título: "Edital Teste"
* Ano: 2024
* Data Inicial: Data Atual
* Data Final: Data Atual + 10 dias
* Data Limite de Recurso: Data Atual + 15 dias
* Data Resultado Final: Data Atual + 20 dias
* Usuário: Servidor comum (Sem `ROLE_ADMIN`)

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Um usuário sem o perfil de administrador tenta submeter a criação de um edital com dados de cronograma válidos. | O sistema intercepta a requisição e valida o controle de acesso por perfil. |
| 2 | O sistema impede a gravação do edital devido à falta de autorização. | A criação é bloqueada e uma `SecurityException` é lançada. |