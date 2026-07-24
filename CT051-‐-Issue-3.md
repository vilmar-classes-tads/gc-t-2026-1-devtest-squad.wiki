### CT-051 — Rejeitar valores fora de AreaTematica.values(), quando houver validação

**ID:** CT-051

**Título:** Rejeitar valores fora de AreaTematica.values(), quando houver validação

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado deve possuir o perfil `ROLE_COORDENADOR`.
**Dados:**
Base (Projeto), exceto: Área Temática = "FILOSOFIA_MEDIEVAL" (inexistente no enum).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O coordenador digita um valor que não corresponde a nenhum item de `AreaTematica.values()`. | O sistema captura a exceção, exibe "[ERRO] Área Temática inválida." e solicita nova escolha (`lerAreaTematica`). |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_