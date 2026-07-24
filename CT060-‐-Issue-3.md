### CT-060 — Permitir edição de projeto com status EM_CORRECAO

**ID:** CT-060

**Título:** Permitir edição de projeto com status EM_CORRECAO

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado deve possuir o perfil `ROLE_COORDENADOR`.
* Deve existir um projeto previamente criado pelo coordenador logado, com status `EM_CORRECAO`.
**Dados:**
Projeto existente do coordenador logado com status `EM_CORRECAO`.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O coordenador seleciona o projeto em EM_CORRECAO e confirma a edição com novos dados válidos. | O sistema permite a edição sem lançar exceção, exibindo "Projeto atualizado com sucesso!" |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_