### CT-057 — Rejeitar criação se o usuário não for coordenador

**ID:** CT-057

**Título:** Rejeitar criação se o usuário não for coordenador

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado NÃO possui `ROLE_COORDENADOR` nem `ROLE_ADMIN`.
**Dados:**
Base (Projeto) completa; Usuário sem perfil de coordenador ou administrador.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Um usuário sem `ROLE_COORDENADOR` (e sem `ROLE_ADMIN`) tenta criar um projeto diretamente via `ProjetoService.criarProjeto()`. | O sistema lança `SecurityException` com a mensagem "Acesso negado. Apenas coordenadores podem gerenciar projetos." |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_