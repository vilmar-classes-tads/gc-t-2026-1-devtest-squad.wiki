### CT-044 — Listagem de editais não deve permitir modificação da lista retornada

**ID:** CT-044

**Título:** Listagem de editais não deve permitir modificação da lista retornada

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado no sistema deve possuir o perfil `ROLE_ADMIN`.
* Deve existir ao menos um edital previamente cadastrado no `EditalRepository`.
**Dados:**
Ao menos um edital cadastrado.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O sistema obtém a lista de editais via `EditalService.listarEditais()` e tenta adicionar/remover um item da lista retornada. | A lista é do tipo `Collections.unmodifiableList`, e a tentativa de modificação lança `UnsupportedOperationException`. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_