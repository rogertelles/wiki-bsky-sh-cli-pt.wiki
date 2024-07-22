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
In addition to the provided files to be deployed, generate and use the following files. If you no longer need this tool, you can delete it.
- `$HOME/.bsky_sh_cli/` directory
  - When you run this tool, it will generate this directory and some files under it. Files such as the session information management file and debug information file (when the debug function is enabled) are stored.
- `$HOME/.bsky_sh_cli_rc` file
  - A file that describes settings to customize this tool. Not created by default. The `.bsky_sh_cli_rc.sample` file included in the provided files is a sample. If you want to customize this tool, rename this file, deploy it to your `$HOME` directory, and configure it.
- Create a file under the `/tmp/` directory
  - Use the /tmp/ directory (depend on system configuration) as a temporary file creation directory for attaching image files, etc.

## Required tools
This tool uses the following tools in addition to general Unix-like tools used in shell scripts.

We would like to thank everyone who provides and maintains the execution environment and tools.

- curl
- file (libmagic)
  - Only when using images
- jq
- sed (GNU sed)

## API wrapper script
In the `lib/api/` directory of the provided files, there are files with names starting with `app.`, `com.`, etc. This is a wrapper script that calls Bluesky and AT Protocol APIs.

By running these files, you can directly call Bluesky and AT Protocol APIs and get the response as standard output.

Execution permission is not given by default, so start it with `sh <API file name>` or give execution permission to the file.

Connection information (authentication information/session information) is saved in the same session management file as the bsky command and is automatically shared between APIs.

It is currently under development, and we will expand the compatible API in the future.

> [!NOTE]
> - The API file `com.atproto.server.createSession` saves the JWT returned after successful authentication in the session management file, and most other APIs retrieve the JWT from the session management file and use it for authentication. The session management file is `$HOME/.bsky_sh_cli/_bsky_sh_cli_session` by default, and `$HOME/.bsky_sh_cli/<profile name>_session` when a profile is specified.
> - Session will not be updated automatically. If the API execution result output is an `ExpiredToken` error, please update the session using the following method.
>   - Specify the value of `SESSION_REFRESH_JWT` in the session management file as a parameter of the API file `com.atproto.server.refreshSession` and execute.
>   - Execute any bsky command
> - There is no API file parameter that specifies the profile. Please specify it using the shell variable `BSKYSHCLI_PROFILE` during execution.
>    - ```BSKYSHCLI_PROFILE=<profile name> sh <API file name>```

## Disclaimer
> [!WARNING]
> The author cannot be held responsible for any damages or troubles incurred as a result of use.

## License
This software is released under the MIT license. Please refer to [LICENSE](https://github.com/bills-appworks/bsky-sh-cli/blob/main/LICENSE).
