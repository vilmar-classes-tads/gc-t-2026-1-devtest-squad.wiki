**ID:** CT-11

**Título:** Tentativa de submissão de projeto sem aceitar o Termo de Compromisso

**Pré-condições:**
* O sistema deve estar acessível.
* O usuário está autenticado como coordenador.
* O usuário está na tela de submissão de novo projeto.

**Dados:**
* Título, Resumo, Palavras-chave, Público-alvo, Área Temática, Campus: dados válidos (mesmos do CT-01).
* ODS selecionado: ODS 6 - Água Potável e Saneamento
* Termo de Compromisso: **não** aceito

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Usuário preenche os dados básicos e seleciona o ODS. | Os dados são preenchidos e o ODS é selecionado. |
| 2 | Usuário deixa o checkbox do Termo de Compromisso desmarcado. | Checkbox permanece desmarcado. |
| 3 | Usuário clica no botão "Submeter". | O sistema **não** salva o projeto, exibe mensagem de erro informando que é obrigatório aceitar o Termo de Compromisso, e mantém o usuário na tela de submissão. |