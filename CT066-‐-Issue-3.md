### CT-066 — Permitir administrador listar todos os projetos

**ID:** CT-066

**Título:** Permitir administrador listar todos os projetos

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado no sistema deve possuir o perfil `ROLE_ADMIN`.
* Existem projetos cadastrados de um ou mais coordenadores.
**Dados:**
Ao menos um projeto cadastrado por qualquer coordenador.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O administrador acessa "6. Listar Todos os Projetos". | O sistema (`ProjetoService.listarTodos`) retorna todos os projetos cadastrados, independentemente do coordenador responsável. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_