### CT-050 — Aceitar qualquer valor válido de AreaTematica

**ID:** CT-050

**Título:** Aceitar qualquer valor válido de AreaTematica

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado deve possuir o perfil `ROLE_COORDENADOR`.
**Dados:**
Base (Projeto), Área Temática = "ENGENHARIAS".

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O coordenador digita um valor de área temática exatamente como listado. | O sistema aceita o valor via `AreaTematica.valueOf()` e avança para o campo Campus. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_