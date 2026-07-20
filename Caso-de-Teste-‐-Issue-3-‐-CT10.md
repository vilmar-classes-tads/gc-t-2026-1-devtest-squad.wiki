**ID:** CT-10

**Título:** Tentativa de submissão de projeto sem selecionar nenhum ODS

**Pré-condições:**
* O sistema deve estar acessível.
* O usuário está autenticado como coordenador.
* O usuário está na tela de submissão de novo projeto.

**Dados:**
* Título, Resumo, Palavras-chave, Público-alvo, Área Temática e Campus: preenchidos com dados válidos (mesmos do CT-01).
* ODS selecionado: nenhum
* Termo de Compromisso: aceito

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Usuário preenche os dados básicos obrigatórios. | Os dados são preenchidos. |
| 2 | Usuário não seleciona nenhum ODS. | Campo de ODS permanece vazio. |
| 3 | Usuário clica no botão "Submeter". | O sistema **não** salva o projeto, exibe mensagem de erro informando que é obrigatório selecionar ao menos um ODS, e mantém o usuário na tela de submissão. |