# WJR WebP Auto Converter

[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

Plugin para WordPress que converte uploads JPG e PNG para WebP e aplica o tamanho, o peso e a qualidade adequados ao uso de cada imagem. Quando uma imagem foge do padrão da loja, o upload é recusado com uma mensagem clara sobre o que corrigir.

Foi criado para lojas WooCommerce em que as fotos de produto são enviadas por pessoas sem formação em design, e nas quais velocidade e um catálogo padronizado são importantes.

## Recursos

- **Conversão automática** de uploads JPG e PNG para WebP
- **Regras por contexto** para produtos, logotipos e imagens gerais
- **Limite de peso do upload**, de 5 MB por padrão
- **Fotos de produto quadradas**: outras proporções são recusadas, com tolerância de 2%
- **Proteção contra bomba de descompressão**: imagens acima de 25 megapixels são recusadas lendo só o cabeçalho do arquivo, antes de carregar a imagem na memória
- **Correção da orientação EXIF** de fotos que apareceriam deitadas
- **Gestão do arquivo original**: apagar ou mover para uma pasta de backup protegida
- **Aviso no painel** quando o servidor não consegue gerar WebP
- **Atualização pelo painel do WordPress**, via GitHub Releases

O plugin não recorta imagens, não remove fundos e não altera cores.

## Regras por contexto

| Contexto | Quando se aplica | Tamanho máximo | Peso-alvo | Qualidade |
|---|---|---|---|---|
| Produto | Upload feito na tela de edição de um produto | 2 MP (cerca de 1400×1400 px), quadrada | 350 KB | 90 a 80 |
| Logotipo | Nome do arquivo contém `logo`, `marca`, `brand`, `icon`, `avatar`, `favicon` ou `identidade` | 800 px no lado maior | 120 KB | 90 a 82 |
| Padrão | Todas as outras imagens | 1200 px no lado maior | 200 KB | 90 a 60 |

## Como funciona

1. **Conferir:** antes de aceitar o upload, o plugin confere peso, resolução e, em produtos, a proporção.
2. **Redimensionar:** a imagem é girada, se necessário, e reduzida ao tamanho máximo do seu contexto.
3. **Comprimir:** a qualidade diminui aos poucos até chegar ao peso-alvo ou à qualidade mínima. Se o arquivo ainda estiver pesado, as dimensões são reduzidas gradualmente, até uma largura mínima.
4. **Substituir:** o arquivo WebP ocupa o lugar do original na biblioteca de mídia.

Se a conversão falhar, o arquivo original é mantido.

## Requisitos

- WordPress 5.8 ou superior
- PHP 7.4 ou superior, com a extensão GD e suporte a WebP
- WooCommerce é opcional, necessário apenas para as regras de produto

As mensagens exibidas aos usuários estão em português do Brasil.

## Instalação

1. Baixe o ZIP do código-fonte na [última versão](https://github.com/acacioojunior-maker/wjr-webp-auto-converter/releases/latest).
2. No WordPress, acesse **Plugins → Adicionar novo → Enviar plugin**, instale e ative.

Não é preciso configurar nada. Os novos uploads passam a ser processados; as imagens já existentes não são alteradas.

> Por padrão, o arquivo original é **apagado** após a conversão. Para manter uma cópia, defina `WJR_WEBP_DELETE_ORIGINAL` como `false`.

## Configuração

Para mudar os padrões, defina qualquer uma destas constantes no `wp-config.php`, antes da linha que carrega o `wp-settings.php`:

| Constante | Padrão | Descrição |
|---|---|---|
| `WJR_WEBP_MAX_UPLOAD_MB` | `5` | Peso máximo do upload, em MB |
| `WJR_WEBP_MAX_MEGAPIXELS_BOMB` | `25` | Resolução máxima aceita, em megapixels |
| `WJR_WEBP_SQUARE_TOLERANCE` | `0.02` | Tolerância para fotos quadradas (2%) |
| `WJR_WEBP_START_QUALITY` | `90` | Qualidade inicial |
| `WJR_WEBP_PRODUCT_MAX_MP` | `2.0` | Resolução máxima de produto, em megapixels |
| `WJR_WEBP_PRODUCT_MAX_KB` | `350` | Peso-alvo de produto, em KB |
| `WJR_WEBP_PRODUCT_MIN_QUALITY` | `80` | Qualidade mínima de produto |
| `WJR_WEBP_DEFAULT_MAX_KB` | `200` | Peso-alvo das imagens gerais, em KB |
| `WJR_WEBP_DEFAULT_MIN_QUALITY` | `60` | Qualidade mínima das imagens gerais |
| `WJR_WEBP_DELETE_ORIGINAL` | `true` | `false` move o original para `wp-content/wjr-originais-backup/` |

```php
define( 'WJR_WEBP_MAX_UPLOAD_MB', 8 );
define( 'WJR_WEBP_DELETE_ORIGINAL', false );
```

Até a versão 1.5.1, estas constantes usavam o prefixo `WRJ_WEBP_`. Os nomes antigos continuam funcionando, e uma pasta `wrj-originais-backup` já existente continua sendo usada.

## Limitações

- Importações em massa (CSV ou API) podem não informar ao WordPress a qual produto a imagem pertence. Nesse caso, valem as regras do contexto padrão.
- A pasta de backup é protegida por um arquivo `.htaccess`, que só funciona em servidores compatíveis com Apache. No Nginx, bloqueie o acesso a ela na configuração do servidor.

## Histórico de versões

Veja o [readme.txt](readme.txt).

## Licença

[GPL-2.0-or-later](LICENSE). As atualizações usam o [Plugin Update Checker](https://github.com/YahnisElsts/plugin-update-checker).
