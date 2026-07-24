### CT-036 — Cadastrar novo edital com dados válidos

**ID:** CT-036

**Título:** Cadastrar novo edital com dados válidos

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* Usuário autenticado com perfil `ROLE_ADMIN`; menu deve exibir a opção "3. Cadastrar Novo Edital".
**Dados:**
Base (Edital) integralmente preenchida com cronograma coerente e sequencial.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O administrador preenche os dados do edital com um cronograma de datas coerente e sequencial. | As informações são inseridas no formulário/serviço. |
| 2 | O administrador confirma a criação do edital. | O sistema valida o cronograma, autoriza o perfil, persiste o edital em `EditalRepository` e exibe "Edital publicado com sucesso!" (sem exceções). |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_