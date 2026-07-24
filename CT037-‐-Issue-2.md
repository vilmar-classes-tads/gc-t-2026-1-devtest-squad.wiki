### CT-037 — Cadastro de edital sem permissão de administrador deve ser rejeitado

**ID:** CT-037

**Título:** Cadastro de edital sem permissão de administrador deve ser rejeitado

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário executando a ação NÃO possui perfil `ROLE_ADMIN` (ex.: coordenador ou usuário não autenticado).
**Dados:**
Base (Edital); Usuário: Coordenador Teste (sem ROLE_ADMIN) ou nenhum usuário autenticado.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Um usuário sem perfil `ROLE_ADMIN` tenta acessar a funcionalidade de cadastro de edital. | O sistema lança `SecurityException` com a mensagem "Acesso negado. Funcionalidade exclusiva para Administradores." (bloqueado também na camada de serviço, além da validação visual do CLI). |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_