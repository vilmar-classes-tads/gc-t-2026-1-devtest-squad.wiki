### CT-091 — Rejeitar download de arquivo de projeto fora do escopo via manipulação de URL (IDOR)

**ID:** CT-091

**Título:** Rejeitar download de arquivo de projeto fora do escopo via manipulação de URL (IDOR)

**Pré-condições:**

* O sistema deve estar acessível.
* Massa de dados cadastrada (mesma do CT-074).
* Usuário autenticado com perfil Gestor/Diretor do Campus Recife.
* Gestor conhece a URL/endpoint direto de download do anexo do Projeto B (Campus Ipojuca, fora do seu escopo).

**Dados:**

URL/endpoint direto de download do anexo do Projeto B.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Gestor acessa diretamente a URL/endpoint de download do arquivo do Projeto B, sem passar pela tela de listagem. | O sistema bloqueia o download (ex: HTTP 403), mesmo com a URL/ID corretos — a validação de escopo deve ocorrer no backend, não só ocultando o botão na tela. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_