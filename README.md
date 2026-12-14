# GRAJ — Controle de Escala de Serviço

Sistema web de controle da escala de serviço dos militares do GRAJ
(Grêmio Recreativo Antônio João — Bela Vista/MS).

**Status:** v1.3 — implementada e validada localmente em 14/12/2026, **ainda não
publicada** (o site ao vivo continua na v1.1; o push fica para depois, a pedido
do Luiz).
**Repositório:** https://github.com/luizgabriel520/graj-escala
**Hospedagem Netlify:** https://graj-escala.netlify.app (v1.1 ao vivo).

## Como usar

Abrir o arquivo `index.html` no navegador (computador, tablet ou celular).
Não precisa de servidor nem de internet. Os dados ficam salvos no navegador
(localStorage). Faça backup em **Configurações → Exportar backup (JSON)**.

## O que foi construído

Arquivo único `index.html` (HTML + CSS + JS embutidos, logo oficial do clube
embutido em base64), seguindo o modelo do Estoque GRAJ:

- **Dashboard** — militares cadastrados (6), próximo serviço, trocas
  realizadas (3), serviços no mês, escala atual, próximo/fim de semana atual,
  últimas alterações, ações rápidas e a semana atual.
- **Calendário da escala** — mensal, semanal e diário; dezembro/2026 carregado
  com a escala real; dias sem escala aparecem como "Pendente de definição";
  clicar num dia abre os detalhes (escalado, quem assume, tipo, troca).
- **Militares** — cadastro, edição, arquivar/reativar, pesquisa, histórico
  individual (dias, fins de semana, como substituto, substituído) e próximos
  serviços de cada um.
- **Trocas e substituições** — data, escalado original, substituto, motivo e
  responsável; mostra o impacto nas próximas datas antes de confirmar; a troca
  vale só aquele dia e nunca altera outros dias silenciosamente; fim de semana
  pode ser trocado inteiro (sábado + domingo).
- **Rotação automática** — filas de dias de semana e de fins de semana
  editáveis (ordem com botões ↑ ↓), regras configuráveis (sexta do fim de
  semana seguinte, descanso pós-fim-de-semana, sexta consome posição na fila)
  e **prévia obrigatória**: nada é aplicado sem confirmação na tela. A geração
  começa em 21/12/2026 — a escala até 20/12/2026 é dado real e está travada.
  **Dispensas (v1.2):** quem está de dispensa não é escalado naquele período
  (nem dia de semana, nem sexta anterior, nem fim de semana) — o motor pula
  para o próximo disponível da fila, sem quebrar a ordem. **Marcação rápida
  (v1.3):** na tela de Rotação, dois grupos — Dispensa de Natal e Dispensa de
  Ano Novo — com datas editáveis e um interruptor por militar; marcar,
  desmarcar ou mudar as datas **recalcula a prévia na hora e a exibe
  atualizada**, sem precisar clicar em "Gerar prévia". A prévia continua
  **não aplicada** até clicar em "Aplicar esta escala". Cada mudança de
  marcação é registrada no histórico.
- **Relatórios** — escala mensal, serviços por militar, substituições, fins de
  semana por militar; exportação CSV e impressão.
- **Histórico** — log de todas as alterações, com filtro.
- **Configurações** — backup JSON (exportar/importar), redefinir para a escala
  inicial e lista de decisões pendentes.

## Decisões registradas

- **Arquitetura:** arquivo único, sem backend nem banco de dados — mesmo modelo
  do Estoque GRAJ, que o Luiz já usa. A pergunta sobre hospedagem (modelo de
  arquivo único vs. backend + banco) ficou sem resposta; o arquivo único foi
  adotado como padrão e pode ser migrado depois.
- **Acesso:** livre, **sem senha** — decisão do Luiz em 12/12/2026.
- **Dados reais usados:** os 6 militares (Cb Diogo Gil, Cb Gustavo Ramires,
  Sd Gabriel Ramires, Sd Maycon Douglas, Sd Vitor, Sd Ronaldy) e a escala
  vigente de 12 a 20/12/2026 informada pelo Luiz. Os nomes do print de
  referência (Silva, Pereira, Costa etc.) eram exemplo e **não** foram usados.
- **Regra da sexta anterior:** implementada como configurável (ligada por
  padrão): quem pega o fim de semana também pega a sexta-feira da semana
  anterior — ex.: Diogo pegou 18/12 e o fim de semana dele é 26–27/12.
  **Confirmada pelo Luiz em 13/12/2026** (fim de semana 26–27/12 = Diogo Gil).
- **Ordem da fila de rotação confirmada pelo Luiz em 13/12/2026:**
  Gustavo → Vitor → Maycon → Ronaldy → Diogo → Gabriel (segunda 21/12 =
  Gustavo; fim de semana 26–27/12 = Diogo Gil, travado como dado real).
