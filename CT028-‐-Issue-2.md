### CT-028 — Validar duplicidade de número no cadastro e rejeitar se já existir

**ID:** CT-028

**Título:** Validar duplicidade de número no cadastro e rejeitar se já existir

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado no sistema deve possuir o perfil `ROLE_ADMIN`.
* Já existe um edital cadastrado com número "001/2026".
**Dados:**
Base (Edital), Número = "001/2026" (duplicado).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O administrador tenta cadastrar um novo edital reutilizando um número já existente e confirma. | O `EditalService.criarEdital()` lança `IllegalArgumentException` com a mensagem "Já existe um edital cadastrado com este número.", exibida no CLI como "Erro ao salvar edital: Já existe um edital cadastrado com este número." |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_