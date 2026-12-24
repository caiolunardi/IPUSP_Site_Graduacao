# Auditoria editorial integrada — 23/12/2026

**Parecer: proposta completa para revisão institucional; não apta para publicação automática.**

A presente auditoria cobre os textos e fichas de C01–C03, I01–I04, A01–A08, O01–O07, V01–V04, D01–D03, S01–S07 e G00; confronta o inventário das páginas anteriores, o mapa de navegação, o padrão editorial e os achados de cada lote. A checagem foi feita sobre as propostas incorporadas à branch de trabalho e os textos finais da rodada. Não foi realizada homologação autenticada, ratificação acadêmica ou teste do WordPress.

## Resultado

| Critério | Resultado |
| --- | --- |
| Cobertura das páginas planejadas | 37/37 textos individuais e 37/37 fichas. 37 títulos correspondentes ao mapa, 37 identificadores de destino distintos. |
| Cobertura da migração | 24 rotas diretas da prévia mapeadas; rotas complementares explicitadas. A rota CCInt exige cuidado. Acervo de egressos preservado até decisão. |
| Vínculos internos | 194 pares rótulo/destino especificados nas fichas e no mapa final, rótulos encontrados nos textos e IDs existentes. Ainda não são hyperlinks do WordPress. |
| Formato editorial | Um título H1 por texto, hierarquia sem salto detectado, textos sem links fictícios para prévia, código de edição ou marcadores TODO de implementação. Tudo em português brasileiro. |
| Duplicação literal | Não se detectaram parágrafos idênticos entre páginas no levantamento de blocos de prosa com mais de 90 caracteres, desconsiderando títulos e tabelas. Isso não é prova de ausência de duplicação semântica. |
| Links externos nos textos | 97 destinos HTTPS distintos: 91 retornaram HTTP 200/206 e 6 retornaram 503 na tentativa direta. Para esses 6, pesquisa em fontes oficiais recuperou conteúdo indexado, mas não demonstrou acesso direto. Não inclui teste de mailto, autenticação ou validade de documentos. |
| Consistência de regras | Verificação editorial transversal; textos não replicam totais curriculares em disputa, prazos gerais ou instruções completas de diplomas/estágios. Pendências de operação/norma ainda requerem áreas competentes. |
| Preparação para implantação | Índice de revisão, mapa de links, pendências consolidadas, registro de aprovação e guia WordPress preparados; nenhum texto aprovado neste pacote. |

## Achados e ações

1. **Currículos e habilitações:** C03 aponta as nove matrizes do Júpiter sem fixar totais conflitantes; A07 explica acompanhamento; A06 trata de requerimentos; D01 trata de conclusão. Não substituir o PPP aprovado pela matrícula individual nem apresentar 47013 para todos. Condições de abertura e versões dos PPPs continuam pendentes.
2. **Matrícula e grade:** o legado contém procedimentos conflitantes e grade incorreta (reserva de salas). A03 separa as etapas, A02 explicita consulta pública e situação individual, A01 reúne o calendário. Ajustada a remissão ambígua de ingresso e transferência em A01. Validar fluxos locais e os registros finais, não apenas links.
3. **Portal e atendimento:** ajustado A08 para orientar confirmação da disponibilidade do GRADIP pelo Serviço de Graduação, sem anunciar módulos ativos. S01 concentra contatos e prazos de documentos. Divergências de contato e horário continuam na ficha.
4. **Estágios:** separar O01/O02. O02 permanece preliminar pois a área prepara nova proposta; divergências nos modelos, duração, assinatura e jornada precisam ser tratadas antes de publicar.
5. **Oportunidades, permanência e avisos:** O05, O07 e V01 distinguem monitoria, tutoria, PUB e PAPFE; as datas das chamadas ficam no índice datado S05 ou na fonte oficial. AEX e passe escolar possuem mudanças/divergências em validação. I02 passou a apontar à página central da transferência da FUVEST, com edição 2027 confirmada; acesso direto ainda obteve 503. S05 inclui PAPFE 2027 e PUB, sem copiar prazos em páginas temáticas.
6. **Conclusão e egressos:** D01 distingue integralização, colação, ENADE e certificado; D02 mantém a regra de segunda via vigente e distingue XML/RVD de diploma virtual; D03 encaminha ao Alumni sem copiar procedimentos. Corrigidos dois rótulos compostos ambíguos nas fichas D01/D03. A autenticação XML e casos de transição ainda exigem confirmação.
7. **FAQ e CG:** S04 encaminha categorias de dúvidas do FAQ antigo às respectivas páginas, sem copiar datas de 2020/2021. S06/S07 oferecem área própria, com comunicação autorizada; S05 índice geral não deve replicar deliberações. G00 tem sete atalhos principais e seleção de links por tarefa (não duplicar todo o menu).
8. **Rotas:** corrigida quebra de tabela no mapa de migração; reforçada a necessidade de evitar colisão com a CCInt. Retenção de páginas históricas por turma deve ser decidida antes de redirecionar.
9. **Referências com falha de consulta:** [lista completa](VERIFICACAO_LINKS_EXTERNOS.md); a página normativa de Psicologia e as fontes da FUVEST foram localizadas por pesquisa, mas a tentativa direta não demonstra acessibilidade. Repetir no ambiente de implantação. O destino do verificador de diploma exige teste específico com dados sintéticos autorizados.

