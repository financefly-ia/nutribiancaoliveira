# Contexto do projeto (memória para as próximas etapas)

> Leia isto antes de mexer no painel. Resume o que existe, por que foi feito assim, as decisões já tomadas com o cliente e o que vem pela frente. Atualize ao fim de cada etapa.
>
> Última atualização: 29/11/2026.

## 1. O que é

Site + painel de trabalho da **Bianca Oliveira**, nutricionista recém-formada que vai abrir o consultório em 2027 (atendimento **híbrido**, online e presencial, público variado).

- **Site público** (`/`): apresentação + **lista de espera** (formulário com consentimento LGPD).
- **Painel privado** (`/painel`, senha): onde ela faz **tudo do consultório num lugar só** — leads, pacientes, agenda, planos, recebimentos, checklists do acompanhamento e mensagens prontas.
- Visão: ir construindo um **ecossistema** em fases, inspirado no CRM de nutrição **Wellts** (ver §8), sem copiar e sem complexidade que uma recém-formada não precisa.

Produção: https://nutribiancaoliveira.vercel.app · Repositório **público** (`financefly-ia/nutribiancaoliveira`): nunca commitar segredos (`.env.local` fica fora do git).

## 2. Stack e como rodar

- **Next.js 16** (App Router) + React 19 + TypeScript, **sem Tailwind** (CSS próprio: `app/site.css`, `app/painel/painel.css`). Este Next tem mudanças de API: ler `node_modules/next/dist/docs/` antes de codar (ver `AGENTS.md`). `params`, `searchParams` e `cookies()` são assíncronos; `proxy.ts` substitui o middleware.
- Deploy automático na **Vercel** a cada push na `main`.
- Testes: **Vitest** (`npm test`, ~107 testes). Lint: `npx eslint .` (inclui `react-hooks/set-state-in-effect`: nada de `setState` direto em `useEffect`). Tipos: `npx tsc --noEmit`.
- Local sem Blob: dados em `.data/` (fora do git). Build de produção local: `npm run build && ARMAZENAMENTO=arquivo npx next start`.
- Variáveis: `ADMIN_PASSWORD`, `SESSION_SECRET`, `BLOB_READ_WRITE_TOKEN` (só na Vercel).

## 3. Armazenamento (restrição mais importante)

**Vercel Blob, plano grátis** — sem banco de dados por decisão do usuário (migrar para um banco "quando chegar perto do limite"; ele acompanha em Vercel → Storage → Usage).

- Limites/mês: ~**10 mil operações simples** (leituras), ~**2 mil avançadas** (gravações/listagens), 1 GB, 10 GB de transferência. **Estourou = Blob bloqueado por 30 dias** (derruba painel e formulário).
- Por isso: **um documento JSON por coleção** (`lib/dados/documentos*.ts`):
  - `dados/contatos.json` — leads e pacientes (o formulário público só grava aqui).
  - `dados/consultorio.json` — consultas, contratos (planos fechados), parcelas, checklists **e** configurações (mensagens, serviços/valores, modelos de checklist).
  - Antigos, mantidos só como backup: `contatos/<id>.json` (1 por contato) e `dados/config.json`.
- **Regra: cada página do painel lê no máximo 2 documentos** (contatos + consultório). O consultório é lido uma vez por requisição via `cache()` do React (`consultorioDoPainel()` em `lib/contatos/dados-painel.ts`).
- Gravação com **concorrência otimista**: `atualizarDocumento()` lê, aplica, grava com `ifMatch` (ETag) e repete em conflito (até 6x). Sem mudança = não grava.
- **Armadilha já vivida:** o `get` do Blob devolve ETag **fraco** (`W/"…"`) quando a resposta vem comprimida, e o `ifMatch` só aceita o forte → `etagForte()` em `documentos-blob.ts`. Sem isso, toda gravação de documento maior dá conflito (derrubou o formulário por ~2 min em produção).
- Migrações rodam sozinhas na primeira leitura (padrão `inicial()` do `atualizarDocumento`).
- **Id do contato = hash do e-mail** (para a reinscrição pelo site cair no mesmo contato). Trocar o e-mail muda o id → `atualizarDadosComReferencias()` move contratos/consultas para o id novo **antes** e desfaz se a edição falhar.

Ao crescer (prontuário, anexos, check-ins), reavaliar: documentos por mês/por paciente só se não quebrar a regra das 2 leituras; anexos (PDF/fotos) direto no Blob com acesso privado; ou migrar para banco.

## 4. Painel hoje (o que existe)

Abas: **Hoje · Agenda · Contatos · Financeiro · Ajustes** (barra fixa embaixo no celular, no topo no computador). Pensado primeiro para o **celular**.

