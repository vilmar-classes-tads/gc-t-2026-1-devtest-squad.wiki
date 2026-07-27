### CT-077 — Gestor/Diretor visualiza apenas status pertinentes à sua etapa

**ID:** CT-077

**Título:** Gestor/Diretor visualiza apenas status pertinentes à sua etapa

**Pré-condições:**

* O sistema deve estar acessível.
* Massa de dados cadastrada (mesma do CT-074), acrescida do Projeto E (Campus Recife, Status Rascunho).
* Usuário autenticado com perfil Gestor/Diretor do Campus Recife, cuja etapa trata os status "Em Avaliação" e "Aprovado".

**Dados:**

Nenhum filtro aplicado.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Gestor acessa a tela de listagem de projetos. | Apenas os Projetos A ("Em Avaliação") e C ("Aprovado") aparecem; o Projeto E ("Rascunho", fora da etapa do Gestor) não aparece, mesmo pertencendo ao Campus Recife. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_