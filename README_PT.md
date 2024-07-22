# Em andamento a tradução

## Agradecimentos 
#### Quero agradecer ao grande trabalho feito por [bills-appworks](https://github.com/bills-appworks) e por compartilhar conosco. Recomendo incluir uma estrela no projeto aqui [bsky-sh-cli](https://github.com/bills-appworks/bsky-sh-cli)

(O conteúdo é _**quase**_ igual ao do repositório README. Podem ocorrer diferenças por motivos de manutenção.)

# Bluesky em shell sh

Bluesky CLI (Interface da Linha de comando) implementação em shell script

<img src="https://github.com/bills-appworks/bsky-sh-cli/wiki/images/README-sample.png" width="100%">

## Resumo
Esta é uma ferramenta para usar na Bluesky (bsky.social/bsky.app) via linha de comando shell sh, ambiente semelhante ao Unix.

O objetivo desta ferramenta é poder executá-la usando um ambiente de execução de shell script semelhante ao sh:Da Família Bourne Shell e algumas ferramentas dependentes.

Atualmente está em desenvolvimento e será enriquecido com funcionalidades no futuro.

## Como usar
Você pode instalar (Copiando arquivos, editando o script de login para definir a variável de ambiente PATH) rodando `install.sh` incluído no arquivo fornecido. Quando você roda o `install.sh`, o destino da instalação etc. será confirmado. Em outras palavras. Utilize sempre que possível o install.sh para obter o PATH configurado em seu .bashrc arquivo.

Se você instala como superusuário (sudo ou root user), ele será configurado para uso por todos os usuários. Se você instalá-lo como usuário normal, ele será configurado para que só possa ser usado pelo usuário que o instalou. 

Exemplo de execução:
```
# Instalando como superusuário
sudo ./install.sh
```
```
# Instalando como user normal/geral
./install.sh
```

Para obter mais detalhes, consulte [Documento de instalação](INSTALL_PT.md).

Existe um arquivo chamado `bsky` dentro do subdiretório `bin` no destino da instalação, e este é o comando de inicialização.

Inicie o comando **`bsky`** a partir do shell especificando o caminho, assim como qualquer comando comum ou script de shell.

A menos que configurado de outra forma, assume-se que os diretórios **`bin`** e **`lib`** dos arquivos fornecidos existem no mesmo diretório.

