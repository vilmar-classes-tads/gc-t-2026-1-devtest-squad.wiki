### CT-039 — Tentar editar edital inexistente deve falhar

**ID:** CT-039

**Título:** Tentar editar edital inexistente deve falhar

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado no sistema deve possuir o perfil `ROLE_ADMIN`.
* Não existe edital cadastrado com número "999/2099".
**Dados:**
Número original = "999/2099" (inexistente).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O administrador tenta editar um edital cujo número não está cadastrado. | O sistema lança `IllegalArgumentException` com a mensagem "Edital não encontrado para edição." |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_