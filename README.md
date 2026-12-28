# Comparador de Preços — versão 2.0

PWA para organizar cidades, produtos, lojas e preços, com fotos, comparação por moeda, exportação JSON/CSV e links de localização.

## Instalação
Publique todos os arquivos desta pasta no mesmo diretório do GitHub Pages. No iPhone, abra no Safari e use Compartilhar → Adicionar à Tela de Início.

## Dados e compatibilidade
A aplicação mantém o banco IndexedDB existente: `comparador-precos-db`, versão 1, store `appdata`, registro `root`. Isso permite carregar os dados locais da versão anterior no mesmo domínio e aparelho. Faça um backup JSON antes de atualizar, como precaução. O armazenamento é local e não sincroniza automaticamente entre aparelhos.

## Testes
JavaScript validado sintaticamente com Node.js. O funcionamento do IndexedDB e a interface precisam ser conferidos no Safari/iPhone após a instalação; não foi possível executar teste físico no aparelho.
