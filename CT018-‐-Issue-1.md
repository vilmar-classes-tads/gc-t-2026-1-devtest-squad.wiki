### CT-018 — Aceitar nome social vazio e prosseguir sem erro

**ID:** CT-018

**Título:** Aceitar nome social vazio e prosseguir sem erro

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O menu principal deve exibir a opção "1. Cadastrar Novo Servidor".
**Dados:**
Base (Servidor), Nome Social = "" (em branco).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário pressiona Enter sem preencher o campo Nome Social. | O sistema não invoca `setNomeSocial()` (mantendo o campo nulo) e conclui o cadastro sem erro. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_