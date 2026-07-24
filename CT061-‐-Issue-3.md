### CT-061 — Rejeitar edição de projeto com status SUBMETIDO

**ID:** CT-061

**Título:** Rejeitar edição de projeto com status SUBMETIDO

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado deve possuir o perfil `ROLE_COORDENADOR`.
* Deve existir um projeto do coordenador logado com status `SUBMETIDO`.
**Dados:**
Projeto do coordenador logado com status `SUBMETIDO`.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O coordenador tenta editar um projeto cujo status atual é `SUBMETIDO`. | O sistema lança `IllegalStateException` com a mensagem "Projeto não pode ser editado. Status atual: \"SUBMETIDO\". Somente projetos com status RASCUNHO ou EM_CORRECAO podem ser alterados." |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_