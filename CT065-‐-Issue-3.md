### CT-065 — Retornar apenas projetos do coordenador logado

**ID:** CT-065

**Título:** Retornar apenas projetos do coordenador logado

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado deve possuir o perfil `ROLE_COORDENADOR`.
* Existem projetos cadastrados de mais de um coordenador.
**Dados:**
Coordenador logado com 2 projetos próprios; outro coordenador com 1 projeto adicional.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O coordenador acessa "9. Listar Meus Projetos". | O sistema (`buscarPorCoordenador`) retorna somente os projetos cujo `coordenador` é igual ao usuário logado, excluindo projetos de outros coordenadores. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_