# Sobre a instalação

## Visão geral
Você pode instalar esta ferramenta em seu ambiente executando o instalador simples: `install.sh` incluído no arquivo fornecido.

O seguinte descreve o que fazer. Se não atender às suas necessidades, consulte [Instalação manual](#manual-installation).

Se necessário, você será solicitado a confirmar a execução ou entrada durante a instalação (a confirmação ou entrada pode não ser necessária dependendo da [opção de comando install.sh](#installsh-command-options)).

Se você criar ou modificar (adicionar) um script de login que defina a variável de ambiente `PATH` durante o processo de instalação, a variável de ambiente `PATH` não será definida imediatamente após a conclusão da instalação. Para executar o comando `bsky` sem especificar um caminho, faça login no shell novamente.

## O que `install.sh` faz

1. Verifique a existência de alguns arquivos nos subdiretórios **`bin`** e **`lib`**. <br> 
   Presume-se que a estrutura de diretórios e arquivos seja a mesma fornecida.

2. Verifique a existência dos comandos necessários ao executar esta ferramenta. <br>
   Caso não exista, instale as ferramentas necessárias com antecedência.<br> 
   Os seguintes comandos são verificados (sujeitos a alterações dependendo da versão):
   - Obrigatória
     - `curl`
     - `jq`
     - `sed` : Requer GNU sed. Verifique se há erros ao especificar a opção `-z`.
   - Recomendação
     - `file` (libmagic): Se não existir, exiba um aviso de que a postagem de imagens e os cartões de link não podem ser usados ​​e continue a instalação.
3. Copie os subdiretórios `bin` e `lib` e os arquivos abaixo deles para o diretório de instalação especificado.
   - O diretório de instalação de destino da cópia é especificado em [Opções de inicialização](#installsh-command-options) ou, se não for especificado, sugere-se o seguinte: Se a proposta não for o que você deseja, você pode alterá-la.
     - O usuário de execução da instalação é um superusuário (quando executado com sudo ou root):
       - `/opt/bsky_sh_cli`
     - Se o usuário de execução da instalação for um usuário geral:
       - `$HOME/.local/bsky_sh_cli`
4. Verifique o status de configuração da variável de ambiente `PATH` no subdiretório `bin` no diretório de instalação e, se não estiver definido, sugeriremos criar ou modificar (adicionar) um script de login. Se a proposta não for o que você deseja, você pode alterá-la.
   - O usuário de execução da instalação é um superusuário (quando executado com sudo ou root):
     - `/etc/profile.d/bsky_sh_cli.sh`
   - Se o usuário na execução da instalação for um usuário geral/normal:
     - Arquivos encontrados verificando o seguinte sequencialmente
       - Se o shell de execução for `/bin/bash`:
         1. `$HOME/.bashrc`
         2. `$HOME/.bash_profile`
         3. `$HOME/.bash_login`
       - Se o shell de execução for diferente de `/bin/bash` ou o arquivo não for encontrado acima:
         - `$HOME/.profile`
   - Adicione a seguinte linha (crie o arquivo se ele não existir):
     ````
     PATH=$PATH:<diretório de instalação especificado>/bin
     export PATH
     ````
5. Sugere a instalação de um arquivo Run Commands que fornece configurações de personalização para esta ferramenta. Você pode pular se não precisar.
   - O local de instalação do arquivo Run Commands é o seguinte.
     - `$HOME/.bsky_sh_cli_rc`
   - Se já existir um arquivo com o mesmo nome, você será solicitado a confirmar se deseja ignorá-lo. Observe que se você substituir sem pular, as configurações existentes serão apagadas.
     - Se você quiser manter as configurações existentes e verificar o arquivo de configurações na nova versão, consulte o arquivo fornecido `.bsky_sh_cli_rc.sample` sem substituí-lo.
6. O conteúdo especificado acima será exibido em uma lista e será solicitada a confirmação da execução. Se não houver problema com o conteúdo, continue.
7. Executa o processamento especificado.

## `Opções de comando do install.sh`
Você pode alterar o comportamento especificando as seguintes opções ao executar `install.sh`.
- `--install-dir <caminho do diretório>`
  - Especifique o caminho especificado por `<caminho do diretório>` como o diretório de destino da instalação.
- `--config-path-file <login script file path>`
  - Especifique o caminho do arquivo de script de login para configurar o processamento em relação à variável de ambiente `PATH`.
- `--skip-config-path`
  - Ignora o processo de configuração do script de login em relação à variável de ambiente `PATH`.
  - A especificação da opção `--config-path-file` é ignorada.
- `--skip-rcfile-copy`
  - Ignora o processo de instalação do arquivo Run Commands.
- `--config-langs '<código de idioma>[,...]'`
  - Especifique o código de idioma padrão a ser definido ao postar (por exemplo, 'en' para inglês, 'ja' para japonês, 'pt' para português).
  - Multiple languages can be specified separated by commas (e.g. en,ja).
  - Even if you do not set it here, you can specify it individually in the options when posting. The setting here will be the default language code if you do not specify it individually in the options when posting.
  - It will be ignored if the `--skip-config-path` option is specified or if the installation of the Run Commands file is skipped during the confirmation during installation.
- `--skip-confirm`
  - Skip various confirmations. Confirmations that are skipped and operations when skipped are as follows.
    - Confirm overwriting if a directory with the same name as the specified installation directory exists:
      - This will be an overwriting operation.
    - Confirm execution of login script creation or modification process regarding environment variable `PATH`:
      - If the subdirectory `bin` of the installation directory is already set in the environment variable `PATH`:
        - Processing will not be executed.
      - If the subdirectory `bin` of the installation directory is not set in the environment variable `PATH`:
        - When specifying the `--skip-config-path` option:
          - Processing will not be executed.
        - When `--skip-config-path` option is not specified:
          - This is an action that executes a process.
          - The target login script file is as follows.
            - When specifying the `--config-path-file` option:
              - This will be the file path specified in the `--config-path-file` option.
            - When `--config-path-file` option is not specified:
              - This will be the file suggested by the installer. For suggested files, see [What `install.sh` does](#what-installsh-does).
    - Install Run Commands file (`$HOME/.bsky_sh_cli_rc`):
      - When specifying the `--skip-rcfile-copy` option:
        - Processing will not be executed.
      - When the `--skip-rcfile-copy` option is not specified:
        - If the Run Commands file already exists, the process will not be executed. The Run Commands file will be installed if it does not exist.
    - Setting the post default language code:
      - When specifying the `--config-langs` option:
        - The configuration is executed (changes the Run Commands file) with the value specified in the `--config-langs` option (only if the Run Commands file is installed).
      - When `--config-langs` option is not specified:
        - Processing will not be executed.

## Manual installation
If this installer does not cover your preferred installation method (or you do not trust it), you can install by manually locating directories and files.

Please copy the following directories and files included in the provided files to the corresponding location.

- `bin` directory and `lib` directory
  - -> Directly under the same arbitrary directory
  - Currently, the two directories must exist under the same directory. A method of specifying the `lib` directory path with an environment variable has been implemented, but its operation has not been confirmed.
- `.bsky_sh_cli_rc.sample` file
  - -> Directly under $HOME (user home directory) as file name `.bsky_sh_cli_rc` with the extension `.sample` removed.
  - In the initial state, it is only a comment without changing any settings, so please edit it as appropriate (there is no documentation on how to set it up at the moment).
    - For post default language code settings, add the following line (or uncomment the existing commented out line and set the value).
       `BSKYSHCLI_POST_DEFAULT_LANGUAGES=<language code>[,...]`
      - For information on how to write `<language code>`, see [`install.sh` command options](#installsh-command-options), see the description of the `--config-langs` option.

To run the `bsky` command without specifying a path, edit the login script according to your environment and add the full path of the `bin` directory to the environment variable `PATH`.
