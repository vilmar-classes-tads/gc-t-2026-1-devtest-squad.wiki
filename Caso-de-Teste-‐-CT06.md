**ID:** CT-06

**Título:** Impedir criação de edital com datas inválidas/inconsistentes

**Pré-condições:** 
* O sistema deve estar acessível.
* O usuário executando a ação deve ser um administrador (`ROLE_ADMIN`).

**Dados:**
* Identificador: "002/2024"
* Título: "Edital Teste"
* Ano: 2024
* Data Inicial: Data Atual
* Data Final: Data Atual - 5 dias *(Inconsistente: anterior à data inicial)*
* Data Limite de Recurso: Data Atual + 10 dias
* Data Resultado Final: Data Atual + 15 dias
* Usuário: Administrador (`ROLE_ADMIN`)

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O administrador preenche os dados do edital informando uma data de término anterior à data de início. | Os dados inconsistentes são enviados para validação. |
| 2 | O sistema processa a validação das regras de negócio cronológicas. | O sistema rejeita a criação do edital e lança uma `IllegalArgumentException`. |