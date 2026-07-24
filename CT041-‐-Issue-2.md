### CT-041 — Listar editais com pelo menos um edital cadastrado

**ID:** CT-041

**Título:** Listar editais com pelo menos um edital cadastrado

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado no sistema deve possuir o perfil `ROLE_ADMIN`.
* Deve existir ao menos um edital previamente cadastrado no `EditalRepository`.
**Dados:**
Ao menos um edital cadastrado, ex.: Base (Edital).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O administrador acessa a listagem administrativa de editais (opção 5). | O sistema retorna uma lista imutável contendo todos os editais cadastrados, exibindo número, título, ano e datas de cada um. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_