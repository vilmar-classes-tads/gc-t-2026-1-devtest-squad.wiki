### CT-043 — Listagem em área administrativa sem perfil de administrador deve ser rejeitada

**ID:** CT-043

**Título:** Listagem em área administrativa sem perfil de administrador deve ser rejeitada

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário executando a ação NÃO possui perfil `ROLE_ADMIN`.
**Dados:**
Usuário: Coordenador Teste (sem ROLE_ADMIN).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Um usuário sem perfil `ROLE_ADMIN` tenta acessar a listagem de editais diretamente via serviço. | O sistema lança `SecurityException` com a mensagem "Acesso negado. Funcionalidade exclusiva para Administradores." |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_