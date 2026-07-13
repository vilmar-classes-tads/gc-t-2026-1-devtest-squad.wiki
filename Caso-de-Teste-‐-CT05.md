**ID:** CT-05

**Título:** Criação de edital com datas válidas

**Pré-condições:** 
* O sistema deve estar acessível.
* O usuário executando a ação deve possuir privilégios de administrador (`ROLE_ADMIN`).

**Dados:**
* Identificador: "001/2024"
* Título: "Edital Teste"
* Ano: 2024
* Data Inicial: Data Atual
* Data Final: Data Atual + 10 dias
* Data Limite de Recurso: Data Atual + 15 dias
* Data Resultado Final: Data Atual + 20 dias
* Usuário: Administrador (`ROLE_ADMIN`)

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O administrador preenche os dados do edital utilizando um cronograma de datas coerente e sequencial. | As informações são inseridas no formulário/serviço. |
| 2 | O administrador confirma a criação do edital. | O sistema valida o cronograma, autoriza o perfil e cria o edital com sucesso (sem exceções). |