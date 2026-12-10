# Requirements AI

> Segundo cérebro especializado em Engenharia de Requisitos, UML e especificação de casos de uso.

![Projeto](https://img.shields.io/badge/Projeto-DIO-555555) ![IA](https://img.shields.io/badge/IA-Gemini%20Notebook-4285F4) ![Documentação](https://img.shields.io/badge/Documentação-Markdown-222222)

## Sobre o projeto

O Requirements AI organiza conhecimentos acadêmicos de Engenharia de Software em um notebook especializado, criado na plataforma Google Gemini Notebook (NotebookLM). O projeto surgiu a partir de materiais utilizados na graduação em Sistemas de Informação e foi estruturado para o desafio da DIO de construção de um segundo cérebro baseado em fontes.

A proposta é apoiar o estudo e a aplicação de requisitos de software, reduzindo a dificuldade de transformar necessidades de usuários em documentação clara e verificável. O notebook concentra materiais selecionados, permite perguntas em linguagem natural e apresenta referências para que o leitor possa conferir a origem das respostas.

## Objetivo

Construir um assistente de IA especializado em Engenharia de Requisitos e modelagem de software, capaz de auxiliar na identificação, especificação e validação de requisitos, casos de uso e histórias de usuário, utilizando fontes confiáveis e verificáveis.

## Acesso ao notebook

[Acessar Construção da Especificação de Casos de Uso](https://notebook.google.com/notebook/d8cda147-de99-444b-92f2-138430f30eb2)

O notebook foi identificado como público na interface. O acesso externo e a autorização de divulgação dos materiais didáticos ainda devem ser confirmados antes da submissão.

## Base de conhecimento

A base inicial é composta por sete apresentações acadêmicas utilizadas na disciplina de Engenharia de Software. Elas foram selecionadas por sua pertinência temática, organização progressiva dos conceitos e exemplos práticos.

| Fonte | Conteúdo principal |
|---|---|
| Aula 1 — Engenharia de Requisitos | Conceitos, stakeholders, processos, RF, RNF e restrições |
| Aula 2 — Especificação e Modelagem de Requisitos | Qualidade, verificabilidade, User Stories e critérios de aceitação |
| Aula 3 — Modelagem de Requisitos com Casos de Uso | UML, atores, fronteira, relacionamentos e validação do modelo |
| Aula 4 — Especificação Textual de Casos de Uso | Comportamento, condições, fluxos, regras e requisitos especiais |
| Aula 5 — Construção da Especificação de Casos de Uso | Construção progressiva da especificação e exemplo de agendamento |
| Aula — Desenvolvimento Ágil e o Manifesto | Mentalidade ágil, adaptação, feedback e valores |
| Aula — Metodologias Ágeis | Scrum, Kanban e XP |

Veja o [catálogo de referências](fontes/referencias.md). A base documentada nesta versão contém apenas as sete apresentações. O [registro de pesquisa complementar](fontes/pesquisa-complementar.md) descreve possibilidades de expansão; não há confirmação de execução do Deep Research.

## Funcionamento e metodologia

1. Seleção de materiais relacionados ao objetivo de aprendizado.
2. Importação das fontes para o notebook.
3. Definição de uma diretriz para orientar as respostas do especialista.
4. Realização de perguntas e conferência das citações junto às fontes.
5. Geração de materiais de estudo e registro de evidências.

A [diretriz proposta](prompts/especialista.md) prioriza respostas fundamentadas, distinção entre fatos e hipóteses e revisão humana. Sua aplicação na ferramenta ainda deve ser confirmada.

## Testes e resultados

| Teste | Pergunta | Situação |
|---|---|---|
| T01 | Qual a diferença entre requisitos funcionais e não funcionais? | Resposta recebida; conferência documental realizada, vínculo numérico das citações pendente |
| T02 | Quando utilizar Include, Extend e Generalização? | Pergunta registrada; resposta recebida incompleta |
| T03 | Quais elementos devem compor uma especificação textual de caso de uso? | Planejado |
| T04 | Como elaborar uma especificação textual a partir de um cenário? | Planejado |
| T05 | Como identificar ambiguidades e tornar requisitos verificáveis? | Planejado |

### Resultado documentado: RF e RNF

A resposta do notebook distinguiu funcionalidades do sistema (RF) de atributos de qualidade (RNF). Apresentou exemplos de busca de produtos, validação de CPF, pagamento e limites de tempo de resposta. A comparação é compatível com a **Aula 1, slides 10–14 e 16**, e o exemplo de 500 ms com 100 usuários simultâneos consta na **Aula 2, slide 6**. Os números das citações retornadas pelo notebook foram preservados no registro detalhado, mas sua correspondência exata ainda precisa ser conferida na interface.

Consulte [testes e respostas](evidencias/testes.md) e [instruções para evidências](evidencias/README.md).

## Materiais de estudo

A pasta [materiais](materiais/README.md) está preparada para receber mapas mentais, apresentações e guias gerados no Estúdio. Nenhum desses arquivos foi fornecido até o momento; não são apresentados como entregas concluídas.

## Tecnologias e competências

- Google Gemini Notebook (NotebookLM): organização de fontes e interação com IA.
- Engenharia de prompt: definição de comportamento e limites.
- Curadoria de conhecimento: seleção e conferência de materiais.
- Markdown e GitHub: documentação e organização do portfólio.

## Limitações e uso responsável

O projeto utiliza uma plataforma hospedada, não um modelo treinado do zero ou uma aplicação com backend próprio. A IA pode interpretar incorretamente informações ou gerar exemplos não confirmados. Citações precisam ser verificadas e a especificação final deve passar por revisão humana. Os materiais originais do professor não são redistribuídos neste repositório; a exposição no notebook público e nos materiais derivados depende de autorização adequada.

## Estrutura

```text
requirements-ai/
├── README.md
├── fontes/
│   ├── referencias.md
│   └── pesquisa-complementar.md
├── prompts/
│   └── especialista.md
├── materiais/
│   └── README.md
└── evidencias/
    ├── README.md
    └── testes.md
```

## Estado da documentação e próximos passos

- [x] Notebook criado e tema identificado.
- [x] Sete fontes acadêmicas catalogadas.
- [x] Primeira resposta registrada e comparada com os slides.
- [ ] Confirmar a aplicação da diretriz no notebook.
- [ ] Adicionar fontes em outros formatos e registrar Deep Research.
- [ ] Completar testes e conferir as citações na interface.
- [ ] Adicionar prints e materiais exportados.
- [ ] Confirmar autorização de compartilhamento e acesso externo.
- [ ] Publicar o repositório e enviar seu link à DIO.

## Autor

Gabriel Montini — estudante de Sistemas de Informação.

Projeto educacional desenvolvido no contexto de um desafio da DIO.