- **Descanso pós-fim-de-semana:** nasce **desligado**, porque na escala real o
  Maycon trabalhou na semana seguinte ao fim de semana dele (15, 16 e 19–20/12).
- **Trocas na escala inicial:** 3 registradas — 15/12 Vitor → Maycon,
  16/12 Maycon → Gabriel, fim de semana 19–20/12 Gabriel → Maycon.
- **Dispensas de Natal e Ano Novo (informadas pelo Luiz em 14/12/2026):**
  Natal 23–28/12/2026 — Cb Gustavo Ramires, Sd Ronaldy, Sd Maycon Douglas
  (confirmada). Ano Novo — Sd Gabriel Ramires, Sd Vitor, Cb Diogo Gil —
  datas provisórias 29/12/2026–03/01/2027, **A CONFIRMAR** pelo Luiz; as
  datas podem ser ajustadas direto na marcação rápida (Rotação Automática →
  Dispensas), que recalcula a prévia na hora.
- **Efeito cascata das dispensas:** a rotação é um ponteiro circular
  contínuo — quando alguém é pulado, o substituto assume a vez dele e o
  ponteiro continua depois do substituto, deslocando os dias seguintes.
  Prévia v3 (21/12/2026–31/01/2027) em
  `previa-escala-21-12-2026-a-31-01-2027-v3-dispensas.md`; carga no período:
  Gabriel 4 dias × Diogo 9 (consequência das dispensas, não erro do motor).

## Validação (Playwright — 22/22 testes na v1.0)

`validacao/` contém as capturas e o CSV exportado no teste. Testado em
desktop 1440px e mobile 390px, fuso America/Sao_Paulo:

- Carrega sem erros de JS/console; sem overflow horizontal no mobile.
- Dashboard com os números reais; calendário de dezembro com a escala real.
- Troca simulada (17/12 Ronaldy → Vitor, com motivo) registrada no histórico
  e **sem alterar** 16/12, 18/12 ou qualquer outro dia.
- Prévia de rotação gerada a partir de 21/12 (21/12 = Gustavo, conforme a
  fila), aplicada só após confirmação; dias já definidos não sobrescritos.
- Exportação CSV com a escala real; 6 militares listados, nenhum nome do print.

Validações seguintes (em `validacao-v3/`):
- **v1.2 — 41/41 testes:** dispensas no motor e na interface; prévia de
  6 semanas bate 42/42 com a simulação manual; ninguém de dispensa escalado
  nos dias da dispensa; CRUD de dispensas; migração de dados da v1.0.
- **v1.3 — 54/54 testes:** marcação rápida (2 grupos, datas editáveis,
  12 interruptores); desmarcar/mudar datas recalcula a prévia na hora e a
  exibe atualizada sem clicar em "Gerar prévia"; prévia continua não
  aplicada; escala travada intacta; prévia com dispensas padrão bate 42/42
  com a v3 (a nova lógica não mudou a escala).

## O que falta decidir com o Luiz

1. **Datas da dispensa de Ano Novo** (Gabriel, Vitor e Diogo) — provisório
   29/12/2026–03/01/2027; o Luiz pode ajustar direto na marcação rápida do
   site, que recalcula a prévia na hora.
2. Duração e tipo de serviço; regra de feriado; nome completo de Sd Vitor e
   Sd Ronaldy.

## Histórico de versões

- **v1.3 (14/12/2026)** — marcação rápida de dispensas (Natal/Ano Novo) na
  tela de Rotação: dois grupos com datas editáveis e interruptor por militar;
  marcar/desmarcar ou mudar as datas recalcula a prévia na hora e a exibe
  atualizada (prévia continua não aplicada até clicar em "Aplicar"); edição
  avançada por registro mantida; cada mudança registrada no histórico.
  Validada com 54/54 testes (Playwright, desktop 1440 + mobile 390).
  **Ainda não publicada.**
- **v1.2 (14/12/2026)** — suporte a dispensas no motor e na interface
  (Natal 23–28/12 confirmada; Ano Novo 29/12–03/01 provisória A CONFIRMAR);
  fila de fins de semana na ordem da prévia v2. Validada com 41/41 testes.
  **Ainda não publicada.**
- **v1.1 (13/12/2026)** — confirmações do Luiz aplicadas: ordem da fila
  (Gustavo → Vitor → Maycon → Ronaldy → Diogo → Gabriel) e fim de semana
  26–27/12 = Diogo Gil travado como dado real. Publicado no GitHub e no
  Netlify (versão ao vivo).
- **v1.0 (12/12/2026)** — construção inicial, validada com 22/22 testes.
