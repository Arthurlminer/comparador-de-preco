# Comparador de Preços — versão 1.0

Aplicativo web progressivo (PWA) para cadastrar cidades, produtos, lojas e preços manualmente.

## Funcionalidades
- Organização de produtos por cidade.
- Moeda padrão por cidade e moeda independente em cada registro de preço.
- Fotos de cidades e produtos armazenadas como dados locais.
- Registro de loja, preço, data, endereço e coordenadas GPS.
- Comparação do menor preço quando os registros usam a mesma moeda.
- Links para abrir coordenadas no Google Maps.
- Backup JSON com fotos e exportação CSV.
- Cache de arquivos para abrir a interface offline após a primeira visita.

## Como executar
A geolocalização e a instalação PWA exigem `localhost` ou HTTPS. Para testar localmente:

```bash
python3 -m http.server 8000
```

Abra `http://localhost:8000` no navegador.

## Instalação no iPhone
Publique a pasta em um serviço de hospedagem estática com HTTPS. No Safari, abra o endereço, toque em Compartilhar e escolha **Adicionar à Tela de Início**.

## Armazenamento e backup
Os dados ficam no IndexedDB do navegador/aparelho. Exporte o backup regularmente. A importação substitui os dados locais atuais.

## Limitações desta primeira versão
- Não consulta preços automaticamente na internet.
- Não faz conversão cambial automática.
- A comparação do menor preço é feita por valor numérico e deve ser interpretada por moeda; não compare valores de moedas diferentes como se fossem equivalentes.
- Os mapas abrem em serviço externo por link; não há mapa embutido nesta versão.
