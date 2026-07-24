### CT-056 — Permitir criação quando o usuário tem perfil ROLE_COORDENADOR

**ID:** CT-056

**Título:** Permitir criação quando o usuário tem perfil ROLE_COORDENADOR

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* Usuário autenticado com perfil `ROLE_COORDENADOR`; menu deve exibir a opção "7. Submeter Novo Projeto".
**Dados:**
Base (Projeto) completa; Usuário: Coordenador Teste (ROLE_COORDENADOR).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Um usuário com perfil `ROLE_COORDENADOR` preenche e confirma a submissão de um novo projeto. | O sistema cria o `Projeto` com status inicial `RASCUNHO` e exibe "Projeto submetido com sucesso! Status: RASCUNHO". |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_