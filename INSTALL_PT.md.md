# Sobre a instalação

## Visão geral
Você pode instalar esta ferramenta em seu ambiente executando o instalador simples: `install.sh` incluído no arquivo fornecido.

O seguinte descreve o que fazer. Se não atender às suas necessidades, consulte [Instalação manual](.md#manual-installation).[[Instalação manual|#manual-installation]]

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

#installsh-command-options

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
  - Vários idiomas podem ser especificados separados por vírgulas (e.g. en,ja, pt).
  - Mesmo que você não defina aqui, você pode especificá-lo individualmente nas opções ao postar. A configuração aqui será o código de idioma padrão se você não especificá-lo individualmente nas opções ao postar.
  - Será ignorado se a opção `--skip-config-path` for especificada ou se a instalação do arquivo Run Commands for ignorada durante a confirmação durante a instalação.
- `--skip-confirm`
  - Ignore várias confirmações. As confirmações que são ignoradas e as operações quando ignoradas são as seguintes.
    - Confirme a substituição se existir um diretório com o mesmo nome do diretório de instalação especificado:
      - Esta será uma operação de substituição.
    - Confirme a execução do processo de criação ou modificação do script de login em relação à variável de ambiente `PATH`:
      - Se o subdiretório `bin` do diretório de instalação já estiver definido na variável de ambiente `PATH`:
        - O processamento não será executado.
      - Se o subdiretório `bin` do diretório de instalação não estiver definido na variável de ambiente `PATH`:
        - Ao especificar a opção `--skip-config-path`:
          - O processamento não será executado.
        - Quando a opção `--skip-config-path` não é especificada:
          - Esta é uma ação que executa um processo.
          - O arquivo de script de login de destino é o seguinte.
            - Ao especificar a opção `--config-path-file`:
              - Este será o caminho do arquivo especificado na opção `--config-path-file`.
            - Quando a opção `--config-path-file` não é especificada:
              - Este será o arquivo sugerido pelo instalador. Para arquivos sugeridos, consulte [O que `install.sh` faz](#what-installsh-does).
- - Instale o arquivo Executar Comandos (`$HOME/.bsky_sh_cli_rc`):
      - Ao especificar a opção `--skip-rcfile-copy`:
        - O processamento não será executado.
      - Quando a opção `--skip-rcfile-copy` não é especificada:
        - Se o arquivo Executar Comandos já existir, o processo não será executado. O arquivo Run Commands será instalado se não existir.
    - Configurando o código de idioma pós-padrão:
      - Ao especificar a opção `--config-langs`:
        - A configuração é executada (altera o arquivo Run Commands) com o valor especificado na opção `--config-langs` (somente se o arquivo Run Commands estiver instalado).
      - Quando a opção `--config-langs` não é especificada:
        - O processamento não será executado.

.md#manual-installation

## Instalação manual
Se este instalador não cobrir seu método de instalação preferido (ou você não confiar nele), você poderá instalar localizando manualmente diretórios e arquivos.

Copie os seguintes diretórios e arquivos incluídos nos arquivos fornecidos para o local correspondente.

- Diretório `bin` e diretório `lib`
  - -> Diretamente no mesmo diretório arbitrário
  - Atualmente, os dois diretórios devem existir no mesmo diretório. Um método para especificar o caminho do diretório `lib` com uma variável de ambiente foi implementado, mas sua operação não foi confirmada.
- arquivo `.bsky_sh_cli_rc.sample` 
  - -> Diretamente em $HOME (diretório inicial do usuário) como nome de arquivo `.bsky_sh_cli_rc` com a extensão `.sample` removida.
  - No estado inicial,é apenas um comentário sem alterar nenhuma configuração, portanto edite-o conforme apropriado (não há documentação sobre como configurá-lo no momento).
    - Para configurações de código de idioma pós-padrão, adicione a seguinte linha (ou remova o comentário da linha comentada existente e defina o valor).
       `BSKYSHCLI_POST_DEFAULT_LANGUAGES=<código de idioma>[,...]`
      - Para obter informações sobre como escrever `<código de idioma>`, consulte [opções de comando `install.sh`](#installsh-command-options), consulte a descrição da opção `--config-langs`.

Para executar o comando `bsky` sem especificar um caminho, edite o script de login de acordo com seu ambiente e adicione o caminho completo do diretório `bin` à variável de ambiente `PATH`.