| Tela | Rota | O que faz |
|---|---|---|
| Hoje | `/painel` | Consultas de hoje/amanhã (mensagem de confirmação pronta + botões Confirmada/Realizada/Faltou), Atrasos (entrega >48h, parcelas vencidas/hoje), Pendências de checklist, Retornos a agendar (sugestão ter–sex), Encerramento e renovação (planos ≤10 dias, vencidos, avulsa dias 23–30), leads para retomar, novos na lista, aniversários |
| Agenda | `/painel/agenda?vista=dia|semana|mes&data=` | Calendário estilo Google: grade de horários (semana/dia) com blocos coloridos por situação, mês com pontos/chips e lista do dia, filtros por situação e formato (lembrados no navegador), clique em horário vazio agenda, painel de detalhe da consulta |
| Consulta | `/painel/consulta/nova` e `/[id]` | Agendar/editar; aviso de conflito ("salvar mesmo assim"); segunda = dia administrativo (só aviso); tipo automático pela ordem do plano |
| Contatos | `/painel/contatos` | Lista, busca, filtro por etapa, exportar CSV (Excel pt-BR) |
| Contato | `/painel/contato/[id]` | Dados, mensagem pronta (WhatsApp/copiar), "Fiz contato hoje" + retomar em, follow-up, **Plano** (consultas N de M, parcelas com "Recebi", renovar/encerrar/cancelar), **Checklist por fase**, histórico |
| Fechar plano | `/painel/contato/[id]/plano` | Serviço, valor (editável), parcelas (cartão: "tudo de uma vez" ou "mês a mês"), "já em andamento" (início manual) |
| Financeiro | `/painel/financeiro?mes=` | Recebido (regime de caixa), a receber, atrasado, planos fechados no mês, barras de 6 meses |
| Ajustes | `/painel/ajustes?secao=` | Mensagens (variáveis `{nome}`, `{nome_completo}`, `{objetivo}`, `{data}`, `{hora}`, `{formato}`, `{valor}`, `{vencimento}`), Planos e valores, Modelos de checklist |

**Etapas do contato:** Lista de espera → Em conversa → Consulta agendada → Paciente → **Plano vencido** (encerrou/cancelou sem renovar) · Sem interesse. Transições automáticas: agendar (lista/conversa/vencido/sem interesse → agendada), fechar plano (→ paciente), encerrar/cancelar (→ plano vencido, com "retomar em").

### Código

- `lib/contatos/` — contatos (tipos, validação, serviço, store, mensagens, CSV, datas em `America/Sao_Paulo`).
- `lib/consultorio/` — `tipos.ts`, `padroes.ts` (serviços e checklists do manual), `store.ts` (documento + migração), **`regras.ts` (tudo puro: prazo, situação, N de M, checklist, itens do Hoje, financeiro)**, `servico.ts` (mutações), `dinheiro.ts` (centavos/R$), `extras.ts` (variáveis de mensagem).
- `app/painel/(app)/actions.ts` e `acoes-consultorio.ts` — server actions; **toda action chama `exigirSessao()`**.
- `components/painel/` — `Calendario.tsx`, `Consultorio.tsx` (formulários/botões client), `Plano.tsx` (blocos da página do paciente), `Formularios.tsx`, `Cartao.tsx`, `Abas.tsx`.
- Padrão: regra de negócio em função pura + teste em `tests/`; página server lê e monta; componente client só interage.

## 5. Regras do consultório (manual "Consultório 2027" da Bianca)

- **Serviços:** Consulta Avulsa R$ 280 (1 consulta, 30 dias de suporte) · Plano Trimestral R$ 750 (3 consultas, 3 meses) · Plano Semestral R$ 1.380 (6 consultas, 6 meses). Editáveis em Ajustes; contrato guarda cópia congelada do serviço.
- **O prazo começa na 1ª consulta realizada**, não no pagamento. Retornos a cada **30–45 dias**. Avulsa não tem retorno.
- Exclusivos: kit de boas-vindas e Relatório de Evolução = **semestral**; Mapa Nutricional + Rota de Ação, Guia de Decisões e e-book = **trimestral e semestral**.
- Entrega do plano alimentar em **até 48h** após a consulta.
- Encerramento (tri/sem) começa **7–10 dias antes** do fim; renovação conversada na consulta final, sem pressão.
- Avulsa: renovação pelo check-in dos **dias 23–27**; mensagem do manual está no modelo `renovacao_avulsa`.
- Check-ins (no aplicativo de nutrição): semanais no 1º mês, quinzenais depois. Rotina: **sexta** envia, até **domingo** respondem, **segunda** é dia administrativo (feedbacks, prontuário, organização; sem atendimento).
- **Checklists por fase** (itens do manual, editáveis): entrada, pré-consulta, 1ª consulta, entrega (48h), antes/depois de cada retorno, encerramento. Automáticos: pagamento confirmado, data da consulta confirmada, próxima consulta agendada.
- **Pendências do manual** (ainda indefinidas pela Bianca, o painel não aplica regra): contrato definitivo, política de cancelamento/reagendamento/faltas (falta hoje **não** consome consulta), modelo de prontuário e de relatório, organização financeira/notas.

