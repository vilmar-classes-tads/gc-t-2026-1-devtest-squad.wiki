### CT-040 — Edição de edital sem permissão de administrador deve ser rejeitada

**ID:** CT-040

**Título:** Edição de edital sem permissão de administrador deve ser rejeitada

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário executando a ação NÃO possui perfil `ROLE_ADMIN`.
* Deve existir ao menos um edital previamente cadastrado no `EditalRepository`.
**Dados:**
Base (Edital); Usuário: Coordenador Teste (sem ROLE_ADMIN).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Um usuário sem perfil `ROLE_ADMIN` tenta editar um edital existente. | O sistema lança `SecurityException` com a mensagem "Acesso negado. Funcionalidade exclusiva para Administradores." |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_