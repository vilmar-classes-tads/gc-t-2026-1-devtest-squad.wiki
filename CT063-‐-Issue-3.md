### CT-063 — Rejeitar edição de projeto com status REPROVADO

**ID:** CT-063

**Título:** Rejeitar edição de projeto com status REPROVADO

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado deve possuir o perfil `ROLE_COORDENADOR`.
* Deve existir um projeto do coordenador logado com status `REPROVADO`.
**Dados:**
Projeto do coordenador logado com status `REPROVADO`.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O coordenador tenta editar um projeto cujo status atual é `REPROVADO`. | O sistema lança `IllegalStateException` com a mensagem "Projeto não pode ser editado. Status atual: \"REPROVADO\". Somente projetos com status RASCUNHO ou EM_CORRECAO podem ser alterados." |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_