### CT-003 — Aceitar CPF válido com exatamente 11 dígitos numéricos

**ID:** CT-003

**Título:** Aceitar CPF válido com exatamente 11 dígitos numéricos

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O menu principal deve exibir a opção "1. Cadastrar Novo Servidor".
* CPF e e-mail informados não podem coincidir com nenhum servidor já cadastrado no `ServidorRepository`.
**Dados:**
Base (Servidor), campo CPF = "12345678901" (11 dígitos).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário informa um CPF com exatamente 11 dígitos numéricos e ainda não cadastrado. | O sistema aceita o CPF e avança para o campo de e-mail. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_