**ID:** CT-03

**Título:** Impedir criação de projeto com servidor nulo

**Pré-condições:** 
* O sistema deve estar acessível.

**Dados:**
* Título: Titulo
* Resumo: Resumo
* Objetivo: Objetivo
* Metodologia: Metodologia
* Área Temática: CIENCIAS_DA_SAUDE
* Campus: RECIFE
* ODS: ODS_4_EDUCACAO_QUALIDADE
* Ativo: true
* Servidor: null

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O sistema tenta processar a criação de um projeto onde a referência do servidor está ausente (nula). | O sistema barra a operação por motivos de segurança. |
| 2 | O sistema finaliza a tentativa de criação. | É lançada uma exceção do tipo `SecurityException`. |