## 6. Decisões já tomadas com o usuário (não reabrir sem motivo)

- **Sem API de WhatsApp** por enquanto: links que abrem a conversa com a mensagem escrita + botão copiar; ela envia. Usar `api.whatsapp.com/send` quando há texto (o `wa.me` corrompe emojis de 4 bytes).
- **Sem banco novo** até chegar perto do limite do Blob.
- Painel é a **agenda principal** dela.
- Financeiro **só entradas** (faturamento); despesas ficam para depois.
- Rotina semanal de check-ins fica para a fase de **check-in por link**.
- Cartão parcelado: ela escolhe a cada venda; parcela de cartão **não** gera lembrete de cobrança.
- Textos de interface **neutros em gênero**; tudo em português do Brasil.
- Planos de implementação **enxutos** ("faz o básico e já constrói"); o usuário quer ver funcionando e testado, com prints.

## 7. Identidade visual e o site

- Paleta: Marrom profundo `#4A2E27` · Terracota `#A85A47` · Laranja queimado `#D7875B` · Bege quente `#DCC6B4` · Off-white `#F8F6F1`. Fontes: **Playfair Display** (títulos) + **Montserrat** (textos).
- Elementos: monograma **BO**, **folha** em traço, selo circular, "padrão de apoio" (traços de folha sobre terracota). Logo horizontal em `public/images/logo-horizontal.png` (recortada do quadro de identidade; trocar pelo arquivo original se aparecer).
- **Não ficar parecido com o site da Ana Paula Semmer** (anapaulasemmer.com.br), que é chefe da Bianca. Já evitado: foto em arco, faixa de palavras em itálico com ✦, citação com barra vertical, rótulo "Minha história", frase centralizada no bloco escuro. Ao criar algo novo no site, comparar com o dela antes.
- Armadilhas de CSS: o `site.css` fixa **todo `<nav>`** no topo (no painel, sobrescrever em `nav` que não seja a barra de abas); `backdrop-filter` em ancestral prende elementos `position:fixed` dentro dele.

## 8. Referência: mapeamento do Wellts

Pasta de pesquisa no projeto irmão `Projeto_metodologia_nutri/docs/research/wellts/` (fora deste repositório): visão geral, clientes, perfil e abas, CRM (kanban/leads/jornada), check-in, dashboard/financeiro/agenda/config e modelo de dados. Útil para as próximas fases:

- **Perfil do cliente em abas:** Visão Geral, Financeiro, Jornada, Check-ins, Mensagens, Plano Alimentar, Desafios, Aplicativo.
- **Status do cliente:** Ativo, Pausado, Inativo, Plano Vencido (inspirou a etapa "Plano vencido").
- **Check-in:** formulários-modelo enviados por agendamento, respostas por cliente, análise/biofeedback.
- **Jornada:** modelos de jornada com etapas (equivalente aos nossos checklists por fase).
- **Tags** coloridas por cliente; importação/exportação Excel.

## 9. Próximas etapas (roadmap combinado)

1. **Prontuário:** anamnese (formulário), medidas por consulta (peso, circunferências, % gordura) com gráfico de evolução, anotações por consulta, anexos (exames PDF, fotos). Dado de saúde: guardar separado do resto e protegido pelo mesmo login; cuidado com a regra das 2 leituras.
2. **Check-in por link:** a Bianca manda um link, o paciente responde sem login (adesão, fome, sono, intestino); respostas caem no prontuário; tela "Check-ins da semana" para a segunda-feira (quem respondeu, feedback enviado, registrado), respeitando a frequência por paciente.
3. **Relatório de Evolução** (semestral) a partir dos dados do prontuário.
4. Despesas/lucro, recibos — só quando ela pedir.
5. Melhorias pequenas citadas: busca no Hoje, etiquetas (tags) no contato, lembrete de consulta/pagamento já existe como modelo.
6. Quando o Blob apertar: migrar para banco (o desenho em `regras.ts` puro facilita).

## 10. Como validar uma mudança no painel

1. `npx tsc --noEmit && npx eslint . && npm test`.
2. Build de produção local com `ARMAZENAMENTO=arquivo` e teste de ponta a ponta no navegador (Playwright) em **390px (celular)** e **1366–1872px (computador)**: fluxo completo, sem erros no console, sem rolagem horizontal; tirar prints e olhar.
3. Fazer backup de `.data/` antes e restaurar depois (dados locais de teste).
4. Publicar e conferir o status do deploy; páginas do painel devem responder 307 sem login e `/painel/exportar` 401.
5. Nunca testar gravando dados falsos em produção sem avisar; se precisar, usar um contato claramente marcado como teste e pedir para marcá-lo como "Sem interesse".

Documentos de cada fase: `docs/superpowers/specs/` (desenho) e `docs/superpowers/plans/` (plano/checklist).
