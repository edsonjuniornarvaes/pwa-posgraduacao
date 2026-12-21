# PWA — iFud

Trabalho do curso de Pós-Graduação em Desenvolvimento Web e Dispositivos Móveis.

O **iFud** é um Progressive Web App (PWA) de pedidos de uma lanchonete fictícia
("Carbonera"), feito para estudar os recursos de PWA na prática: manifest,
service worker com cache offline, instalação na tela inicial e consumo de uma
API JSON própria em PHP/MySQL.

> **Status: projeto de estudo (2020), sem manutenção ativa.** O código é mantido
> como registro do trabalho da pós-graduação. Não é um produto em produção e
> não deve ser usado como base para um sistema real sem revisão (ver
> [Limitações conhecidas](#limitações-conhecidas)).

## O que o app faz

- **Home** com produtos em destaque (4 itens sorteados do banco) e botão
  "Adicionar ao Dispositivo" (prompt de instalação do PWA).
- **Categorias** no menu (desktop e mobile), carregadas da API, listando os
  produtos de cada categoria.
- **Página do produto** com foto, ingredientes e valor.
- **Carrinho** ("Meu pedido") guardado no `localStorage` do navegador, com
  inclusão, remoção e total.
- **Finalizar pedido**: revisão dos itens e formulário de dados do cliente que
  envia para o checkout do PagSeguro (integração de estudo, formulário HTML
  clássico `pagseguro.uol.com.br/v2/checkout`).
- **Login** em modal (formulário de estudo; a página `pages/login.php` está
  vazia e o endpoint de cliente é apenas um esboço).
- **Página offline** e **página de erro 404** próprias.
- **Instalável**: `manifest.json` (nome, ícones 48/96/192, `display: standalone`,
  tema `#990000`) + service worker (`ifud/sw.js`) que pré-cacheia páginas,
  CSS/JS e imagens e responde do cache, com fallback para a página offline.

## Stack

| Camada | Tecnologia |
| --- | --- |
| Front-end | HTML/CSS/JS puro, [Materialize](https://materializecss.com/) 1.0.0 e [jQuery](https://jquery.com/) 3.4.1 (arquivos vendorizados em `ifud/css` e `ifud/js`, sem gerenciador de pacotes) |
| Ícones | Google Material Icons (CDN do Google Fonts) |
| Back-end | PHP puro (sem framework), PDO |
| Banco de dados | MySQL/MariaDB — dump em `banco de dados.sql` |
| Servidor web | Apache (`.htaccess` com rewrite) ou IIS (`ifud/web.config` equivalente) |
| Pagamento (estudo) | Formulário PagSeguro v2 |

Não há `composer.json`, `package.json` nem etapa de build: as dependências de
front-end são os arquivos minificados versionados no repositório
(`materialize.min.css/js`, `jquery-3.4.1.min.js`, com as versões não
minificadas do Materialize ao lado).

### Sobre as versões das dependências

- **jQuery 3.4.1** (2019) e **Materialize 1.0.0** (2018, última versão do
  projeto original) são as versões da época do trabalho e estão vendorizadas.
- O jQuery 3.4.1 tem vulnerabilidades XSS conhecidas corrigidas em versões
  posteriores (linha 3.5+). Como este é um projeto de estudo arquivado e não
  há ambiente PHP/navegador de teste neste repositório para validar a troca,
  as bibliotecas **não foram atualizadas** nesta revisão — apenas documentadas.
  Para reutilizar o código, atualize o jQuery (e avalie trocar o Materialize,
  descontinuado) testando o app de ponta a ponta.
- A versão do PHP não é declarada no projeto (sem `composer.json`); o código
  usa PDO e sintaxe compatível com o PHP da época (7.x). Rode em PHP atual
  apenas após testar — nada aqui foi validado em PHP 8.

## Estrutura

```
.
├── index.php              # redireciona para /ifud (URL local fixa, ver limitações)
├── .htaccess              # rewrite: tudo que não é arquivo/pasta vira index.php?param=...
├── banco de dados.sql     # schema + seed de categorias e produtos
├── config/
│   └── config.php         # conexão PDO (host, banco, usuário, senha)
├── json/                  # "API" JSON consumida pelo front-end
│   ├── categoria.php      # ?op=categorias | ?op=categoria&id=N
│   ├── produtos.php       # ?op=destaques | ?op=produto&id=N
│   └── cliente.php        # esboço de consulta de cliente
└── ifud/                  # o PWA em si
    ├── index.php          # layout + roteador (?param=pagina → pages/pagina.php)
    ├── manifest.json      # manifest do PWA
    ├── sw.js              # service worker (cache + offline)
    ├── addProduto.php     # recebe o produto e grava no carrinho (localStorage)
    ├── web.config         # rewrite equivalente para IIS
    ├── pages/             # home, categoria, produto, finalizar, erro, offline, login (vazia)
    ├── css/               # materialize(.min).css + style.css
    ├── js/                # jquery, materialize, all.js, carrinho.js e um JS por página
    ├── images/            # logo, ícones do PWA, offline, 404
    └── produtos/          # fotos dos 15 produtos do seed
```

### Como o roteamento funciona

O `.htaccess` (ou `web.config`) reescreve URLs amigáveis para
`index.php?param=<rota>`. Em `ifud/index.php`, o primeiro segmento da rota vira
o nome da página incluída de `ifud/pages/` (padrão: `home`; rota inexistente:
`erro`) e o JavaScript correspondente é carregado de `ifud/js/<pagina>.js`.

### API JSON

Endpoints GET simples que respondem JSON a partir do MySQL via PDO:

| Endpoint | Retorno |
| --- | --- |
| `json/categoria.php?op=categorias` | Todas as categorias, ordenadas por nome |
| `json/categoria.php?op=categoria&id=N` | Produtos da categoria `N` |
| `json/produtos.php?op=destaques` | 4 produtos aleatórios (home) |
| `json/produtos.php?op=produto&id=N` | Um produto pelo id |

`json/cliente.php` é um esboço não utilizado pelo front-end.

### Banco de dados

`banco de dados.sql` cria 6 tabelas — `categoria`, `produto`, `cliente`,
`loja`, `venda` e `item` — e popula `categoria` e `produto` (15 itens, com
foto em `ifud/produtos/`). As tabelas de venda/cliente/loja fazem parte do
modelo estudado, mas o fluxo de compra não grava pedidos no banco (o carrinho
vive no `localStorage` e o fechamento é o formulário do PagSeguro).

## Como rodar localmente

Pré-requisitos: servidor web com PHP e MySQL/MariaDB (ex.: XAMPP, Laragon ou
Apache + PHP + MariaDB). PWA exige contexto seguro: `localhost` funciona para
testar; fora dele, sirva via HTTPS.

1. Clone o repositório dentro da pasta pública do servidor web
   (ex.: `htdocs/pwa-posgraduacao`).
2. Crie um banco MySQL e importe `banco de dados.sql` nele.
3. Ajuste `config/config.php` com host, nome do banco, usuário e senha do seu
   ambiente (não versione credenciais reais).
4. Ajuste os caminhos fixos herdados do ambiente original, se necessário:
   - `index.php` da raiz redireciona para `https://localhost/pwa-2/ifud`;
   - `ifud/manifest.json` usa `start_url: /ifud/index.php?start=pwa`;
   - `ifud/sw.js` pré-cacheia caminhos absolutos `/ifud/...`;
   - o formulário de login em `ifud/index.php` aponta para o domínio usado na
     época do curso.
   Ou seja: o caminho mais simples é servir o projeto de forma que a pasta
   `ifud/` fique em `/ifud/` na raiz do host.
5. Acesse `http://localhost/ifud/` (ou o host configurado) e navegue: home,
   categorias, produto, carrinho e finalizar. Para testar o offline, carregue
   o app uma vez e depois desligue a rede nas ferramentas do navegador.

Não há testes automatizados nem CI neste repositório; a validação é manual, no
navegador.

## Limitações conhecidas

Registro honesto do estado do código de estudo, para ninguém reutilizar sem saber:

- **Dependências antigas e vendorizadas** (jQuery 3.4.1, Materialize 1.0.0),
  sem gerenciador de pacotes — ver seção de versões acima.
- **Caminhos e URLs fixos** do ambiente original (localhost, `/ifud/`, domínio
  do curso) espalhados por `index.php`, `manifest.json`, `sw.js` e no login.
- **Segurança não é foco do trabalho**: há consultas com interpolação direta
  de parâmetro (ex.: `json/produtos.php`), credenciais no `config.php`
  versionado e login apenas esboçado. Não exponha este código na internet
  como está.
- **Checkout de estudo**: formulário PagSeguro v2 (API antiga) com e-mail de
  recebedor fixo no HTML; nenhum pedido é gravado no banco.
- **Service worker simples**: cache-first sem versionamento real de cache
  (nome fixo `ifud`), pré-cache com lista manual de arquivos e um item
  (`/ifud/images/404.png`) que não existe no repositório (o arquivo é
  `404.jpg`), o que pode fazer a instalação do cache falhar.
- Páginas/arquivos vazios ou incompletos: `pages/login.php`, `js/erro.js`,
  `js/sobre.js` (os links "Sobre" e "Contato" caem na página de erro) e o
  botão de download `pwa.zip` da home, que não está no repositório.

## Licença

Sem licença definida. Materialize e jQuery mantêm suas próprias licenças
(MIT), indicadas nos cabeçalhos dos arquivos vendorizados.
