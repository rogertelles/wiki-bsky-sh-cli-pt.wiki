
# Formato deste documento

_Compatible version: v0.8.0_

| `tag` | Mini-dica |
| --- | --- |
| `<>` | Não deve ser omitido |
| `[]` | parâmetro opcional   |
| `...`| Múltiplas ocorrências na mesma linha. | 

### Detalhando :sunglasses:

A parte usando maior e menor tag encerrada `<>` significa que precisa especificar uma string correspondente. 
Não deve ser omitido. 

Por exemplo, `<password>`:unlock: destina-se a ser usado para inserir uma sequência de caracteres para a senha em seu lugar.

Partes incluídas usando-se `[]` significa que eles podem ser omitidos. 
Por exemplo, `[--password <password>]`:unlock: significa que o `--password` é uma opção opcional e a string pode ser omitida.

`...` significa que a parte anterior pode ser especificada várias vezes.

# Formato geral

```bsky [<opções globais>] <comando> [<parâmetros>]```

`<opções globais>` são opções que controlam o comportamento geral do comando bsky. Veja em [Opções globais](#global-options) para detalhes.

`<comando>` especifica a função que o comando bsky executa. Veja em [Referência de comandos](#reference-by-command) para detalhes. Atualmente, a maioria dos comandos exige que uma sessão seja estabelecida usando o comando login.

`<parâmetros>` são opções que controlam o comportamento do `<comando>`. Para mais detalhes veja em [Referência de comandos](#reference-by-command).

# Opções globais :globe_with_meridians:
## Especificando o perfil (`-P`, `--profile`)
Especifique o perfil alvo do comando bsky (= o nome que identifica a conta para a qual o comando é executado). Pode ser usado mesmo que não seja especificado. Se você especificar um perfil, a conta que efetuou login com esse perfil especificado será direcionada.

> [!TIP]
> ```
> bsky login --handle A
> bsky --profile B login --handle B
> bsky --profile C login --handle C
> bsky timeline  # <- Exibir a linha do tempo da conta (handle) A
> bsky --profile B timeline  # <- Exibir a linha do tempo da conta (handle) B
> bsky --profile C timeline  # <- Exibir a linha do tempo da conta (handle) C
> ```

O formato da parte da opção é o seguinte:

```-P <Nome do perfil>```

ou

```--profile <Nome do Perfil>```

`<nome do Perfil>` especifica qualquer sequência de caracteres que atenda às condições a seguir. Pode ser igual ou diferente do nome do identificador.

- O primeiro caractere é um caractere alfanumérico.
- O segundo caractere e os subsequentes são caracteres alfanuméricos, . (period), _ (underscore), - (hyphen).

## Forçar atualização da sessão (`--session-refresh`)
Para gerir a sessão (estado de login) com o servidor Bluesky, são trocadas informações que identificam a sessão com o servidor Bluesky. Estas informações são atualizadas periodicamente por motivos de segurança. Portanto, se você usar o comando bsky para conectar-se ao servidor Bluesky usando informações de identificação de sessão expirada, ocorrerá um erro de expiração. O comando bsky detecta erros de expiração e atualiza automaticamente as informações de identificação da sessão.

Se você não conseguir se conectar ao servidor Bluesky por algum motivo devido às informações da sessão, especificar esta opção forçará uma atualização, o que pode resolver o problema. No entanto, use-o somente quando ocorrer um problema e não o especifique desnecessariamente.

O formato da parte da opção é o seguinte:

```--session-refresh```

## Exibição de informações de versão
Exibe informações de versão do comando bsky. Se esta opção for especificada, outras opções e comandos serão ignorados.

O formato da parte da opção é o seguinte:

```--version```
# command geral

# Comando :pencil2:
Abaixo está uma lista de comandos no momento em que este documento foi criado/atualizado. Observe que pode haver diferenças em relação à situação real devido a razões de manutenção.

Você pode exibir a ajuda para cada comando especificando ajuda ao lado de cada comando, conforme mostrado abaixo.

```bsky <comando> help```

| Nome do comando | Visão geral | Referência por comando |
| --- | --- | --- |
| `login` | Estabelece uma sessão com a conta especificada (handle). | [Login (`login`)](#login-login) |
| `logout` | Descarta a sessão atual. | [Logout (`logout`)](#logout-logout) |
| `timeline` | Exibe a linha do tempo da sua própria conta. | [Mostra Timeline (`timeline`)](#timeline-display-timeline) |
| `feed` | Exibe um feed personalizado (gerador de feed). | [Exibição de feed personalizado (`feed`)](#Exibir-feed-personalizado) |
| `author-feed` | Exibe o feed do usuário especificado (posts). | [Exibição de feed de usuário especificado (`author-feed`)](#Exibir-feed-de-usuário-especificado) |
| `post` | Posts um post (atualmente apenas texto). | [Post (`post`)](#post-post) |
| `posts` | Faça várias postagens (thread posts, etc.). | [Várias postagens (posts) (`posts`)](#Multiple-posts) |
| `reply` | Responder à postagem especificada. | [Responder (`reply`)](#Responder-reply) |
| `repost` | Reposte (compartilhe com os seguidores) a postagem especificada. | [Repost (`repost`)](#Repostar-repost) |
| `quote` | Citando a postagem especificada e postando-a (atualmente apenas texto). | [Citar post (`quote`)](#Citar-post) |
| `like` | Curtir a postagem especificada. | [Curtir (`like`)](#like-like) |
| `thread` | Exibe o tópico (relacionamento de resposta) referente à postagem especificada. | [Exibindo tópicos (reply-related posts) (`thread`)](#Exibir-tópicos-relativo-a-postagem) |
| `profile` | Exibe o perfil do usuário especificado. | [Exibição de perfil (`profile`)](#Exibir-o-perfil) |
| `info` | Exibe informações relacionadas ao comando bsky. | [Exibindo informações relacionadas ao comando bsky (`info`)](#Mostrar-comando-info) |
| `size` | Exibe o número de caracteres no texto especificado. | [Exibição de tamanho (`size`)](#Exibir-tamanho) |
| `help` | Exibir informações de ajuda para uma lista de comandos. | [Exibição de ajuda da lista de comandos (`help`)](#Exibir-a-lista-do-help) |
| `version` | Exibe informações de versão para o comando bsky. | [exibição do número da versão do comando bsky (`version`)](#Exibir-número-da-versão) |

# reference-by-command

# Referência por comando
Detalhes para cada comando descrito em [Comando](#command-geral) são fornecidos abaixo.

## Login (`login`)
Executa autenticação estabelece uma sessão (estado do login) com a conta especificada.

```bsky login [--handle <NomeDaConta>] [--password <password>]```:unlock:

-  Para <NomeDaConta>, especifique o nome de usuário da conta Bluesky que você está usando. O sinal de arroba no início do nome de usuário não é obrigatório. O login usando o endereço de e-mail não é possível no momento. Para a conta padrão Bluesky, o nome de domínio (.bsky.social) é opcional. Você também pode especificar um domínio que você mesmo configurou.
- Para <password>,:unlock: especifique a senha correspondente ao identificador (nome de usuário).

Se você omitir um ou ambos `--handle` e `--password`, um prompt aparecerá na tela permitindo que você insira o item omitido.

A autenticação também suporta 2FA (autenticação de dois fatores). Se o 2FA estiver ativado, você será solicitado a inserir o código de login. Um e-mail com um código de login será enviado para o endereço de e-mail cadastrado em sua conta. Digite o código de login no e-mail para concluir a autenticação.

## Logout (`logout`)
Descarta a sessão (estado de login).

```bsky logout```

# timeline-display-timeline

## Exibição da linha do tempo (`timeline`)
Exibe a linha do tempo da conta em que você está conectado (postagens suas e dos usuários que você segue, etc.).

```bsky timeline [--limit <contagem máxima de exibição>] [--next] [--output-langs] [--output-id] [--output-via] [--output-json]```

- `--limit <número máximo de postagens>` indica o número máximo de postagens a serem exibidas. O número especificado de postagens nem sempre pode ser exibido, como postagens excluídas, etc., que não são exibidas mesmo que sejam contadas. Você pode especificar um valor de 1 a 100 (o padrão é 50 se a opção `--limit` for omitida.).
- `--next` instrui a exibir a continuação do número de itens exibidos com o comando `timeline` anterior.
- `--output-langs` instrui a exibir as informações do idioma especificado no momento da postagem.
- `--output-id` instrui a exibir informações de identificação interna, como (AT-)URI and CID.
- `--output-via` instrui a exibir o nome do cliente (app) utilizado para a postagem, caso a informação exista nos dados da postagem (campo não oficial `via`).
- `--output-json` saídas no formato JSON. Este é o conteúdo da resposta da API `app.bsky.feed.getTimeline`. As opções `--output-langs`, `--output-id` e `--output-via` são ignoradas.

## Exibir feed personalizado

Exibição de feed personalizada (`feed`)

Exibe postagens do feed personalizado especificado (gerador de feed).

```bsky feed --actor <handle or DID> --record-key <record key> [--limit <contagem máxima de exibição>] [--next] [--output-langs] [--output-id] [--output-via] [--output-json]```

```bsky feed --handle <handle> --record-key <record key> [--limit <contagem máxima de exibição>] [--next] [--output-langs] [--output-id] [--output-via] [--output-json]```

```bsky feed --did <DID> --record-key <record key> [--limit <contagem máxima de exibição>] [--next] [--output-langs] [--output-id] [--output-via] [--output-json]```

```bsky [--url] <bsky.app feed URL> [--limit <contagem máxima de exibição>] [--next] [--output-langs] [--output-id] [--output-via] [--output-json]```

- `--actor`, `--handle`, `--did` especifique o usuário que criou o feed personalizado (gerador de feed). A única diferença entre eles é o tipo de identificador e DID (ID interno que indica o usuário) que pode ser especificado.
- `--record-key <record key>` é uma string de identificação para o usuário que cria o feed personalizado (gerador de feed). Por exemplo, uma chave de registro típica para usuários do bsky.app é `whats-hot` (aquela sugerida como "Discover" ao criar uma conta).
- `[--url] <bsky.app feed URL>` especifica o URL para exibir o feed personalizado (gerador de feed) no cliente oficial Bluesky. Geralmente, o formato é o seguinte.
  - `https://bsky.app/profile/<handle or DID>/feed/<record key>`
  - For example, the feed URL for bsky.app user's `whats-hot` record key is as follows:
  - `https://bsky.app/profile/bsky.app/feed/whats-hot`
- `--limit <número máximo de postagens>` indica o número máximo de postagens a serem exibidas. O número especificado de postagens nem sempre pode ser exibido, como postagens excluídas, etc., que não são exibidas mesmo que sejam contadas. Você pode especificar um valor de 1 a 100 (o padrão é 50 se a opção `--limit` for omitida).
- `--next` instrui a exibir a continuação do número de itens exibidos com o comando `feed` anterior.
- `--output-langs` instrui a exibir as informações do idioma especificado no momento da postagem.
- `--output-id` instrui a exibir informações de identificação interna, como (AT-)URI and CID.
- `--output-via` instrui a exibir o nome do cliente (app) utilizado para a postagem, caso a informação exista nos dados da postagem (campo não oficial `via`).
- `--output-json` outputs no formato JSON. Este é o conteúdo da resposta da API `app.bsky.feed.getFeed`. As opções `--output-langs`, `--output-id` e `--output-via` são ignoradas.

## Exibir feed de usuário especificado 

Exibição de feed de usuário especificado (`author-feed`)
Exibe o feed (postagens) do usuário especificado.

```bsky author-feed --actor <handle or DID> [--filter <filter>] [--limit <contagem máxima de exibição>] [--next] [--output-langs] [--output-id] [--output-via] [--output-json]```

```bsky author-feed --handle <handle> [--filter <filter>] [--limit <contagem máxima de exibição>] [--next] [--output-langs] [--output-id] [--output-via] [--output-json]```

```bsky author-feed --did <DID> [--filter <filter>] [--limit <contagem máxima de exibição>] [--next] [--output-langs] [--output-id] [--output-via] [--output-json]```

- `--actor`, `--handle`, `--did` especifique o usuário que criou o feed personalizado (gerador de feed). A única diferença entre eles é o tipo de identificador e DID (ID interno que indica o usuário) que pode ser especificado.
- `--filter <filter>` indica o tipo de postagens a serem exibidas. O seguinte pode ser especificado.

| Sequência especificada em `<filter>` | Resumo do filtro |
| --- | --- |
| `posts-with-replies` | Exibe postagens com respostas. Este é o padrão se a opção `--filter` não for especificada. |
| `posts-no-replies` | Exibe postagens que não contêm respostas. |
| `posts-with-media` | Exibe postagens que possuem mídia anexada (incorporada), como imagens. |
| `posts-and-author-threads` | Exibe postagens sem respostas e tópicos apenas do usuário especificado. |

- `--limit <número máximo de postagens>` indica o número máximo de postagens a serem exibidas. O número especificado de postagens nem sempre pode ser exibido, como postagens excluídas, etc., que não são exibidas mesmo que sejam contadas. Você pode especificar um valor de 1 a 100 (o padrão é 50 se a opção `--limit` for omitida).
- `--next` instrui a exibir a continuação do número de itens exibidos com o comando `author-feed` anterior.
- `--output-langs` instrui a exibir as informações do idioma especificado no momento da postagem.
- `--output-id` instrui a exibir informações de identificação interna, como (AT-)URI and CID.
- `--output-via` instrui a exibir o nome do cliente (app) utilizado para a postagem, caso a informação exista nos dados da postagem (campo não oficial `via`).
- `--output-json` saídas no formato JSON. Este é o conteúdo da resposta da API `app.bsky.feed.getAuthorFeed`. As opções `--output-langs`, `--output-id` e `--output-via` são ignoradas.

## Post (`post`)
Faça uma postagem.

```bsky post [--text '<text>'] [--text-file '<caminho para arquivo de texto>'] [--image<N> <caminho para o arquivo de imagem> [--alt<N> '<alt text>']]... [--linkcard-index <link index>] [--url <display mode>] [--langs '<language code>[,...]'] [--preview] [--output-json]```

- `--text '<text>'` especifica o texto a ser postado. Recomenda-se usar aspas simples para evitar que espaços, novas linhas e caracteres de escape sejam interpretados pelo shell.
  - Se a entrada padrão (pipe/redirect) for especificada, esta opção será ignorada.
- `--text-file '<caminho para arquivo de texto>'` especifica o caminho do arquivo que contém o texto a ser postado. Apenas um único arquivo pode ser especificado.
  - Examplo: `--text-file '/path/to/a.txt'`
  - Se a entrada padrão (pipe/redirect) for especificada, esta opção será ignorada.
- `--image<N> <caminho para o arquivo de imagem>` especifica a imagem a ser anexada à postagem. Até 4 podem ser especificados.
  - `<N>` especifica um número de 1 a 4. Se omitido, é o mesmo que especificar 1. Especifique após `--image` sem espaços.
- `--alt<N> '<alt text>'` especifica o texto ALT (alternativo) da imagem. Esta é a descrição da imagem fornecida para pessoas com deficiência visual e baixa visão.
  - `<N>` especifica um número de 1 a 4 que corresponde à imagem especificada em `--image<N>`. Se omitido, é o mesmo que especificar 1. Especifique após `--alt` sem espaços.
- `--linkcard-index <link index>` especifica o URL do link a ser exibido no cartão de link quando o texto contém um URL de link. Se esta opção for omitida, será assumido que `<link index>` está definido como 1 (direcionando o primeiro URL do link).
  - `<link index>` especifica um número. Especifique o número da ordem de aparência de vários URLs de link que existem no texto para gerar um cartão de link. Se você especificar 0, nenhum cartão de link será gerado.
- `--url <display mode>` especifica como o URL contido no texto da postagem é exibido. O seguinte pode ser especificado.

| String especificada para `<display mode>` | Método de exibição de URL |
| --- | --- |
| `omit-tail` | Se o URL for maior que um determinado comprimento, ele será encurtado omitindo a última parte. Este é o padrão se a opção `--url` não for especificada. |
| `omit-middle` | Se o URL for maior que um determinado comprimento, ele será encurtado omitindo a parte do meio. |
| `full` | Torna o URL conforme especificado sem encurtá-lo. No entanto, dependendo do cliente de exibição, pode ser abreviado. |

- `--langs '<language code>[,...]'` especifica o código do idioma (como en , ja ou pt) incluído na postagem. Para códigos de vários idiomas, especifique-os como uma lista separada por vírgulas, 
- `--preview` na verdade não publica, mas apenas exibe (visualiza) o conteúdo da postagem para confirmação.
- `--output-json` saídas no formato JSON. Este é o conteúdo da resposta da API `app.bsky.feed.getPosts`.

A postagem será exibida como o resultado da execução.

Apenas uma das opções `--text` e a opção `--text-file` podem ser especificadas.

O texto pode ser especificado a partir da entrada padrão (pipe/redirecionamento/interativo). Se nenhuma das opções `--text`, opção `--text-file` e entrada padrão (pipe/redirect) forem especificadas, a entrada será interativa.

Se você especificar uma imagem, um cartão de link não será gerado, mesmo que exista um URL de link no texto.

Novas linhas no final do texto são ignoradas.

## Multiple posts

Várias postagens (`posts`) <br>
 Faça várias postagens. <br>
 Você pode selecionar postagens de tópicos, etc. <br>
 Atualmente, apenas texto pode ser especificado.

```bsky posts [--mode <multiple post mode>] [--text '<text>'] [--text-files '<Caminho do arquivo>[:...]'] [--url <display mode>] [--langs '<language code>[,...]'] [--separator-prefix '<string delimitadora>'] [--preview] [--output-json]```

- `--mode <multiple post mode>` especifica o relacionamento entre várias postagens. O seguinte pode ser especificado.

| String especificada para `<multiple post mode>` | Visão geral da operação de lançamento |
| --- | --- |
| `thread` | Postagens diferentes da primeira são respostas ao **previous post**. Este é o padrão se a opção `--mode` não for especificada. |
| `sibling` | Postagens diferentes da primeira são respostas ao **first post**. |
| `independence` | Todas as postagens são independentes e não estão relacionadas a respostas. |

- `--text '<text>'` especifica o texto a ser postado. Recomenda-se usar aspas simples para evitar que espaços, novas linhas e caracteres de escape sejam interpretados pelo shell.
- `--text-files '<file path>[:...]'` especifica o caminho do arquivo que contém o texto a ser postado. Especifique vários caminhos de arquivo separando-os com dois pontos.
  - Exemplo: `--text-files '/path/to/a.txt:/path/to/b.txt'`
- `--url <display mode>` especifica como o URL contido no texto da postagem é exibido. O seguinte pode ser especificado.

| String especificada para `<display mode>` | Método de exibição de URL |
| --- | --- |
| `omit-tail` | Se a URL for maior que um determinado comprimento, ela será encurtada omitindo a última parte. Este é o padrão se a opção `--url` não for especificada. |
| `omit-middle` | Se o URL for maior que um determinado comprimento, ele será encurtado omitindo a parte do meio. |
| `full` | Torna o URL conforme especificado sem encurtá-lo. No entanto, dependendo do cliente de exibição, pode ser abreviado. |

- `--langs '<language code>[,...]'` especifica o código do idioma (such as en , ja ou pt) incluído na postagem. Para códigos de vários idiomas, especifique-os como uma lista separada por vírgulas.
- `--separator-prefix '<separator string>'` divide postagens dentro de um único texto especificado (`--text` option, um arquivo especificado pelo `--text-files` option, ou entrada padrão) nas linhas que começam com o especificado `<separator string>`.
  - A própria linha delimitadora é excluída da postagem.
  - Na linha delimitadora, tudo, desde `<separator string>` até o final da linha (quebra de linha) é ignorado (tratado como um comentário).
  - Se o conteúdo da unidade separada for apenas uma quebra de linha, essa parte será excluída da postagem.
- `--preview` na verdade não publica, mas apenas exibe (visualiza) o conteúdo da postagem para confirmação.
- `--output-json` saídas no formato JSON. O conteúdo mudará dependendo do `--mode` option.

| String especificada para `<multiple post mode>` na opção `--mode`  | conteúdo de saída JSON |
| --- | --- |
| `thread` | Este é o conteúdo da resposta para a API `app.bsky.feed.getPostThread`, que especifica a primeira postagem. |
| `sibling` | Este é o conteúdo da resposta para a API `app.bsky.feed.getPostThread`, que especifica a primeira postagem. |
| `independence` | Este é o conteúdo da resposta para a API `app.bsky.feed.getPosts`, que especifica todas as postagens. |

A postagem será exibida como o resultado da execução.

O texto pode ser especificado a partir da entrada padrão (pipe/redirect/interactive). Se nenhuma das opções `--text`, opção `--text-files` e entrada padrão (pipe/redirect) forem especificadas, a entrada será interativa.

Entrada padrão (pipe/redirect), opção `--text` e opção `--text-files` podem ser especificadas ao mesmo tempo. A ordem de envios múltiplos será o texto especificado na entrada padrão -> texto especificado em `--text` -> arquivos especificados em `--text-files`.

O número máximo total de postagens será 10.

Imagens e índice de links não são suportados atualmente.

Novas linhas no final do texto são ignoradas.

## Responder reply 

Responder à postagem especificada, o popular (`reply`).

```bsky reply --index <index> [--text '<text>'] [--text-file '<caminho para arquivo de texto>''] [--image<N> <path to image file> [--alt<N> '<alt text>']]... [--linkcard-index <link index>] [--url <display mode>] [--langs '<language code>[,...]'] [--preview] [--output-json]```

```bsky reply --uri <AT-URI> --cid <CID> [--text '<text>'] [--text-file '<caminho para arquivo de texto>''] [--image<N> <path to image file> [--alt<N> '<alt text>']]... [--linkcard-index <link index>] [--url <display mode>] [--langs '<language code>[,...]'] [--preview] [--output-json]```

- `--index <index>` especifica o valor de `[ViewIndex:<index>]` que é exibido no início das postagens exibidas usando os comandos `timeline` ou `feed`, etc. Isso indicará a postagem à qual você está respondendo.
-  `--uri <AT-URI> e --cid <CID>` especifique o valor que será exibido (`[uri:<AT-URI>]`, `[cid:<CID>]`) quando a opção `--output-id` é especificada com a linha do tempo ou comando de feed. Isso indicará a postagem à qual você está respondendo.
- `--text '<text>'` especifica o texto a ser postado. Recomenda-se usar aspas simples para evitar que espaços, novas linhas e caracteres de escape sejam interpretados pelo shell.
  - Se a entrada padrão (pipe/redirect) for especificada, esta opção será ignorada.
- `--text-file '<caminho para arquivo de texto>'` especifica o caminho do arquivo que contém o texto a ser postado. Apenas um único arquivo pode ser especificado.
  - Exemplo: `--text-file '/path/to/a.txt'`
  - Se a entrada padrão (pipe/redirect) for especificada, esta opção será ignorada.
- `--image<N> <caminho para o arquivo de imagem>` especifica a imagem a ser anexada à postagem. Até 4 podem ser especificados.
  - `<N>` especifica um número de 1 a 4. Se omitido, é o mesmo que especificar 1. Especifique após `--image` sem espaços.
- `--alt<N> '<alt text>'` especifica o texto ALT (alternativo) da imagem. Esta é a descrição da imagem fornecida para pessoas com deficiência visual e baixa visão.
  - `<N>` especifica um número de 1 a 4 que corresponde à imagem especificada em `--image<N>`. Se omitido, é o mesmo que especificar 1. Especifique após `--alt` sem espaços.
- `--linkcard-index <link index>` especifica o URL do link a ser exibido no cartão de link quando o texto contém um URL de link. Se esta opção for omitida, assume-se que `<link index>` está definido como 1 (direcionando o primeiro URL do link).
  - `<link index>` especifica um número. Especifique o número da ordem de aparência de vários URLs de link que existem no texto para gerar um cartão de link. Se você especificar 0, nenhum cartão de link será gerado.
- `--url <display mode>` especifica como o URL contido no texto da postagem é exibido. O seguinte pode ser especificado.

| String especificada para `<display mode>` | Método de exibição de URL |
| --- | --- |
| `omit-tail` | Se o URL for maior que um determinado comprimento, ele será encurtado omitindo a última parte. Este é o padrão se a opção `--url` não for especificada. |
| `omit-middle` | Se o URL for maior que um determinado comprimento, ele será encurtado omitindo a parte do meio. |
| `full` | Torna o URL conforme especificado sem encurtá-lo. No entanto, dependendo do cliente de exibição, pode ser abreviado. |

- `--langs '<language code>[,...]'` especifica o código do idioma (como en ou ja) incluído na postagem. Para códigos de vários idiomas, especifique-os como uma lista separada por vírgulas.
- `--preview` na verdade não publica, mas apenas exibe (visualiza) o conteúdo da postagem para confirmação.
- `--output-json` saídas no formato JSON. Este é o conteúdo da resposta da API `app.bsky.feed.getPosts`.

A postagem será exibida como o resultado da execução.

Apenas `--text` ou a opção `--text-file` pode ser especificada.

O texto pode ser especificado a partir da entrada padrão (pipe/redirecionamento/interativo). Se nenhuma das opções `--text`, opção `--text-file` e entrada padrão (pipe/redirect) forem especificadas, a entrada será interativa.

Se você especificar uma imagem, um cartão de link não será gerado, mesmo que exista um URL de link no texto.

Novas linhas no final do texto são ignoradas.

## Repostar repost
 
Reposte (`repost`) (compartilhe com seus seguidores) uma postagem especificada.

```bsky repost --index <index> [--output-json]```

```bsky repost --uri <AT-URI> --cid <CID> [--output-json]```

- `--index <index>` especifica o valor de `[ViewIndex:<index>]` que é exibido no início das postagens exibidas usando os comandos `timeline` ou `feed`, etc. Isso indicará a postagem a ser postada novamente.
-  `--uri <AT-URI> e --cid <CID>` especifique o valor que será exibido (`[uri:<AT-URI>]`, `[cid:<CID>]`) quando o --output-id option é especificado com a linha do tempo ou comando de feed. Isso indicará a postagem a ser postada novamente.
- `--output-json` saídas no formato JSON. O conteúdo é o seguinte. A opção `--output-id` é ignorada.
```
{
  "repost":<Response content of API com.atproto.repo.createRecord>,
  "original":<Response content of API app.bsky.feed.getPosts>
}
```

Como resultado da execução, será exibido o post a ser repostado e o uri de repostagem (AT-URI).

## Citar post

Citação de postagem (`quote`)

Citando e postando uma postagem especificada.

```bsky quote --index <index> [--text '<text>'] [--text-file '<caminho para arquivo de texto>''] [--linkcard-index <link index>] [--url <display mode>] [--langs '<language code>[,...]'] [--preview] [--output-json]```

```bsky quote --uri <AT-URI> --cid <CID> [--text '<text>'] [--text-file '<caminho para arquivo de texto>''] [--image<N> <caminho para o arquivo de imagem> [--alt<N> '<alt text>']]... [--linkcard-index <link index>] [--url <display mode>] [--langs '<language code>[,...]'] [--preview] [--output-json]```

- `--index <index>` especifica o valor de `[ViewIndex:<index>]` que é exibido no início das postagens exibidas usando os comandos `timeline` ou `feed`, etc. Isso indica a postagem a ser citada.
-  `--uri <AT-URI> e --cid <CID>` especificam o valor que será exibido (`[uri:<AT-URI>]`, `[cid:<CID>]`) quando a opção --output-id para especificada com a linha do tempo ou comando de feed. Isso indica a postagem a ser citada.
- `--text '<text>'` especifica o texto a ser postado. Recomenda-se usar aspas simples para evitar que espaços, novas linhas e caracteres de escape sejam interpretados pelo shell.
  - Se a entrada padrão (pipe/redirect) for especificada, esta opção será ignorada.
- `--text-file '<caminho para arquivo de texto>''` especifica o caminho do arquivo que contém o texto a ser postado. Apenas um único arquivo pode ser especificado.
  - Example: `--text-file '/path/to/a.txt'`
  - Se a entrada padrão (pipe/redirect) for especificada, esta opção será ignorada.
- `--image<N> <caminho para o arquivo de imagem>` especifica a imagem a ser anexada à postagem. Até 4 podem ser especificados.
  - `<N>` especifica um número de 1 a 4. Se omitido, é o mesmo que especificar 1. Especifique após `--image` sem espaços.
- `--alt<N> '<alt text>'` especifica o texto ALT (alternativo) da imagem. Esta é a descrição da imagem fornecida para pessoas com deficiência visual e baixa visão.
  - `<N>` especifica um número de 1 a 4 que corresponde à imagem especificada em `--image<N>`. Se omitido, é o mesmo que especificar 1. Especifique após `--alt` sem espaços.
- `--linkcard-index <link index>` especifica o URL do link a ser exibido no cartão de link quando o texto contém um URL de link. Se esta opção for omitida, será assumido que `<índice do link>` está definido como 1 (direcionando o primeiro URL do link).
  - `<link index>` especifica um número. Especifique o número da ordem de aparência de vários URLs de link que existem no texto para gerar um cartão de link. Se você especificar 0, nenhum cartão de link será gerado.
- `--url <display mode>` especifica como o URL contido no texto da postagem é exibido. O seguinte pode ser especificado.

| String especificada para `<display mode>` | Método de exibição de URL |
| --- | --- |
| `omit-tail` | Se o URL for maior que um determinado comprimento, ele será encurtado omitindo a última parte. Este é o padrão se a opção `--url` não for especificada. |
| `omit-middle` | Se o URL for maior que um determinado comprimento, ele será encurtado omitindo a parte do meio. |
| `full` | Torna o URL conforme especificado sem encurtá-lo. No entanto, dependendo do cliente de exibição, pode ser abreviado. |

- `--langs '<language code>[,...]'` especifica o código do idioma (como en ou ja) incluído na postagem. Para códigos de vários idiomas, especifique-os como uma lista separada por vírgulas.
- `--preview` na verdade não publica, mas apenas exibe (visualiza) o conteúdo da postagem para confirmação.
- `--output-json` saídas no formato JSON. Este é o conteúdo da resposta da API `app.bsky.feed.getPosts`.

A postagem será exibida como o resultado da execução.

Apenas uma das opções `--text` e a opção `--text-file` podem ser especificadas.

O texto pode ser especificado a partir da entrada padrão (pipe/redirecionamento/interativo). Se nenhuma das opções `--text`, opção `--text-file` e entrada padrão (pipe/redirect) forem especificadas, a entrada será interativa.

Se você especificar uma imagem, um cartão de link não será gerado, mesmo que exista um URL de link no texto.

Novas linhas no final do texto são ignoradas.

## Curtir (`like`)
Curtir uma postagem especificada.

```bsky like --index <index> [--output-json]```

```bsky like --uri <AT-URI> --cid <CID> [--output-json]```

- `--index <index>` especifica o valor de `[ViewIndex:<index>]` que é exibido no início das postagens exibidas usando os comandos `timeline` ou `feed`, etc. Isso indica a postagem a ser curtida.
-  `--uri <AT-URI> and --cid <CID>` especifique o valor que será exibido (`[uri:<AT-URI>]`, `[cid:<CID>]`) quando a opção --output-id for especificada com o comando timeline ou feed. Isso indica a postagem a ser curtida.
- `--output-json` saídas no formato JSON. O conteúdo é o seguinte.
```
{
  "like":<Response content of API com.atproto.repo.createRecord>,
  "original":<Response content of API app.bsky.feed.getPosts>
}
```

Como resultado da execução, será exibido o post a ser curtido e o uri like (AT-URI).

## Exibir tópicos relativo a postagem 

displaying-threads-reply-related-posts-thread (reply-related-posts) (`thread`)

Exibe o tópico (destino da resposta da postagem, cadeia de respostas à postagem) relacionado à postagem especificada.

```bsky --index <index> [--depth <número máximo de níveis para exibir respostas a uma postagem especificada>] [--parent-height <número máximo de níveis para exibir respostas de especificado post>] [--output-langs] [--output-id] [--output-via] [--output-json]```

```bsky --uri <AT-URI> [--depth <número máximo de níveis para exibir respostas a determinados post>] [--parent-height <número máximo de níveis para exibir respostas de especificado post>] [--output-langs] [--output-id] [--output-via] [--output-json]```

- `--index <index>` especifica o valor de `[ViewIndex:<index>]` que é exibido no início das postagens exibidas usando os comandos `timeline` ou `feed`, etc. Isso indicará quais postagens serão exibidas no tópico.
-  `--uri <AT-URI> and --cid <CID>` especifique o valor que será exibido (`[uri:<AT-URI>]`, `[cid:<CID>]`) quando a opção --output-id for especificada com o comando timeline ou feed. Isso indicará quais postagens serão exibidas no tópico.
- `--depth <número máximo de níveis para exibir respostas a uma postagem especificada>` especifica o número máximo de camadas a serem exibidas na cadeia (camadas) de respostas para respostas... para a postagem especificada. Você pode especificar um valor de 0 a 1000 (o padrão é 6 se a opção ``--depth` for omitida).
- `--parent-height <número máximo de níveis para exibir respostas da postagem especificada>` especifica o número máximo de níveis para exibir a cadeia (camada) de destino da resposta da postagem especificada. Você pode especificar um valor de 0 a 1000 (o padrão é 80 se a opção `--parent-height` for omitida).
- `--output-langs` instrui a exibir as informações do idioma especificado no momento da postagem.
- `--output-id` instrui a exibir informações de identificação interna, como (AT-)URI and CID.
- `--output-via` instrui a exibir o nome do cliente (app) utilizado para a postagem, caso a informação exista nos dados da postagem (campo não oficial `via`).
- `--output-json` saídas no formato JSON. Este é o conteúdo da resposta da API `app.bsky.feed.getPostThread`. O `--output-langs`, `--output-id` and `--output-via` outras opções serão ignoradas.

Como resultado, serão exibidos tópicos relacionados à resposta centralizados na postagem especificada. O índice da postagem especificada é 0, a direção da resposta é um índice começando com um número negativo e a resposta à postagem é um índice começando com um número positivo. Como pode haver múltiplas respostas a uma postagem, será criada uma estrutura em árvore que mostra o número de respostas em cada nível, separadas por hífens.

## Exibir o perfil
 
Exibe o perfil do usuário especificado (`profile`).

```bsky profile --actor <handle or DID> [--output-id] [--output-json]```

```bsky profile --handle <handle> [--output-id] [--output-json]```

```bsky profile --did <DID> [--output-id] [--output-json]```

- `--actor`, `--handle`, `--did` especifique o usuário. A única diferença entre eles é o tipo de identificador e DID (ID interno que indica o usuário) que podem ser especificados.
 Se ambos forem omitidos, serão exibidas as informações do perfil do próprio usuário logado.
- `--output-id` instrui para exibir informações de identificação interna, como (AT-)URI e CID.
- `--output-json` no formato JSON. 
 Este será o conteúdo da resposta da API `app.bsky.actor.getProfile`. 
 A opção `--output-id` é ignorada.


# Mostrar comando info

## Exibindo informações relacionadas ao comando bsky (`info`)

```bsky info <subcommand>```

Os seguintes valores podem ser especificados para `<subcommand>`.

| `<subcommand>` | Exibir conteúdo |
| --- | --- |
| session | Informações sobre a sessão<br>Status de login, identificador, índice de exibição, etc. |
| meta | bsky meta informações de comando.<br>como caminho e configurações de personalização. |

### `session` subcommand
```bsky info session [<opção de exibição de destino>]```

Ao especificar as opções de destino de exibição a seguir, você poderá exibir somente os destinos especificados. 
Se omitido, todos os alvos serão exibidos.

| `<Destino>` | Vai exibir este conteúdo |
| --- | --- |
| `--all` | Mostrar todos os alvos. |
| `--which` | Exibe o caminho do arquivo de armazenamento de informações da sessão. |
| `--status` | Exibir status de login. |
| `--login` | Exibir data e hora de login. |
| `--refresh` | Exibe a data e hora de atualização das informações de identificação da sessão mais recente. |
| `--handle` | Exibe o identificador do usuário logado. |
| `--did` | Exibe o DID do usuário logado. |
| `--index` | Exibe informações de índice de exibição (número de índice) para comandos timeline/feed/thread, etc. Se a opção `--output-id` também for especificada, informações de identificação interna como AT-URI e cid correspondentes ao número de índice também serão exibido. |
| `--cursor` | Exibe informações do cursor durante a paginação, especificando a opção `--next` com o comando timeline/feed/thread, etc. |
| `--output-id` | Exibir também informações de identificação interna para alguns monitores. |
| `--output-json` | Saída em formato JSON. Outras opções são ignoradas. |

### `meta` subcommand
```bsky info meta [<opção de exibição de destino>]```

y apenas os alvos especificados. Se omitido, todos os alvos serão exibidos.

| `<opção do parâmetro>` | Exibe o conteúdo |
| --- | --- |
| `--all` | Mostrar todos os alvos. |
| `--path` | Exibir informações de caminho para diretórios e arquivos relacionados. |
| `--config` | Exibir informações de personalização. |
| `--profile` | Exibe o nome do perfil da sessão ativa (não desconectada). `(padrão)` é a sessão quando nenhuma opção de perfil é especificada como opção global. |
| `--output-json` | Saída em formato JSON. Outras opções são ignoradas. |

## Exibir tamanho 

Exibe o número de caracteres no texto especificado (`size`).

```bsky size [--text '<text>'] [--text-files '<test file path>[:...]'] [--separator-prefix '<separator string>'] [--count-only] [--output-json]```

- `--text '<text>'` especifica o texto do post candidato cuja contagem de caracteres deve ser exibida. Recomenda-se usar aspas simples para evitar que espaços, novas linhas e caracteres de escape sejam interpretados pelo shell.
- `--text-files '<text file path>[:...]'` especifica o caminho do arquivo que contém o texto do post candidato cuja contagem de caracteres deve ser exibida. Para vários arquivos, especifique-os separando-os com dois pontos.
- `--separator-prefix '<separator string>'` divide postagens dentro de um único texto especificado (opção `--text`, um arquivo especificado pela opção `--text-files` ou entrada padrão) nas linhas que começam com o especificado `<separator string>`.
  - A própria linha delimitadora é excluída da postagem.
  - Na linha delimitadora, tudo desde `<separator string>` até o final da linha (quebra de linha) é ignorado (tratado como um comentário).
  - Se o conteúdo da unidade separada for apenas uma quebra de linha, essa parte será excluída da postagem.
- `--count-only` exibe apenas o número de caracteres se especificado.
- `--output-json` saídas no formato JSON. A opção `--count-only` é ignorada.

O texto pode ser especificado a partir da entrada padrão (pipe/redirecionamento/interativo). 
Se nenhuma das opções `--text`, opção `--text-files` e entrada padrão (pipe/redirect) forem especificadas, a entrada será interativa.

Entrada padrão (pipe/redirect), opção `--text` e opção `--text-files` podem ser especificadas ao mesmo tempo.

As novas linhas no final do texto são ignoradas.

Se `--count-only` não for especificado, se o limite de postagem de 300 caracteres foi excedido ou não e o caminho do arquivo de texto também será exibido.

## Exibir a lista do help

Exibindo a lista de comandos de (`help`)

```bsky help```

Resultado...

| --- | --- |
|comandos:| funcionalidade |
| --- | --- |
|  login       | login to Bluesky for create session.  |
|  logout      | logout from Bluesky for clear session.|
|  timeline    | show timeline (now incomplete).|
|  feed        | show custom feed (feed generator).|
|  author-feed | show author feed.|
|  post        | post text.|
|  posts       | multiple text posts.|
|  reply       | reply to existing post.|
|  repost      | repost of existing post.|
|  quote       | post by quoting an existing post.|
|  like        | like on existing post.|
|  thread      | show thread of specified post.|
|  profile     | show profile.|
|  info        | show session/meta informations.|
|  size        | show number of characters in text.|
|  help        | show this help.|
|  version     | show bsky CLI version.|



## Exibir número da versão 

Referente ao comando bsky (`version`)

Exibe o número da versão do comando bsky.

Isto é o mesmo que especificar `--version` como uma opção global.

```bsky version```
