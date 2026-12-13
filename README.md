# GRAJ — Controle de Escala de Serviço

Sistema web de controle da escala de serviço dos militares do GRAJ
(Grêmio Recreativo Antônio João — Bela Vista/MS).

**Status:** v1.1 — publicado no GitHub em 13/12/2026.
**Repositório:** https://github.com/luizgabriel520/graj-escala
**Hospedagem Netlify:** pendente.
**GitHub Pages:** não habilitado.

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
- **Dias da semana conferidos:** 17/12/2026 é quinta-feira, 19/12 é sábado,
  20/12 é domingo (o print de referência errava 17/12 como quarta-feira).

## Validação (Playwright — 22/22 testes)

`validacao/` contém as capturas e o CSV exportado no teste. Testado em
desktop 1440px e mobile 390px, fuso America/Sao_Paulo:

- Carrega sem erros de JS/console; sem overflow horizontal no mobile.
- Dashboard com os números reais; calendário de dezembro com a escala real.
- Troca simulada (17/12 Ronaldy → Vitor, com motivo) registrada no histórico
  e **sem alterar** 16/12, 18/12 ou qualquer outro dia.
- Prévia de rotação gerada a partir de 21/12 (21/12 = Gustavo, conforme a
  fila), aplicada só após confirmação; dias já definidos não sobrescritos.
- Exportação CSV com a escala real; 6 militares listados, nenhum nome do print.

## O que falta decidir com o Luiz

1. **Hospedagem Netlify** — repositório publicado no GitHub em 13/12/2026;
   deploy no Netlify pendente.
2. Duração e tipo de serviço; regra de feriado; nome completo de Sd Vitor e
   Sd Ronaldy.

## Histórico de versões

- **v1.1 (13/12/2026)** — confirmações do Luiz aplicadas: ordem da fila
  (Gustavo → Vitor → Maycon → Ronaldy → Diogo → Gabriel) e fim de semana
  26–27/12 = Diogo Gil travado como dado real. Publicado no GitHub.
- **v1.0 (12/12/2026)** — construção inicial, validada com 22/22 testes.
