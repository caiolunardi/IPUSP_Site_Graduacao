# Ficha editorial — A02 Grade horária

**Não publicar esta ficha no site.** Texto: [A02_GRADE_HORARIA.md](../textos/A02_GRADE_HORARIA.md).

| Campo | Informação |
| --- | --- |
| Destino proposto | `/graduacao/vida-academica/grade-horaria/` (endereço definitivo a confirmar) |
| Origem | P13, P15, P24 |
| Público | Estudantes e comunidade docente |
| Responsável editorial sugerido | Serviço de Graduação / CG |
| Situação | Proposta para validação institucional |
| Conferência | 23/12/2026, horário de São Paulo |

## Fontes e verificação

A página pública antiga rotula um PDF de março de 2026 como grade 2026/1, mas o conteúdo é uma planilha de reserva de salas; não prova a grade acadêmica completa. Duas versões 2024/1 também são exibidas. A prévia não contém edição atual. O Júpiter oferece busca pública de disciplinas e turmas; o sistema de salas abriu página própria, sem verificar resultados logados. A distinção entre oferta e matrícula individual evita usar reserva de salas como registro acadêmico. Verificar que as atividades práticas de horário variável são apresentadas adequadamente na grade local.

- [Grade de origem](https://www.ip.usp.br/site/apoio_aluno_gradip/grade-horaria/)
- [PDF de reserva de salas, março de 2026 (histórico)](https://www.ip.usp.br/site/wp-content/uploads/2026/03/Reserva_Sala-de-Aula_MAR_2026_GRADUACAO.pdf)
- [Júpiter](https://uspdigital.usp.br/jupiterweb/)
- [Salas IP](https://salas.sistemas.ip.usp.br/)

### Acesso ao GRADIP

- [Grade horária visual](https://gradip-plataforma-beta.gradip-usp.workers.dev/#/aluno/grade-aluno)

Em 24/12/2026, os endereços específicos foram indicados pelo Serviço de Graduação. As rotas de aluno são coerentes com o [catálogo de módulos do GRADIP](https://github.com/caiolunardi/GRADIP_Plataforma/blob/a22d536116571743d51ebff84fbb50b2895fdcae/src/modules/catalog.js) e as [seções do portal discente](https://github.com/caiolunardi/GRADIP_Plataforma/blob/a22d536116571743d51ebff84fbb50b2895fdcae/src/modules/aluno-secoes.js) (revisão documental, não teste da versão implantada). O fragmento `#/aluno/…` é necessário à navegação no cliente. Os links públicos usam a mesma rota indicada, sem o parâmetro de rastreamento `utm_source=chatgpt.com`, que não integra o identificador da ferramenta. Confirmar as páginas renderizadas e funcionalidades no ambiente de produção.

A página deve distinguir grade publicada, prévia e oferta do Júpiter; não considerar prévia ou dados fictícios como grade oficial.

## Links internos

| Rótulo no texto | Destino |
| --- | --- |
| Estrutura curricular e disciplinas | C03 |
| Calendário acadêmico | A01 |
| Matrícula e retificação | A03 |
| Serviço de Graduação | S01 |

## Pendências antes de aprovar

O acesso direto à grade visual foi indicado e inserido em destaque. Confirmar a grade acadêmica vigente ratificada, semestre, publicação, versão e apresentação no GRADIP, além da disponibilidade do endereço na implantação. Confirmar consulta de salas, atividades práticas e arquivo de versões; não chamar o PDF de reservas de grade completa.

## Inserção e manutenção

Usar o título como título nativo WordPress, subtítulos hierárquicos, listas e links descritivos. O texto não inclui esta ficha. Manter somente a página canônica do assunto; revisar quando houver mudança na regra, fluxo, oferta ou canal, e antes do semestre pertinente. Designar titular e substituto para manutenção.

**Revisão editorial de 24/12/2026:** as alterações e condições de aceite estão na [matriz de tratamento da auditoria](../../../entrega/TRATAMENTO_AUDITORIA.md). A página continua sendo proposta, sujeita à validação institucional.

### Condição específica desta revisão

API pública /api/catalogo/grade retornou grades=[] em 24/12. Prévia/fictício identificado no código, não visto em navegador. Bloqueio de lançamento: publicar a grade ratificada do semestre, conferir status/versão/dados e o atalho; preservar a grade antiga como acervo só após decisão de curadoria e confirmar escopo de teóricas/práticas. Júpiter é alternativa oficial.
