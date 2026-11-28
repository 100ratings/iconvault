# Icon Vault

Ferramenta para buscar aplicativos na App Store e exportar os ícones em PNG na resolução disponível, até 1024 × 1024 px

## Recursos

- Busca pelo nome, ID ou URL da App Store
- Seleção da região da loja
- Arte fornecida pela Apple, sem recorte adicional
- Quadrado com restauração opcional do fundo e remoção do contorno incorporado
- Máscara arredondada de iOS com transparência nos cantos
- Exportação em PNG e suporte a imagens locais

A restauração é uma reconstrução da região externa: não recupera pixels originais que a Apple não disponibilizou

## Executar localmente

O projeto é um Cloudflare Worker com a interface HTML, CSS e JavaScript integrada em `worker/index.js`. Os endpoints do Worker permitem consultar metadados e carregar as imagens da Apple

```sh
npm install
npm run check
npm run dev
```

O terminal informa a URL de desenvolvimento. Para publicar em uma conta Cloudflare autorizada, execute `npm run deploy`

A versão original aprovada permanece disponível no [Icon Vault](https://icon-vault-dmn.humorousbroth.chatgpt.site)

Não é necessário configurar chaves de API para as consultas realizadas por este código
