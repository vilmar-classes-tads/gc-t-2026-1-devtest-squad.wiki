### CT-052 — Aceitar qualquer valor válido de Campus

**ID:** CT-052

**Título:** Aceitar qualquer valor válido de Campus

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado deve possuir o perfil `ROLE_COORDENADOR`.
**Dados:**
Base (Projeto), Campus = "RECIFE".

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O coordenador digita um valor de campus exatamente como listado. | O sistema aceita o valor via `Campus.valueOf()` e avança para a seleção de ODS. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_