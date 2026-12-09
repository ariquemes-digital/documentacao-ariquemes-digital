# Instruções do projeto de documentação

## Sobre o projeto

- Portal Mintlify do projeto Ariquemes Digital: Plataforma Cultural Interativa (Edital nº 10/2025/SEJUCEL-SIEC, Rondônia Arte Viva).
- Páginas em MDX com frontmatter YAML; configuração em `docs.json`.
- Este repositório (`ariquemes-digital/documentacao-ariquemes-digital`) contém somente a documentação.
- O código-fonte da plataforma fica no repositório separado `ariquemes-digital/plataforma-cultural`.

## Regra principal para IAs de desenvolvimento

Sempre que uma funcionalidade da plataforma for implementada, modificada ou testada, atualize a documentação correspondente neste repositório no mesmo ciclo de trabalho:

| Evento no código | Páginas a atualizar |
| --- | --- |
| Funcionalidade implementada ou modificada | `producao/desenvolvimento-e-prototipagem.mdx`, `tecnica/requisitos.mdx` (situação do RF/RNF), `acompanhamento/historico-e-versoes.mdx` |
| Mudança de tecnologia, serviço ou estrutura | `tecnica/arquitetura-tecnologica.mdx` |
| Mudança de menus ou seções do site | `tecnica/estrutura-de-navegacao.mdx` |
| Mudança de cores, fontes ou logotipo | `tecnica/identidade-visual.mdx` |
| Recurso de acessibilidade implementado | `producao/acessibilidade-digital.mdx` |
| Teste executado | `producao/testes-e-validacao.mdx` (plano de testes e registro de testes executados) |
| Conteúdo de pesquisa ou roteiro produzido | `producao/pesquisa-historica-e-roteiros.mdx` |
| Qualquer atividade com evidência | `acompanhamento/evidencias-de-execucao.mdx` (novo ID EVxx), `acompanhamento/acompanhamento-das-etapas.mdx`, `acompanhamento/cronograma.mdx` |

Em cada atualização:

- Use a data real do evento (data do commit, do PR ou do teste), no formato DD/MM/AAAA.
- Cite a evidência verificável: hash curto do commit, número do PR ou nome do arquivo.
- Atualize a nota "Última atualização desta página" com a data real da edição.
- Registre a mudança de situação também em `acompanhamento/acompanhamento-das-etapas.mdx`.

## Estilo

- Português brasileiro, linguagem profissional e acessível a avaliadores sem conhecimento de programação.
- Títulos em caixa de frase. Sem emojis, sem travessões como pontuação, sem linguagem de marketing.
- Cada página termina com a nota "Última atualização desta página: DD/MM/AAAA" com a data real.

## Limites de conteúdo

- Não inventar atividades concluídas, datas, testes, resultados, percentuais, entregas, fotografias, monumentos ou fatos históricos.
- Situações: `<Badge color="gray">Planejada</Badge>`, `<Badge color="yellow">Em andamento</Badge>`, `<Badge color="green">Concluída</Badge>`, sempre com base em evidências.
- Separar sempre o que é planejado do que foi executado com evidência.
- Não publicar dados bancários, CPF, contratos privados ou credenciais.
- Não alterar a visibilidade de nenhum repositório e não afirmar que um repositório é público ou privado sem confirmação do proponente.
- O logotipo atual do portal é provisório e deve continuar identificado como tal até a definição da identidade final.

## Plano gratuito e custo zero

- Usar apenas recursos compatíveis com o plano gratuito do Mintlify (sem CSS/JS customizado, assistente de IA, autenticação ou exportação de PDF do Mintlify).
- Não propor nem configurar serviços pagos.

## Compatibilidade com PDF

- Não esconder conteúdo em `<Accordion>`, `<AccordionGroup>`, `<Tabs>` ou componentes recolhíveis; usar seções e tabelas.
- Todo diagrama `mermaid` deve ter, logo abaixo, uma versão em texto ou tabela.
- Ao criar uma página, incluí-la em `docs.json` e na ordem de consolidação descrita em `acompanhamento/como-atualizar.mdx`.
