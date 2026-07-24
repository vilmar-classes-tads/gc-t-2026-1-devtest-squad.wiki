### CT-067 — Rejeitar acesso para coordenadores sem ROLE_ADMIN na listagem geral

**ID:** CT-067

**Título:** Rejeitar acesso para coordenadores sem ROLE_ADMIN na listagem geral

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário possui `ROLE_COORDENADOR`, mas não `ROLE_ADMIN`.
**Dados:**
Usuário: Coordenador Teste (sem ROLE_ADMIN).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Um coordenador sem `ROLE_ADMIN` tenta acessar `ProjetoService.listarTodos()` diretamente. | O sistema lança `SecurityException` com a mensagem "Apenas administradores podem listar todos os projetos." |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_