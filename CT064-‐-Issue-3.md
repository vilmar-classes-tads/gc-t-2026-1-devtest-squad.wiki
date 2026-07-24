### CT-064 — Rejeitar edição quando o solicitante não for o coordenador do projeto

**ID:** CT-064

**Título:** Rejeitar edição quando o solicitante não for o coordenador do projeto

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O solicitante possui `ROLE_COORDENADOR`, mas não é o coordenador criador do projeto.
* Deve existir um projeto previamente criado pelo coordenador logado, com status `RASCUNHO`.
**Dados:**
Projeto pertencente ao "Coordenador Teste"; solicitante da edição: outro coordenador cadastrado.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Um coordenador diferente do criador do projeto tenta editá-lo. | O sistema lança `SecurityException` com a mensagem "Apenas o coordenador do projeto pode editá-lo.", mesmo que o solicitante possua `ROLE_COORDENADOR`. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_