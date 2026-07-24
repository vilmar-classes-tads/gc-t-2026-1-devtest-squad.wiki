### CT-046 — Rejeitar título vazio, quando essa validação existir no fluxo de UI/serviço

**ID:** CT-046

**Título:** Rejeitar título vazio, quando essa validação existir no fluxo de UI/serviço

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado deve possuir o perfil `ROLE_COORDENADOR`.
**Dados:**
Base (Projeto), exceto: Título = "" (vazio).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O coordenador pressiona Enter sem preencher o campo Título. | O CLI (`lerCampoObrigatorio`) exibe "[ERRO] Este campo é obrigatório." e solicita novamente o título; observação: não há validação equivalente em `ProjetoService`/`Projeto`, portanto o teste também deve confirmar se a camada de serviço aceitaria título vazio caso chamada diretamente. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_