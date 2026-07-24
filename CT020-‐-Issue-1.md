### CT-020 — Atribuir os perfis ROLE_COORDENADOR e ROLE_AVALIADOR automaticamente

**ID:** CT-020

**Título:** Atribuir os perfis ROLE_COORDENADOR e ROLE_AVALIADOR automaticamente

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O menu principal deve exibir a opção "1. Cadastrar Novo Servidor".
* CPF e e-mail informados não podem coincidir com nenhum servidor já cadastrado no `ServidorRepository`.
**Dados:**
Base (Servidor).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário conclui o cadastro com dados válidos. | O método `CadastroServidor.cadastrar()` adiciona automaticamente os perfis `ROLE_COORDENADOR` e `ROLE_AVALIADOR` à lista `perfis` do `Servidor`, sem exigir seleção manual. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_