Além disso, as ferramentas estão listadas em [Ferramentas necessárias](#required-tools) e devem ser executáveis.

## Tutorial
### Login (Entrar)
Primeiro, (faça login) em Bluesky.

```bsky login --handle <handle> --password <password>```

Para `<handle>`, especifique o nome de usuário da conta Bluesky que você está usando. O sinal de arroba (@) no início do nome de usuário não é obrigatório. O login usando o endereço de e-mail não é possível no momento.

`<password>` especifica a senha correspondente ao identificador (nome do usuário).
Se você omitir `--handle` e/ou `--password`, um prompt na tela aparecerá permitindo que você insira o que omitiu.

### Exibição da linha do tempo
Quando você executa a linha de comando abaixo, a sua timeline com até 50 postagens serão exibidas.

```bsky timeline```

Uma postagem será exibida no seguinte formato.
```
[ViewIndex:<number>]
<Poster's user display name>  @<Poster's handle>  <Post date and time>
<Post content>
Reply:<Number of replies> Repost:<Number of reposts> Like:<Number of Likes>
```
IMPORTANTE: O número exibido no primeiro `ViewIndex` é usado para especificar a postagem de destino como parâmetro para comandos que gostam/curtir ou respondem a postagens.

### Post
Você pode postar executando a linha de comando abaixo.

```bsky post --text '<Postar o conteúdo do texto>'```

A imagem pode ser especificada usando um arquivo local e passando a opção `--image` . Apenas o URL da imagem será exibido na linha do tempo, etc...

### Reply
Você pode responder à postagem exibida executando a linha de comando abaixo.

```bsky reply --index <number> --text '<Texto de conteúdo da resposta>'```

Use o parâmetro `--index` e o valor da opção. Você pega este valor do número no **ViewIndex** da postagem exibida pelo comando da linha do tempo anteriormente como destino da sua resposta.

### Outras características
Esta ferramenta ainda está em desenvolvimento, mas vários outros recursos foram implementados.

O formato geral da linha de comando para esta ferramenta é o seguinte:

```bsky <opções> <comando> <parâmetros>```

Nos tutoriais até agora, não especificamos `<opções>`, mas especificamos o `<comando>` como `login`/`timeline`/`post` e alguns `<parâmetros>`.

Você pode exibir a ajuda(help) do `<commando>` executando a linha de comando abaixo.

```bsky help```

A ajuda para cada `<comando>` pode ser exibida com a linha de comando abaixo.

```bsky <comando> help```

Por exemplo, para obter ajuda para o comando `post`, execute-o da seguinte forma:

```bsky post help```

Consulte também a [Referência da linha de comando](https://github.com/rogertelles/wiki-bsky-sh-cli-pt/wiki/Command_Line_Reference_pt) no [Wiki](https://github.com/rogertelles/wiki-bsky-sh-cli-pt/wiki).

## Resumo do que você pode (e não pode) fazer no momento
- O que você pode fazer
  - Login/logout (criação/exclusão de informações da sessão (informações de conexão de login))
    - Ele suporta 2FA
  - Exibição da linha do tempo e feed personalizado (gerador de alimentação/feed)
  - Post
  - Responder um post/Repost/Quoted Repost/Like
  - Exibição de perfil de usuário especificado e exibição de feed do user escolhido.
- Coisas impossíveis
  - Exibir imagens (apenas exibir URL) *Por enquanto*
  - Ocultar alvos mudos e bloqueados
  - Execução de comandos e APIs que não necessitam de autenticação quando não estiver logado
  - Muitas outras funções

## Profile
Várias informações da sessão podem ser mantidas ao mesmo tempo. Em outras palavras, ao usar várias contas, você pode conectar-se a outras contas (login e outras operações) sem sair da conta atualmente conectada.

Para especificar a conexão, use a opção `--profile` ou `-P` no comando. Vide abaixo.

```bsky --profile <nome do perfil> <comando> <parâmetros>```

As informações da sessão são gerenciadas em unidades de `<nome de perfil>`, para que você possa alternar operações para várias contas alterando a especificação do perfil.

## Arquivos diferentes do grupo de arquivos fornecido
Além dos arquivos fornecidos para serem implementados, gere e use os arquivos a seguir. Se você não precisar mais desta ferramenta, poderá excluí-la.
- `$HOME/.bsky_sh_cli/` diretório
  - Quando você executa esta ferramenta, ela irá gerar este diretório e alguns arquivos nele. Arquivos como o arquivo de gerenciamento de informações de sessão e o arquivo de informações de depuração (quando a função de depuração está habilitada) são armazenados.
- `$HOME/.bsky_sh_cli_rc` arquivo.
  - Um arquivo que descreve as configurações para personalizar esta ferramenta. Não criado por padrão. O `.bsky_sh_cli_rc.sample` arquivo incluído nos arquivos fornecidos é uma amostra. Se você quiser personalizar esta ferramenta, renomeie este arquivo, implante-o em seu 
 diretório `$HOME` , e configure o que desejar.
- Crie um arquivo sob o diretório `/tmp/` 
  - Use o diretório /tmp/ (depende da configuração do sistema) como um diretório de criação de arquivo temporário para anexar arquivos de imagem, etc.

## Ferramentas necessárias
Esta aplicação usa as seguintes ferramentas, além de ferramentas gerais do tipo Unix usadas em scripts de shell.

Gostaríamos de agradecer a todos que fornecem e mantêm o ambiente e as ferramentas de execução.

- curl
- file (libmagic)
  - Somente ao usar imagens
- jq
- sed (GNU sed)

## Script de wrapper para a API
No diretório `lib/api/` com os arquivos fornecidos, existem arquivos com nomes começando com `app.`, `com.`, etc. Este é um script wrapper que chama APIs Bluesky e AT Protocol.

Ao executar esses arquivos, você pode chamar diretamente as APIs Bluesky e AT Protocol e obter a resposta da saída em sua tela padrão.

A permissão de execução não é dada por padrão, então comece com `sh <API node do arquivo>` ou dê permissão de execução ao arquivo.

As informações de conexão (informações de autenticação/informações de sessão) são salvas no mesmo arquivo de gerenciamento de sessão que o comando bsky e são automaticamente compartilhadas entre APIs.

Atualmente está em desenvolvimento e expandiremos a API compatível no futuro.

> [!NOTE]
> - O arquivo da API `com.atproto.server.createSession` salva o JWT retornado após a autenticação bem-sucedida no arquivo de gerenciamento de sessão, e a maioria das outras APIs recupera o JWT do arquivo de gerenciamento de sessão e o usa para autenticação. O arquivo de gerenciamento de sessão é `$HOME/.bsky_sh_cli/_bsky_sh_cli_session` por padrão, e `$HOME/.bsky_sh_cli/<nome do perfil>_session` quando um perfil é especificado.
> - A sessão não será atualizada automaticamente. Se a saída do resultado da execução da API for um `ExpiredToken` error, atualize a sessão usando o seguinte método.
>   - Especifique o valor de `SESSION_REFRESH_JWT` no arquivo de gerenciamento de sessão como parâmetro do arquivo API `com.atproto.server.refreshSession` e execute.
>   - Execute qualquer comando bsky
> - Não há nenhum parâmetro de arquivo API que especifique o perfil. Especifique-o usando a variável shell `BSKYSHCLI_PROFILE` durante a execução.
>    - ```BSKYSHCLI_PROFILE=<nome do profile> sh <nome da API>```

## Isenção de responsabilidade
> [!WARNING]
> O autor não pode ser responsabilizado por quaisquer danos ou problemas ocorridos como resultado do uso.

## License
Este software é lançado sob a licença do MIT. Consulte [LICENSE](https://github.com/bills-appworks/bsky-sh-cli/blob/main/LICENSE).
