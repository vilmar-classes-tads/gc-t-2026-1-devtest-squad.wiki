### CT-055 — Exigir aceitouTermoDeCompromisso == true para submissão, se houver validação explícita

**ID:** CT-055

**Título:** Exigir aceitouTermoDeCompromisso == true para submissão, se houver validação explícita

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado deve possuir o perfil `ROLE_COORDENADOR`.
**Dados:**
Base (Projeto), Aceite do Termo = "S" (true).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O coordenador responde "S" à pergunta de aceite do Termo de Compromisso e confirma a submissão. | O sistema aceita o valor `true` e permite a criação do projeto; observação: `ProjetoService` não impõe atualmente uma validação explícita que bloqueie `aceitouTermoDeCompromisso == false`, o que deve ser confirmado neste teste. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_