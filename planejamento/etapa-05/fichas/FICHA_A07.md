# Ficha editorial — A07 Créditos e acompanhamento curricular

**Não publicar esta ficha no site.** Texto: [A07_CREDITOS_E_ACOMPANHAMENTO_CURRICULAR.md](../textos/A07_CREDITOS_E_ACOMPANHAMENTO_CURRICULAR.md).

| Campo | Informação |
| --- | --- |
| Destino proposto | `/graduacao/vida-academica/creditos-e-acompanhamento/` (endereço definitivo a confirmar) |
| Origem | P24, tabela legada de contagem |
| Público | Estudantes e concluintes |
| Responsável editorial sugerido | Serviço de Graduação / CG |
| Situação | Proposta para validação institucional |
| Conferência | 23/12/2026, horário de São Paulo |

## Fontes e verificação

Regimento Geral art.65 §§2–3 e Res.3895/1991 art.1: créditos 15/30h; art.84 aprovação. Res.8855/2025 arts.1–5 substitui 3903/1991 e 6565/2013 quanto à duração e carga total, inclui componentes obrigatórios e aula de 60 min para cálculo. PRG tutorial PM: indicador com disciplinas obrigatórias e eletivas. Antiga tabela XLS não é prova de contagem por currículo atual.

- [Regimento Geral, arts.65,81–84](https://leginf.usp.br/resolucoes/consolidada-resolucao-no-3745-de-19-de-outubro-de-1990/)
- [Crédito-trabalho, Res.3895/1991](https://leginf.usp.br/?resolucao=resolucao-no-3895-de-29-de-novembrode-1991)
- [Duração e carga horária, Res.8855/2025](https://leginf.usp.br/resolucoes/resolucao-cog-no-8855-de-17-de-setembro-de-2025/)
- [PRG período ideal](https://prg.usp.br/alunos-2/jupiter-web-em-videos/como-consultar-seu-periodo-ideal-pm/)

### Ferramenta de contagem de créditos

- [Contagem de créditos — GRADIP](https://gradip-plataforma-beta.gradip-usp.workers.dev/#/aluno/contagem-creditos)

Em 24/12/2026, os endereços específicos foram indicados pelo Serviço de Graduação. As rotas de aluno são coerentes com o [catálogo de módulos do GRADIP](https://github.com/caiolunardi/GRADIP_Plataforma/blob/a22d536116571743d51ebff84fbb50b2895fdcae/src/modules/catalog.js) e as [seções do portal discente](https://github.com/caiolunardi/GRADIP_Plataforma/blob/a22d536116571743d51ebff84fbb50b2895fdcae/src/modules/aluno-secoes.js) (revisão documental, não teste da versão implantada). O fragmento `#/aluno/…` é necessário à navegação no cliente. Os links públicos usam a mesma rota indicada, sem o parâmetro de rastreamento `utm_source=chatgpt.com`, que não integra o identificador da ferramenta. Confirmar as páginas renderizadas e funcionalidades no ambiente de produção.

A ferramenta permite visualizar o progresso por currículo e habilitação; a contagem não substitui a conferência dos registros pelo Serviço de Graduação.

## Links internos

| Rótulo no texto | Destino |
| --- | --- |
| Estrutura curricular e disciplinas | C03 |
| Serviço de Graduação | S01 |
| Requerimentos acadêmicos | A06 |
| Calendário acadêmico | A01 |

## Pendências antes de aprovar

Validar ferramenta atual de acompanhamento e equivalência com matrizes, tratamento das atividades e histórico e procedimento, datas e critérios específicos de recuperação por disciplina (nota mínima 3,0 e frequência regimental confirmadas em 24/12/2026, Res. 3583/1989 arts. 2–3); a URL direta foi indicada pelo Serviço de Graduação e consta do texto; confirmar o serviço publicado e a exatidão da contagem antes da implantação. Não repetir totais ou distribuir planilha desatualizada.

## Inserção e manutenção

Usar o título como título nativo WordPress, subtítulos hierárquicos, listas e links descritivos. O texto não inclui esta ficha. Manter somente a página canônica do assunto; revisar quando houver mudança na regra, fluxo, oferta ou canal, e antes do semestre pertinente. Designar titular e substituto para manutenção.

**Revisão editorial de 24/12/2026:** as alterações e condições de aceite estão na [matriz de tratamento da auditoria](../../../entrega/TRATAMENTO_AUDITORIA.md). A página continua sendo proposta, sujeita à validação institucional.

### Condição específica desta revisão

API pública /api/catalogo/regras retornou exclusivamente PSI-47012-0-V1, BAC-47012-100-V1, LIC-47012-200-V1. Bloqueio de publicação: homologar os valores 47012 e acrescentar 47011/47013 ou informar explicitamente o alcance limitado; sincronizar G00/A07/A08. Divergências do parecer em PEND-03.

- Fonte adicional: [Resolução CoG nº 3583/1989, recuperação](https://leginf.usp.br/resolucoes/resolucao-cog-no-3583-de-29-de-setembro-de1989/).

**Revisão editorial AUD-02 (24/12/2026):** Recuperação com 3,0 e frequência mínima; programa deve justificar ausência de recuperação. Revisão de avaliação, regime domiciliar e guarda religiosa com fontes oficiais atuais; fluxo local de saúde ainda não definido. Sem atestados pelo WhatsApp. Ferramenta de contagem depende da homologação por matriz. A página permanece em revisão; nenhuma liberação de produção ocorreu.

**Conferência complementar de 24/12/2026:** Instruções de uso e conferência: separar créditos-aula de disciplinas e horas de estágio, AAC e AEX, conforme campos e exigências da habilitação. Preservada a definição de crédito-trabalho e a referência à matriz do Júpiter. A ferramenta GRADIP tem critérios internos cadastrados pelo Serviço; a revisão não altera seu cálculo nem comprova homologação. Conferir os campos e matrizes disponíveis na publicação.