## Limites do parecer

- A conferência de fontes feita nos lotes e nesta revisão final não substitui a decisão institucional sobre as regras locais. Acesso HTTP indica disponibilidade na hora da consulta, não atualidade, autenticidade ou autorização.
- O corpus foi revisado editorialmente, não validado por estudantes, avaliadores de acessibilidade ou pela TI em site em execução.
- Não foi possível aferir o funcionamento autenticado do GRADIP, Júpiter, Alumni ou outros sistemas.
- Nenhum dado individual de egressos ou estudante foi republicado; a política de arquivo e divulgação de resultados precisa de validação.
- Nenhuma página está ratificada. A [lista de decisões](../../entrega/PENDENCIAS_DE_VALIDACAO.md) organiza o que resolver; a análise detalhada permanece nas fichas.

## Encaminhamento

Entregar primeiro ao Serviço de Graduação para revisão. Somente após registrar o aceite, consolidar os textos aprovados, resolver rotas e links WordPress e encaminhar o lote correspondente à equipe de informática. A implantação deve seguir a [lista de aceitação técnica](../../entrega/GUIA_WORDPRESS.md).

## Complemento de revisão — 24/12/2026

A pedido do responsável pela revisão, as remissões foram transformadas em links Markdown relativos nos próprios 37 textos. Foram inseridos **201 links internos**, cobrindo os 194 pares rótulo/destino das fichas (há repetições úteis em listas, FAQ e linhas de editais). Todos resolvem para arquivos de texto do corpus, sem autorreferência. Retirando apenas os novos marcadores de link, o texto anteriormente integrado é recuperado integralmente; nenhum link externo, regra, prazo ou conteúdo foi modificado. Esta melhoria permite navegar na proposta pelo GitHub; a implantação continua dependente de aprovação e substituição dos caminhos por URLs WordPress definitivas.

## Complemento — acesso oficial ao Portal GRADIP (24/12/2026)

O Serviço de Graduação confirmou `https://gradip-plataforma-beta.gradip-usp.workers.dev/` como endereço oficial do Portal de Serviços dos Alunos, com entrada em produção prevista para o início de 2027. Acrescentado link direto em G00 (primeiro atalho) e A08 (ação principal); o guia A08 e os 201 links internos foram preservados. Consulta direta retornou HTTP 200, título GRADIP — Plataforma Beta, sem autenticação. Os destinos HTTPS distintos passam de 97 para 98, sendo 92 com retorno 200/206 nas checagens registradas e seis com 503. A confirmação da URL não comprova lançamento em produção ou disponibilidade de todas as funções; validar no momento da implantação institucional.

## Complemento — atalhos de ferramentas (24/12/2026)

A revisão acrescenta os acessos diretos à grade visual (G00, A02 e A08) e contagem de créditos (G00, A07 e A08). Foram conferidas as rotas de aluno no catálogo e na organização das seções do GRADIP (revisão `a22d536116571743d51ebff84fbb50b2895fdcae`); o conteúdo implantado e a execução das duas ferramentas não foram homologados por esta revisão. Preservada a distinção entre páginas-guia internas e links operacionais. O total de destinos HTTPS nos textos passa a 100, dos quais 98 já tiveram consulta HTTP registrada; os dois novos endereços por fragmento compartilham a base anteriormente acessada (HTTP 200), mas exigem validação da rota no navegador. Os links internos passam a 203 instâncias, cobrindo 196 pares rótulo/destino. Nenhuma publicação foi realizada.

## Revisão pós-auditoria independente

A revisão de 24/12/2026 foi registrada em [Tratamento da auditoria](../../entrega/TRATAMENTO_AUDITORIA.md), que substitui as contagens anteriores para fins de conferência da proposta atual. As versões e resultados acima permanecem como histórico de cada etapa. O parecer externo apontou 36 achados: todos foram tratados documentalmente, sem declarar resolvidas as dependências externas. As páginas ainda aguardam ratificação.

## Atualização após a AUD-02 (24/12/2026)

A contagem dos atalhos nesta versão é sete (oito na versão anterior com S07). S07 permanece retida e não recebe links públicos; O02 aguarda a área e o menu remete ao endereço atual sem redirecionamento. São 35 textos no lote candidato, sem vídeos/imagens pendentes de autorização. A contagem das revisões anteriores é histórica. Ver as decisões de tratamento no documento de trabalho de auditoria.
