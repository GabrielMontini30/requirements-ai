# Testes do Requirements AI

## T01 — Requisitos funcionais e não funcionais

**Pergunta:** Qual a diferença entre requisitos funcionais e não funcionais?

**Resposta real do notebook, fornecida pelo autor do projeto:**

A diferença central está no foco de cada um: enquanto os **Requisitos Funcionais (RF)** definem **o que** o sistema deve fazer, os **Requisitos Não Funcionais (RNF)** determinam **como** o sistema deve funcionar e quais atributos de qualidade ele precisa apresentar[1].

### Requisitos Funcionais (RF)

- **O que definem:** Descrevem as funcionalidades, ações e operações que o sistema deve executar, especificando entradas e saídas esperadas em resposta às interações com usuários ou outros sistemas[2][4].
- **Exemplos práticos:** Envolvem ações como cadastros, consultas, cálculos e relatórios[4] — por exemplo, permitir a pesquisa de produtos por nome ou categoria, validar o CPF no cadastro[4], emitir alerta de estoque mínimo, processar pagamento via cartão de crédito[3] ou emitir uma fatura[5].

### Requisitos Não Funcionais (RNF)

- **O que definem:** Estabelecem as qualidades, características ou atributos que o sistema deve possuir, impactando tanto a experiência do usuário quanto a arquitetura técnica[2][3].
- **Principais aspectos:** Costumam estar ligados a **desempenho, segurança, usabilidade, confiabilidade, disponibilidade e manutenibilidade**[2].
- **Exemplos práticos:** Responder a uma solicitação em até 5 segundos[5] ou garantir que o tempo médio de resposta para consultas de estoque não ultrapasse 500 ms com 100 usuários simultâneos[7].

| Característica | Requisito Funcional (RF) | Requisito Não Funcional (RNF) |
|---|---|---|
| Pergunta central | O que o sistema faz?[6] | Como deve funcionar?[5] |
| Foco principal | Funcionalidades[5] | Qualidade[5] |
| Exemplo | Emitir fatura[5] | Responder em até 5s[5] |

> O notebook também ofereceu explicar restrições de projeto e a escrita de RNF objetivos e testáveis.

### Conferência documental

| Afirmação | Fonte efetivamente localizada nos arquivos fornecidos |
|---|---|
| RF define funcionalidades; RNF define atributos de qualidade | F01 — Aula 1, slides 10–12 e 14 |
| Pesquisa de produtos, CPF, estoque e cartão | F01 — Aula 1, slide 13 |
| Emitir fatura e responder em até 5 segundos | F01 — Aula 1, slide 16 |
| 500 ms com 100 usuários simultâneos | F02 — Aula 2, slide 6 |

**Resultado:** a distinção central e os exemplos estão respaldados pelos materiais. A expressão “como deve funcionar” deve ser entendida como comportamento/qualidade esperados, não necessariamente detalhes de implementação.

**Limitação:** os marcadores [1]–[7] foram copiados da resposta. A correspondência individual entre cada marcador e seu trecho original ainda precisa ser verificada clicando nas citações do notebook; a tabela acima é uma conferência independente dos slides, não uma reconstrução desses vínculos.

**Evidência:** pendente de adicionar `teste-01.png`.

## T02 — Relacionamentos UML

**Pergunta:** Quando utilizar Include, Extend e Generalização?

**Resposta recebida:** começou com “Em diagramas de Casos de Uso na UML, os relacionamentos de ...”, mas o restante não foi enviado. Não é possível registrar o resultado completo.

**Referência para conferência:** F03 — Aula 3, slides 23–31 e 39–40. Include indica comportamento obrigatório/reutilizado; Extend indica comportamento adicional condicional; Generalização representa especialização de atores ou casos de uso. Este resumo vem dos slides, não é uma resposta atribuída ao notebook.

**Pendente:** colar resposta completa, mapear citações, registrar avaliação e adicionar `teste-02.png`.

## T03 — Estrutura de uma especificação

**Pergunta planejada:** Quais elementos devem compor uma especificação textual de caso de uso e qual a finalidade de cada um?

**Referência para conferência:** F04 — Aula 4, slides 8–9; F05 — Aula 5, slide 7.

**Resposta, citações, avaliação e print:** pendentes.

## T04 — Aplicação prática

**Pergunta planejada:** Considere uma clínica em que o paciente possui cadastro ativo, escolhe especialidade, médico e horário, e recebe confirmação do agendamento. Elabore uma especificação textual e identifique o tratamento de horário indisponível. Não invente regras adicionais.

**Referência para conferência:** F05 — Aula 5, slides 8–12.

**Resposta, citações, avaliação e print:** pendentes.

## T05 — Qualidade e verificabilidade

**Pergunta planejada:** Analise o requisito “O sistema deve ser rápido e fácil de usar”. Identifique as ambiguidades, proponha critérios mensuráveis como sugestões e indique quais informações precisam ser confirmadas com o cliente.

**Referência para conferência:** F02 — Aula 2, slides 4 e 6.

**Resposta, citações, avaliação e print:** pendentes.

Os testes T03–T05 são propostas, não resultados de execução. Após executar, registre as respostas reais e as fontes, inclusive eventuais problemas encontrados. IDs locais das fontes: [referencias.md](../fontes/referencias.md).
