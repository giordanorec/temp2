# Caçadores de Obras Públicas

Site gamificado para o cidadão fiscalizar obras públicas de Pernambuco.
Projeto-conceito criado por **Janus Lima, Juliana Assis e Jorge Bandeira (Equipe X)**
na oficina de gamificação do TCE-PE.

## O que faz

- **Mapa estilizado de Pernambuco** com 25 obras públicas fictícias (RMR, Mata,
  Agreste, Sertão, Vale do São Francisco e Fernando de Noronha), com filtro por
  situação e lista acessível ordenada por distância.
- **Movimento e proximidade**: a pessoa anda pelo mapa (toque, setas do teclado
  ou GPS real via navegador) e recebe alerta quando há obra num raio de 10 km.
- **Denúncias por categoria** com validação em português claro, medidor de
  "força da denúncia" e triagem automática simulada: denúncia aceita = 1 ponto;
  denúncia forte vira processo = +5 pontos (simulação acelerada, ~1 min).
- **Ranking** por bairro/cidade/estado/livre e por período (mensal a anual),
  com competidores simulados, mais ranking de equipes por região.
- **XP e níveis** (Observador → Lenda de Pernambuco) considerando a qualidade
  das denúncias, com conquistas desbloqueáveis.
- **Escola de Obras**: 6 lições educativas com desafios de múltipla escolha.
- **Tutorial** de 4 passos na primeira visita.
- **Dados no navegador** (localStorage): tempo de uso, faixa de idade opcional,
  municípios das denúncias — com tela de transparência na entrada, exportação
  CSV e botão de apagar tudo. Sem nome, e-mail ou CPF.

## Técnica

Arquivo único `index.html` (HTML + CSS + JS puros), sem build e sem backend.
Servido como conteúdo estático do Next.js: fica publicado em **`/cacadores/`**
no deploy da Vercel deste repositório. `manifest.webmanifest` permite
"Adicionar à tela inicial" no celular.

Todos os dados de obras e rankings são fictícios, para demonstração.
