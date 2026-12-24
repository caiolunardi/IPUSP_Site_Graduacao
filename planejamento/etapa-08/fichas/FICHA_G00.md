# Ficha editorial — G00 Graduação

**Não publicar esta ficha no site.** Texto: [G00_GRADUACAO.md](../textos/G00_GRADUACAO.md).

| Campo | Informação |
| --- | --- |
| Destino proposto | `/graduacao/` (endereço definitivo a confirmar) |
| Origem | P01 e conjunto da graduação; mapa editorial |
| Público | Candidatos, estudantes, egressos e comunidade |
| Responsável editorial sugerido | Serviço de Graduação / equipe de informática |
| Situação | Proposta para validação institucional |
| Conferência | 23/12/2026, horário de São Paulo |

## Fontes e verificação

O [mapa de navegação](../../MAPA_DE_NAVEGACAO.md) organiza grupos e atalhos principais. G00 é entrada por tarefa: usa seleção reduzida de atalhos além do menu completo, sem reproduzir as instruções das páginas de destino. A URL /site/graduacao/ atualmente serve a CCInt: preservar esse conteúdo e decidir com TI uma base sem colisão. [Site institucional](https://www.ip.usp.br/site/).

Em 24/12/2026, o Serviço de Graduação confirmou [o endereço oficial do Portal de Serviços dos Alunos](https://gradip-plataforma-beta.gradip-usp.workers.dev/), com entrada em produção prevista para o início de 2027. A tentativa HTTP direta retornou 200 com título GRADIP — Plataforma Beta; não houve autenticação nem homologação de funcionalidades. Os três primeiros atalhos são diretos ao portal, à grade visual e à contagem de créditos; A02, A07 e A08 continuam as páginas editoriais de orientação.

Em 24/12/2026, os endereços específicos foram indicados pelo Serviço de Graduação. As rotas de aluno são coerentes com o [catálogo de módulos do GRADIP](https://github.com/caiolunardi/GRADIP_Plataforma/blob/a22d536116571743d51ebff84fbb50b2895fdcae/src/modules/catalog.js) e as [seções do portal discente](https://github.com/caiolunardi/GRADIP_Plataforma/blob/a22d536116571743d51ebff84fbb50b2895fdcae/src/modules/aluno-secoes.js) (revisão documental, não teste da versão implantada). O fragmento `#/aluno/…` é necessário à navegação no cliente. Os links públicos usam a mesma rota indicada, sem o parâmetro de rastreamento `utm_source=chatgpt.com`, que não integra o identificador da ferramenta. Confirmar as páginas renderizadas e funcionalidades no ambiente de produção.

- [Grade horária visual](https://gradip-plataforma-beta.gradip-usp.workers.dev/#/aluno/grade-aluno)
- [Contagem de créditos](https://gradip-plataforma-beta.gradip-usp.workers.dev/#/aluno/contagem-creditos)

Em 24/12/2026, o responsável também confirmou o [WhatsApp institucional](https://wa.me/551130914177) como canal preferencial; a página inicial inclui o acesso direto, e S01 concentra as orientações.

## Links internos

| Rótulo no texto | Destino |
| --- | --- |
| Calendário acadêmico | A01 |
| Serviço de Graduação e documentos | S01 |
| Editais e avisos | S05 |
| Grade horária | A02 |
| Portal GRADIP e sistemas USP | A08 |
| Apresentação | C01 |
| habilitações | C02 |
| Formas de ingresso | I01 |
| Transferência interna e externa | I02 |
| Primeiros passos dos ingressantes | I04 |
| Matrícula e retificação | A03 |
| Créditos e acompanhamento curricular | A07 |
| Estrutura curricular e disciplinas | C03 |
| Requerimentos acadêmicos | A06 |
| Exclusão e trancamentos | A04 |
| Cancelamento, reativação e retorno | A05 |
| Estágios curriculares | O01 |
| Bolsas de formação | O07 |
| Iniciação científica | O03 |
| Intercâmbio e mobilidade | O06 |
| Apoio à permanência e acessibilidade | V01 |
| Vida universitária e participação estudantil | V02 |
| Conclusão e colação de grau | D01 |
| Diplomas | D02 |
| Egressos | D03 |
| Sobre a Comissão de Graduação | S06 |
| Gestão do curso e demais colegiados | S03 |
| Perguntas frequentes | S04 |
| Normas e documentos de referência | S02 |
| Serviço de Graduação | S01 |

## Pendências antes de aprovar

Confirmar base de rotas e acesso aos oito atalhos prioritários no template; preservar os três endereços operacionais oficiais e reconfirmar disponibilidade na implantação do novo site; A08 permanece o guia de sistemas. Verificar navegação por teclado e celular. Não usar banners ou imagens que ocultem os atalhos principais.

## Inserção e manutenção

Usar título nativo WordPress, subtítulos hierárquicos e links descritivos; designar titular e substituto para manutenção. Não publicar esta ficha.

**Revisão editorial de 24/12/2026:** as alterações e condições de aceite estão na [matriz de tratamento da auditoria](../../../entrega/TRATAMENTO_AUDITORIA.md). A página continua sendo proposta, sujeita à validação institucional.

### Condição específica desta revisão

Oito atalhos iniciais; três URLs diretas GRADIP e o WhatsApp institucional. Exigir grade oficial e contagem homologada; revisar rótulo 47012 simultaneamente com A07/A08 caso outros currículos sejam implantados. S07 condicionado ao primeiro comunicado.

**Revisão editorial AUD-02 (24/12/2026):** Sete atalhos nesta versão; S07 não publicado e acesso removido. Estágios não obrigatórios aponta à página atual, sem redirecionamento até proposta da Área. Grade e créditos só após homologação portal. A página permanece em revisão; nenhuma liberação de produção ocorreu.
