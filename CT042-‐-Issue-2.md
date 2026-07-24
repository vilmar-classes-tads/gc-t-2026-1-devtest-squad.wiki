### CT-042 — Listar editais quando não houver editais cadastrados

**ID:** CT-042

**Título:** Listar editais quando não houver editais cadastrados

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado no sistema deve possuir o perfil `ROLE_ADMIN`.
* Nenhum edital foi cadastrado no `EditalRepository`.
**Dados:**
Nenhum dado adicional (repositório vazio).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O administrador acessa a listagem administrativa de editais sem nenhum edital cadastrado. | O sistema retorna uma lista vazia, exibindo "Nenhum edital cadastrado até o momento." |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_