**ID:** CT-08

**Título:** Impedir criação de edital com datas nulas

**Pré-condições:** 
* O sistema deve estar acessível.
* O usuário executando a ação deve ser um administrador (`ROLE_ADMIN`).

**Dados:**
* Identificador: "004/2024"
* Título: "Edital Teste"
* Ano: 2024
* Data Inicial: null
* Data Final: null
* Data Limite de Recurso: null
* Data Resultado Final: null
* Usuário: Administrador (`ROLE_ADMIN`)

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O administrador tenta cadastrar um edital deixando os campos de datas obrigatórios em branco (valores nulos). | O formulário/serviço envia a requisição de criação. |
| 2 | O sistema executa a validação de campos obrigatórios e integridade dos dados. | O sistema impede o cadastro e lança uma `IllegalArgumentException`. |