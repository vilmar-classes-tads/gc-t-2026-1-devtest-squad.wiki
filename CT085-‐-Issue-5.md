### CT-085 — Retornar lista vazia para combinação de filtros sem resultado

**ID:** CT-085

**Título:** Retornar lista vazia para combinação de filtros sem resultado

**Pré-condições:**

* O sistema deve estar acessível.
* Massa de dados cadastrada (mesma do CT-074).
* Usuário autenticado com perfil Admin Geral.

**Dados:**

Filtros: Campus = "Recife", Status = "Rascunho" (combinação inexistente na massa de dados).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Admin aplica a combinação de filtros. | O sistema exibe uma lista vazia com mensagem clara (ex: "Nenhum projeto encontrado"), sem erro/exception e sem quebrar a tela. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_