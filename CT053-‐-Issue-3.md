### CT-053 — Aceitar uma lista de ODS selecionados

**ID:** CT-053

**Título:** Aceitar uma lista de ODS selecionados

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado deve possuir o perfil `ROLE_COORDENADOR`.
**Dados:**
Base (Projeto), ODS = "1,4,8" (índices informados na entrada do CLI).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O coordenador digita os números correspondentes a um ou mais ODS separados por vírgula. | O sistema (`lerODS`) converte os índices em valores de `ODS` e monta a lista `selecionados`. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_