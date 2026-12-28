# Comparador de Preços — versão visual 2.1

PWA para organizar cidades, produtos, lojas e preços, com comparação por moeda e backup local.

## Novidades visuais
- Identidade azul-marinho, creme e terracota com maior contraste.
- Cartões de cidades com fotografias de Tóquio, Osaka, Nagoya e Chicago como imagens iniciais; fotos próprias podem ser enviadas no cadastro/edição.
- Navegação inferior com Início, Produtos, Lojas, Mapa e Mais.
- Cartões de produtos, detalhes e comparação com destaques verdes para os menores preços.

## Dados e compatibilidade
- Mantém o IndexedDB `comparador-precos-db`, versão 1, store `appdata` e chave `root`, compatíveis com os dados da versão anterior.
- Os dados permanecem locais no aparelho/navegador; exporte um backup antes de atualizar.
- Atualiza o cache do Service Worker para carregar os novos arquivos.

## Publicação
Substitua os arquivos do repositório pelos arquivos deste pacote, mantendo o mesmo endereço HTTPS. Depois de publicar, feche e reabra o PWA. Se o iPhone ainda mostrar a versão antiga, abra o endereço no Safari uma vez e atualize a página.

## Limitações
A tela de mapa desta versão é uma representação visual e links para abrir locais no mapa externo; não é navegação cartográfica ao vivo. Não há busca automática de preços nem conversão cambial automática.
