### CT-055 — Aceitar seleção vazia (se o modelo permitir)

**ID:** CT-055

**Título:** Aceitar seleção vazia (se o modelo permitir)

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado deve possuir o perfil `ROLE_COORDENADOR`.
**Dados:**
Base (Projeto), exceto: ODS = "0" (nenhum ODS selecionado).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O coordenador digita "0" para indicar que não deseja selecionar nenhum ODS. | O sistema retorna uma lista vazia de ODS, e o projeto é criado normalmente com `odsSelecionados` vazio. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_