### CT-038 — Editar edital existente com dados válidos altera todos os campos mutáveis

**ID:** CT-038

**Título:** Editar edital existente com dados válidos altera todos os campos mutáveis

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado no sistema deve possuir o perfil `ROLE_ADMIN`.
* Deve existir ao menos um edital previamente cadastrado no `EditalRepository`.
**Dados:**
Número original = "001/2026"; novos valores de Título, Ano e das quatro datas.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O administrador informa o número do edital existente e preenche novo título, ano e datas válidas. | O sistema altera título, ano e todas as datas no edital existente, exibindo "Edital atualizado com sucesso!", e mantém o número original como chave de busca (`editalExistente.setNumero` não é chamado). |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_