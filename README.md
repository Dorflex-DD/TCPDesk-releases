<h1 align="center">TCPDesk</h1>

<p align="center">
  <img src="https://img.shields.io/badge/vers%C3%A3o-v3.1.121-0B5CAD" alt="Versão 3.1.121">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(64%20bits)-0078D4" alt="Windows 10 e 11, 64 bits">
  <img src="https://img.shields.io/badge/visuais-Moderno%20%7C%20Windows%207%20%7C%20Cl%C3%A1ssico-2EA44F" alt="3 visuais">
  <img src="https://img.shields.io/badge/idiomas-PT%20%7C%20EN-6A737D" alt="Português e inglês">
</p>

<p align="center">
  <b>Gerencie sessões SSH, Telnet, serial e RDP no Windows. Instale as ferramentas de execução e transferência em lote quando precisar.</b>
</p>

<p align="center">
  <a href="https://github.com/Dorflex-DD/TCPDesk-releases/releases/download/v3.1.121/TCPDesk_v3.1.121_executavel_sem-runtime.zip"><b>⬇️ Baixar a v3.1.121 (.zip)</b></a> ·
  <a href="#como-atualizar">Como atualizar</a> ·
  <a href="#novidades-da-v31121">Novidades</a> ·
  <a href="#o-que-o-tcpdesk-faz">Funcionalidades</a> ·
  <a href="#uso-por-assistente-mcp">Uso por assistente</a> ·
  <a href="#galeria">Galeria</a> ·
  <a href="#baixar-e-instalar">Baixar e instalar</a> ·
  <a href="#english">English</a>
</p>

---

<p align="center">
  <img src="imagens/01-moderno-escuro.png" alt="TCPDesk — visual Moderno escuro" width="100%">
</p>

## O que o TCPDesk faz

| | |
|---|---|
| 🖥️ **Terminais em abas** | SSH, Telnet, porta serial e RDP em abas, lado a lado ou em janela separada; localizar na saída e log de cada sessão. |
| 🚀 **Execução em massa** | Envie comandos comuns ou específicos para cada equipamento e confira a saída e os erros por IP. |
| 📁 **Arquivos em lote** | Enviar e baixar arquivos para vários equipamentos de uma vez, com a situação de cada linha. |
| 🌐 **Túneis e Socks** | Configure Socks e proxy por pasta ou equipamento. Para criar túneis, instale o serviço **Túneis SSH**. |
| 🛠️ **Serviços e ferramentas** | Escolha entre 21 ferramentas e 18 serviços em **Configurações › Geral › Serviços e ferramentas**. Passe o mouse sobre o nome ou o ícone para ver o que cada módulo faz. |
| 🔑 **Cofres e credenciais** | Cofres e pastas por cliente, rede ou local; credenciais, Socks e OTP compartilhados por pasta, com a proteção do Windows. |
| 🎨 **3 visuais** | Moderno (claro ou escuro), Windows 7 e Windows 7 Clássico, com troca na hora em Configurações › Aparência. |
| 💾 **Backup** | Em **Configurações › Backup**, ative a cópia automática na primeira abertura do dia e escolha quantas manter. O padrão é cinco. |
| 🔌 **Uso por assistente (MCP)** | Um assistente com suporte a MCP, no mesmo computador, usa o TCPDesk sem abrir janela. Você escolhe o que ele pode em cada cofre, e o que altera pede confirmação. |

## Novidades da v3.1.121

- **Uso por assistente (MCP).** Em inglês, as respostas, os pedidos de confirmação e as explicações das ferramentas saem em inglês. Os nomes das ferramentas não mudam.
- **Arquivos e registros.** Em inglês, o JSON exportado da execução, os registros novos e os nomes dos arquivos novos também saem em inglês. Quem lê esse JSON com um script próprio precisa ajustar os nomes dos campos.
- **Servidores e erros.** Em inglês, as respostas dos servidores FTP, SFTP, SCP, HTTP e TFTP, os avisos do Console pela rede e as mensagens de erro do Windows saem em inglês.
- **Nomes do cadastro.** Em inglês, os nomes que você deu a equipamentos, pastas, cofres, macros e credenciais ficam como você escreveu. Antes, um equipamento "Servidor" podia aparecer como "Server", até nos Modelos de comando e no arquivo exportado. O Comparar abre sempre a sessão escolhida.

## Novidades da v3.1.120

- **Execução em massa.** Em inglês, os avisos de falha, de tempo esgotado e de nova tentativa saem em inglês na tela, no Copiar, no TXT, no ZIP e no log. O Repetir falhas continua funcionando igual.
- **Arquivos e cópias.** Em inglês, o que o programa escreve no Histórico, na comparação, no Monitor de IPs, no SNMP, na Coleta e na importação de sessões também sai em inglês, no Copiar, no CSV e no HTML.
- **Telas e avisos.** Em inglês, mais de 200 textos que faltavam foram traduzidos, como a pergunta ao fechar, as caixas de abrir e salvar, o ícone perto do relógio e as mensagens de erro.

## Novidades da v3.1.119

- **Ficha do equipamento.** Em inglês, a ficha de cada equipamento na Coleta SNMP/API sai toda em inglês, na tela, no Copiar e no TXT. O CSV, o JSON e os dados lidos do equipamento não mudam.
- **Logs e saídas salvas.** Em inglês, o que o programa escreve nos arquivos de log (execução, terminal e navegador), no resumo do dia e no começo das saídas salvas em TXT e ZIP sai em inglês. O histórico continua abrindo os logs gravados em português.
- **Erros do Windows.** Em inglês, mais 40 mensagens de erro do Windows aparecem traduzidas.

## Novidades da v3.1.118

- **Execução em massa.** Com o programa em inglês, o título Connection da tabela do Resultado aparece inteiro.
- **Execução em massa.** Com a janela pequena, Exportar não some mais ao lado de Copiar erros. Quando falta espaço, as ações do Resultado passam para a linha de baixo.
- **Comparar logs.** A última linha à vista de cada lado aparece inteira em qualquer tamanho de janela.

## Novidades da v3.1.117

- **Inglês.** Os erros do Inventário, os motivos em Últimas nas telas de servidor e os avisos que o programa põe no fim da saída do equipamento agora aparecem em inglês.
- **Inglês.** O Console pela rede tem um nome só, Network Console, no menu, nas janelas e nas dicas.
- **Execução em massa.** Uma falha ao resolver o nome do equipamento não aparece mais como Tempo esgotado.

## Novidades da v3.1.116

- **Configurações.** Fazer backup volta a criar o arquivo, e Restaurar volta a funcionar com backup protegido por senha. Antes, Fazer backup nesta tela falhava. Confira se os backups feitos por ali existem.
- **Arrumar este cofre.** Se o cadastro mudar com a janela aberta, nada é aplicado e o programa avisa para abrir de novo.
- **Arquivar logs.** A tela fica travada enquanto compacta, para não compactar duas vezes.
- **OTP.** No cadastro, o código e os segundos andam sozinhos.
- **Servidor HTTP e Teste HTTP.** Pasta publicada vazia ou inválida e Content-Type inválido mostram o que corrigir.
- **Janelas pequenas e escala em 125% ou 150%.** Listas, botões e textos aparecem inteiros em Propriedades, Novo cofre, Calculadora de IP, Procurar na rede, Repetidor, Comparar logs, Modelos de comando, Macros e nos servidores.
- **Chave SSH alterada.** A janela abre com as duas chaves inteiras também em escala maior.
- **Servidores e backup automático.** As opções de ligar e desligar usam a mesma chave das outras telas.
- **Inglês.** Textos, avisos e resultados que ainda apareciam em português foram traduzidos.

## Novidades da v3.1.115

- **Execuções.** O botão Limpar histórico volta a aparecer, ao lado de Abrir resultado, e o Fechar cabe inteiro na janela pequena.
- **Execução em massa.** O resumo ao lado de Opções ocupa no máximo duas linhas. Passe o mouse para ver tudo.
- **Execução em massa.** Na saída por equipamento, passe o mouse em um endereço cortado para ver o endereço inteiro.
- **Terminal.** Com dois terminais lado a lado e a escala em 125% ou 150%, o campo Localizar aparece inteiro, sem encostar na borda de baixo.
- **Configurações.** Em aba, na janela pequena, os botões e os campos não são mais cortados à direita. Em 150%, Voltar à versão anterior e Restaurar configurações mostram o texto inteiro.
- **Janela principal.** Os ícones pequenos da faixa mudam de tamanho junto com a escala, sem precisar abrir o programa de novo.
- **Túneis SSH.** Com a lista vazia e a janela pequena, a tabela rola para o lado até a última coluna.
- **Servidores Socks e Proxy.** Na janela pequena, o aviso comprido do rodapé termina em reticências, e o texto inteiro aparece ao passar o mouse.

## Novidades da v3.1.114

- **Uso por assistente (MCP).** Um assistente com suporte a MCP, neste computador, usa o TCPDesk sem abrir janela, mesmo com ele fechado. Cadastra e consulta equipamentos, executa comandos, transfere arquivos e usa as ferramentas de rede e alguns serviços.
- **Como ligar.** Se o TCPDesk já foi aberto ou já tem cadastro, a opção vem desligada. Ligue em **Configurações › Serviços e ferramentas › Ferramentas**, copie a configuração para o assistente e escolha o que ele pode em cada cofre.
- **Senhas e confirmação.** As senhas salvas no TCPDesk nunca vão na conversa; notas, macros, comandos e respostas dos equipamentos podem conter senhas. O que altera ou exclui pede confirmação, e o que o assistente faz fica registrado em um log. Desligar vale na hora, até no meio de uma tarefa.
- **Só pela tela.** RDP, VNC, navegador, serial, WebDAV, S3, código OTP, restaurar backup e alguns servidores continuam só pela tela. É a primeira versão deste recurso: comece por consultas e confira o resultado.
- **Telas.** Todas as que abrem em aba, menos o terminal, começam no mesmo ponto, à mesma distância da borda e das abas. Na janela pequena, os botões ficam ao alcance.
- **Conexões.** Ligar ao mesmo tempo, pela primeira vez, dois serviços que usam o certificado ou a chave SSH do TCPDesk não falha mais.
- **Terminal.** Localizar na saída destaca também o endereço, e a dica do link mostra o endereço antes do nome. Com dois terminais lado a lado, o protocolo volta a aparecer na barra.
- **Janela principal.** Os menus Cores e Zoom não passam da borda com a escala em 150%, e o botão Inspetor e a seta da lista de abas aparecem inteiros. A lista reabre logo depois de fechar.
- **Configurações.** A página Copiar e colar não trava mais o programa no estilo Windows 7 com a escala em 150%, e Cancelar desfaz as mudanças também na primeira vez.
- **Aparência.** As tabelas não têm mais linhas alternadas, a árvore vazia mostra o que fazer e, na versão em inglês, textos que ainda apareciam em português foram traduzidos.
- **Memória.** As janelas de credencial, OTP e Socks são liberadas depois de fechadas.
- **Certificados.** **Ver detalhes** e **Converter certificado** agora abrem arquivos .p7b. Se o arquivo tiver mais de um certificado, **Ver detalhes** mostra todos.

## Novidades da v3.1.113

- **Abas.** As duas fileiras se encostam, sem o espaço branco entre elas, em Terminais, Serviços e Ferramentas. Sobra mais altura para o conteúdo.
- **Desfazer importação.** Quando duas cópias de segurança têm a mesma data, volta para a última criada.

## Novidades da v3.1.112

- **Execução em massa.** A rolagem de Equipamentos, Comandos por equipamento e Resultado ficou leve, mesmo com muitos equipamentos. No Resultado, o botão direito no equipamento copia a saída dele ou só os erros dele.
- **Parar.** Na Execução em massa e nos lotes, o botão responde na hora, sem segurar a tela.
- **Certificados.** Em FTPS, WebDAVS e S3, quando o certificado do servidor é desconhecido ou mudou, o TCPDesk mostra a impressão digital e pergunta antes de conectar. Vale em Arquivos, Enviar em lote e Baixar em lote.
- **Janelas estreitas.** Em Novo Socks, Nova credencial e Novo OTP, os botões descem para a linha de baixo e aparecem inteiros.

## Novidades da v3.1.111

- **Novo equipamento.** O link Nova pasta, junto do campo Pasta, cria a pasta ali mesmo e já a deixa escolhida. O cadastro não confere mais o que foi digitado nem mostra erros. O Nome vem antes do endereço.
- **Cadastro e importação.** A porta escrita junto do endereço vai para o campo Porta. O mesmo IP com portas diferentes entra como equipamentos separados, cada um com a sua senha. Listas com pasta, IP e nome entram com cada dado no lugar certo.
- **Abas.** As duas fileiras ficam separadas por uma linha fina e um respiro. Os cantos e o fio da aba escolhida aparecem inteiros.
- **Faixa.** A casinha do Painel ficou maior e no centro do quadro.
- **Terminais.** O menu do botão direito na lista de terminais da barra lateral tem o mesmo tamanho da lista.
- **Diagnóstico.** A tela Diagnóstico saiu do menu Ferramentas e do programa. O Histórico de logs continua no menu Ferramentas do terminal.

## Novidades da v3.1.110

- **Execução em massa.** A tela não trava nem treme mais com a escala do Windows em 125%, 150% ou 175%. O defeito entrou na v3.1.105. No campo Comandos, girar a roda rápido não perde mais giros.
- **Abas.** As abas voltam a ter o efeito de uma por cima da outra, como em um fichário. A aba escolhida fica na frente, com sombra sobre as vizinhas, e as de trás ficam em cinza.
- **Onde vale.** Na fileira de cima, nos terminais, nas telas abertas e na Calculadora de IP, nos temas claro e escuro e no estilo Windows 7. O nome e o × continuam livres.
- **Painel.** O botão com a casinha fica sempre no começo de todas as abas da faixa, no mesmo lugar. Ícones, nomes e margens da faixa e das abas ficam alinhados.
- **Lote.** Enviar e Baixar em lote seguem o visual da Execução em massa: listas em destaque sobre o fundo cinza, ícones nos títulos e nos filtros e tudo começando na mesma borda.
- **Repetidor.** Em Ferramentas, abre na frente do terminal e deixa escolher um equipamento SSH aberto ou abrir um do cofre. O Iniciar só liga com a conexão pronta.
- **Terminais.** Ao fechar o Repetidor e as outras ferramentas abertas pelo terminal, a aba Terminais continua escolhida.

## Novidades da v3.1.109

- **Enviar em lote.** O SCP só marca o arquivo como gravado depois de conferir. No automático, uma senha recusada não é tentada de novo em outro protocolo, e um arquivo que já existe só é sobrescrito com a opção **Sobrescrever**.
- **Baixar em lote.** Repetir uma baixa interrompida continua o mesmo arquivo parcial.
- **Execução em massa.** **Repetir falhas** envia os comandos de cada equipamento. **Executar somente este equipamento** avisa quando ele não tem comandos.
- **Terminais.** **Esc** cancela a conexão na janela Terminal. A sessão Telnet encerrada pelo equipamento aparece como desconectada. Acoplar uma aba traz de volta a janela que estava perto do relógio.
- **Backup.** Depois de formatar o Windows, a restauração pede a senha do backup para recuperar as credenciais. A exportação sem senhas também retira as senhas dos servidores locais.
- **Importação.** Os Socks importados mantêm a credencial e o salto corretos.
- **Servidores.** O Servidor SSH escuta no endereço escolhido, e o FTP não deixa renomear com as alterações desligadas. O Console pela rede só aceita certificado próprio com código de acesso confirmado.
- **Módulos.** O **Alerta de alterações** funciona instalado sozinho e ignora as marcas de paginação. **Atualizar todos** continua nos outros módulos quando um falha e usa o proxy do Windows. **Abrir arquivos** avisa quando o módulo não está instalado.

## Novidades da v3.1.108

- **Atualização automática.** A opção vem ligada para **Serviços** e **Ferramentas**. Se você já alterou essa preferência em uma das abas, o TCPDesk mantém sua escolha.
- **Seus módulos.** Ao abrir, o TCPDesk busca atualizações para os módulos instalados e tenta recuperar os que você já tinha escolhido. A atualização automática respeita a preferência de cada aba. Os outros módulos continuam opcionais.
- **Atualizar todos.** O botão permanece habilitado durante a verificação. Se você clicar enquanto o TCPDesk consulta os pacotes, a atualização começa assim que a consulta terminar. Vários cliques fazem um único pedido.

## Novidades da v3.1.107

- **39 módulos opcionais.** Cada módulo tem seu próprio pacote. Os terminais e o cofre de equipamentos, credenciais, notas, macros, códigos OTP e perfis de proxy continuam disponíveis no portátil.
- **Arquivos.** **Abrir arquivos**, **Enviar em lote** e **Baixar em lote** são módulos independentes. Depois da instalação, os atalhos aparecem em **Ferramentas**. O antigo **Envio simultâneo** agora se chama **Enviar em lote**.
- **Menus e favoritos.** Ao desinstalar um módulo, seus atalhos saem da faixa, dos menus de botão direito e dos favoritos. Ao reinstalá-lo, os favoritos voltam na ordem salva. O Validador de comandos foi removido.
- **Certificados.** A ferramenta é opcional. As conexões continuam verificando certificados TLS sem ela. Em conexões HTTPS, **Teste HTTP** e **Coleta SNMP/API** exigem um certificado confiável.
- **Webhook.** A dica agora explica o que o serviço envia quando a Execução em massa registra erros. Quando está ativo, o serviço envia ao destino HTTPS configurado as contagens de equipamentos, falhas e comandos rejeitados.

## Novidades da v3.1.106

- Fixe ferramentas e serviços nos Favoritos de Início pelo botão direito. Ao voltar para Ferramentas, o menu superior mantém a seleção.
- Em Serviços e ferramentas, Envio simultâneo abre o envio em lote. Marque os equipamentos e use Adicionar arquivos pelo botão direito. Iniciar continua enviando para todos os destinos da rodada.
- Envio e download em lote ganharam mais espaço para as listas, com as mesmas letras e botões.
- Os botões do Console, FTP e SFTP e os campos de queda e retorno do Monitor de IPs acompanham a altura dos campos vizinhos.

## Novidades da v3.1.105

- No menu do terminal, as Ferramentas usadas com o equipamento à vista abrem em janela, sem cobrir a tela inteira: Repetir comando, Monitorar, Diagnóstico, Cliente SNMP, Teste HTTP, Conferir certificado, Histórico de logs e Resumo do equipamento. O botão Acoplar transforma a janela em aba.
- No resultado da Execução em massa, o duplo clique na linha abre o terminal do equipamento e o Enter expande a saída.
- Em Copiar erros, o relatório Agrupados não junta mais comandos diferentes que aparecem ocultos.
- Terminais fechados liberam a memória que usavam.
- Ao colar várias linhas no terminal, o TCPDesk aguarda o prompt após ping e traceroute antes de enviar o comando seguinte.
- Os servidores com senha exigem uma credencial própria. A senha salva deve ser legível. Novas configurações usam o endereço local. Servidores Socks4 e Socks4a aceitam apenas conexões locais.
- Na Execução em massa, as listas e o editor rolam separadamente. Endereço fica visível ao rolar para o lado e os indicadores ficam mais juntos.
- Ao copiar a configuração para a inicialização, a pergunta de gravação (y/n) do Dell aceita a resposta explícita na linha seguinte. Sem resposta, a execução informa a confirmação pendente.

## Novidades da v3.1.104

- Na Execução em massa, Copiar erros oferece Agrupados e Detalhados. Agrupados reúne respostas iguais ao mesmo comando e mostra quantos equipamentos foram afetados.
- Os dois formatos mostram cada comando recusado com o endereço, o nome disponível e a linha do Global quando identificada. Os IPs seguem a ordem numérica também na dica de erros.
- Corrigido o ícone de Organizar por nome no menu da árvore de sessões.

## Novidades da v3.1.103

- Na Execução em massa, comando recusado pelo equipamento aparece como "com erro", com o comando no Motivo, e entra na contagem de falhas. Antes a linha ficava como ok.
- A Execução em massa percebe na hora quando o equipamento encerra a conexão. Uma sequência que termina em exit não espera mais o tempo limite, e uma queda antes do primeiro comando aparece como falha.
- Por Telnet, usuário e senha são enviados quando o equipamento pede. Login lento não perde mais a senha.
- Uma falha inesperada em um equipamento não interrompe os outros da rodada.
- O Alerta de alterações identifica o comando de consulta aceito pelo equipamento, mostra o motivo quando a coleta falha e registra a primeira coleta como Referência criada.
- No Alerta de alterações, a caixa do cabeçalho seleciona todos os equipamentos e a tabela ocupa a largura da janela. O aviso da chave SSH não conta mais como alteração.

## Novidades da v3.1.102

- Envio e download em lote mostram o volume dos arquivos antes de iniciar. Durante a transferência, a velocidade total e o tempo restante aparecem juntos, sem preencher campos.
- O tempo estimado considera os arquivos na fila e o destino mais lento. A velocidade individual continua na linha de cada equipamento.
- Em Serviços, o Alerta de alterações consulta equipamentos SSH selecionados com show running-config. Compare alterações, copie as diferenças e reconheça mudanças no histórico protegido.

## Novidades da v3.1.101

- A seta que lista as abas abertas fica centralizada e aparece inteira. No painel, o nome acompanha a estrela de favorito.
- Em Terminal, o rótulo Palavras em destaque acompanha o texto do campo. Na edição em lote, os links Voltar a herdar começam na mesma coluna.
- O Repetidor alinha os títulos e os painéis de sessões e leituras. Diagnóstico e Procurar na rede alinham os campos aos respectivos textos, sem ampliar as janelas.

## Novidades da v3.1.100

- Enviar e Baixar em lote mostram a velocidade de cada equipamento e a soma das transferências em andamento. Ao terminar, confira a média. Passe o mouse sobre a taxa para ver o valor em bits por segundo.
- No envio, passe o mouse sobre Individuais para conferir os arquivos deste equipamento e os arquivos comuns. Cada nome ocupa uma linha.
- Para aplicar o mesmo caminho a todos os equipamentos, digite o caminho geral e pressione Enter. Isso também atualiza as linhas editadas e as que estão fora do filtro.
- Na Execução em massa, o campo vazio mostra como usar @todos, @all e @IP. O resumo da rodada e Copiar erros mostram detalhes ao passar o mouse. Comandos sensíveis ficam ocultos nas dicas.
- Os valores começam na mesma posição dos títulos nas tabelas de execução, envio e download em lote, no histórico de execuções, em Gerenciar cofres e nas credenciais de Socks.

## Novidades da v3.1.99

- Em Enviar em lote, importe equipamentos de um TXT ou CSV. Escolha arquivos para todos, para os selecionados ou para um só equipamento na coluna Individuais.
- As colunas de envio e download ficaram mais próximas. Endereço, equipamento, protocolo, porta e credencial mantêm a largura.
- A Execução em massa consulta o cofre uma vez por lista. A seleção e a remoção de muitos equipamentos ficaram mais rápidas nas transferências.
- A busca em Sessões e a abertura de Propriedades ficaram mais rápidas. A comparação de logs grandes exige menos trabalho ao rolar.
- A dica de OTP indica quando usar o aplicativo da empresa para ativação ou aprovação por notificação.
- Ao retirar um equipamento da Execução em massa, as duas listas são atualizadas juntas.
- Resultado e Copiar erros mantêm o nome colado ou editado na lista, mesmo sem cadastro no cofre.

## Novidades da v3.1.98

- A árvore de sessões evita medir linhas fora da tela ao expandir todas as pastas.
- Propriedades calcula a posição antes de abrir quando a escala permite. A busca reage mais cedo.
- Os logs descartam a preparação de linhas em saltos longos. O Global reutiliza os blocos para localizar erros.

## Novidades da v3.1.97

- Na Execução em massa, Copiar erros reúne as falhas por equipamento. Parar comandos no erro fica desligado por padrão.
- Sete novas ferramentas permitem revisar comandos, analisar interfaces, auditar, coletar, agendar e comparar configurações.
- Cinco serviços opcionais incluem Syslog, SNMP Trap, NTP, Webhook e Arquivos de configuração.

## Novidades da v3.1.96

- Na Execução em massa, cole os blocos no Global ou pressione Enter após @IP para adicionar os equipamentos à lista sem duplicar os existentes.
- Ao apagar o último marcador de um equipamento, a linha automática sai da lista. Linhas manuais, editadas ou com comandos extras ficam preservadas.

## Novidades da v3.1.95

- Na Execução em massa, @all e @todos enviam os comandos seguintes a toda a lista. Os dois aceitam maiúsculas e minúsculas. Sem marcadores, o Global continua valendo para todos.
- Se um equipamento da lista se chamar all, a rodada com @all fica bloqueada. Use @todos para a lista inteira ou @ seguido do IP para um único equipamento.

## Novidades da v3.1.94

- Na Execução em massa, use @ seguido do IP em uma linha para iniciar os comandos de um equipamento. Use @todos para voltar aos comandos comuns a toda a lista.
- Confira a sequência em Comandos por equipamento. Os extras ficam separados e destinos desconhecidos ou ambíguos bloqueiam a rodada.

## Novidades da v3.1.93

- Os botões das Configurações agora terminam na mesma coluna em Copiar e colar, Atualizações, Backup, Avançado e Árvore de sessões.
- Os campos de intervalo e quantidade de linhas ficam alinhados na aba e na janela desacoplada, sem aumentar os controles.

## Novidades da v3.1.92

- A janela principal reutiliza as cores do tema e evita duas passagens extras pelos controles na abertura.
- Os logs grandes preparam as próximas linhas e os destaques da busca nos intervalos da rolagem e reutilizam os painéis na comparação sincronizada.

## Novidades da v3.1.91

- A janela principal pode aparecer antes da criação do ícone na bandeja. Ao iniciar minimizado, o ícone continua disponível desde o início.
- A comparação de logs grandes reserva espaço para as linhas e sincroniza os saltos da barra antes de desenhar os dois painéis.

## Novidades da v3.1.90

- A comparação de logs grandes reaproveita as linhas iguais e sua formatação nos dois painéis.
- A rolagem sincronizada com destaques de busca usa menos memória temporária.

## Novidades da v3.1.89

- Corrigidos o envio de notificações SNMPv3 e o reconhecimento de alertas SNMPv1 pelo serviço.
- Logs grandes reaproveitam as linhas recentes durante a rolagem e a comparação.
- A Execução em massa controla a fila de tarefas e mantém os prazos individuais de cada equipamento.
- Ferramentas e serviços consultam os módulos instalados mais rapidamente e preservam suas escolhas.

## Novidades da v3.1.88

- Use Desacoplar no canto superior direito para abrir a aba ativa em uma janela. As abas mantêm a mesma largura.
- Acoplar devolve a aba à posição de origem, mesmo se você fechar uma aba vizinha.
- Atalhos de teclado, Novidades e Termos de Uso agora podem ser lidos em abas ou em janelas separadas.
- Corrigida uma falha ao redimensionar a lista de credenciais de Socks em telas com escala fracionária.

## Novidades da v3.1.87

- Em Execução em massa, o editor de Comandos mostra seis linhas completas por padrão, mantendo o tamanho da letra.
- A numeração e os pontos da macro acompanham o texto na aba, no editor ampliado e nas janelas desacopladas.
- Arraste a alça abaixo de Comandos para mudar a altura. Um duplo clique na alça restaura as seis linhas.

## Novidades da v3.1.86

- Em Execução em massa, use as duas setas ao lado de Macro para ampliar Comandos na mesma aba. Volte com Esc ou com o mesmo botão.
- Ao voltar, o editor mantém a seleção, as alterações e o histórico de desfazer. Ao executar, a lista de equipamentos e o resultado reaparecem.
- A barra de ações tem o mesmo espaço acima e abaixo dos botões. Os rótulos de credencial, Socks, protocolo e porta acompanham o tamanho do texto dos campos, inclusive nas janelas desacopladas.

## Novidades da v3.1.85

- Ao clicar em um comando, a linha permanece no mesmo lugar, mesmo com um roteiro longo e muitos equipamentos na lista.
- Na Execução em massa, a roda do mouse sobre o texto percorre os comandos. A coluna só rola quando o texto chega ao início ou ao fim.

## Novidades da v3.1.84

- O endereço aparece antes do nome nas listas, nos cadastros e nas telas de edição de equipamentos.
- Na Execução em massa, clicar em uma linha de um roteiro longo mantém essa linha à vista.
- Escolha a macro em Comandos para executá-la antes do roteiro. As opções de macro de login, inventário por terminal e edição de fatos saíram da rodada. A Coleta SNMP/API continua em Ferramentas.
- Executar somente este equipamento agora respeita os tempos da rodada. Cada equipamento tem prazos independentes para conexão, login e cada comando, com 60 segundos por padrão. A espera na fila fica fora da contagem.

## Novidades da v3.1.83

- O Monitor de IPs mantém a altura mínima da tabela de resultados mesmo quando o cabeçalho ocupa mais espaço. A lista continua crescendo com a quantidade de endereços.
- Inventário agora se chama Coleta SNMP/API. Em Ferramentas, abra a coleta para um equipamento, vários selecionados ou uma pasta. Confira os endereços e clique em Ler para iniciar.
- Os menus de equipamento, seleção múltipla e pasta têm a mesma largura, com 256 px na escala de 125%.

## Novidades da v3.1.82

- Envio e download em lote mostram as mesmas cinco colunas iniciais, na mesma ordem e com as mesmas larguras. Endereço vem primeiro, seguido de Equipamento, Protocolo, Porta e Credencial.
- O botão direito em um equipamento, em vários ou em uma pasta mostra as ações comuns na mesma ordem. Ferramentas reúne execução em massa, envio, download, monitoramento e histórico de logs.
- Serviços aparece logo abaixo de Ferramentas e mostra apenas os serviços instalados. Se não houver nenhum, o submenu fica oculto.

## Novidades da v3.1.81

- Enviar e baixar em lote mostram Endereço primeiro, com largura fixa. O nome do equipamento aproveita a sobra e o seletor mostra o protocolo inteiro.
- A Lixeira geral e as notas do Compartilhado aparecem em todos os cofres. O símbolo de pessoas identifica o Compartilhado e suas categorias.
- Mover para cofre leva uma nota vinculada para a raiz do destino e mantém a pasta ou o equipamento no lugar. Em Aparência, Organizar por nome ordena o cofre inteiro.
- As abas têm margens iguais. No Monitor de IPs, Adicionar selecionados acrescenta os equipamentos da árvore à lista atual.

## Novidades da v3.1.80

- Na Execução em massa, Endereço vem primeiro e mantém a mesma largura nas três listas. Nove colunas do Resultado ficam fixas durante a rodada.
- Copiar tabela, Copiar saídas e Exportar ficam juntos em Resultado. A barra de ações tem margens iguais acima e abaixo dos botões.
- Quedas e retornos do Monitor de IPs ficam no próprio monitor. Os indicadores de conexão e os avisos de erro em Sessões deixam de receber esses eventos.
- Ao selecionar vários equipamentos, o menu mostra a quantidade ao lado de cada ação. Use Arquivos para enviar e baixar e Ferramentas para executar em massa, monitorar e consultar logs.

## Novidades da v3.1.79

- Em Execução em massa, abra Opções da rodada para ajustar separadamente o tempo para conectar, o tempo de login e primeiro prompt e o tempo máximo por comando.
- Cada prazo começa em 60 segundos. Escolha de 5 a 900 segundos por etapa, inclusive 90 segundos, para a próxima rodada.
- O prazo de login começa na primeira resposta do equipamento. Cada comando recebe seu próprio prazo.

## Novidades da v3.1.78

- Em Sessões, separe nomes ou IPs cadastrados por vírgula ou espaço e pressione Enter para abrir os equipamentos encontrados. Cada cadastro abre uma vez.
- O ponto verde indica um terminal conectado. Limpar os avisos remove os pontos vermelhos dos equipamentos e das pastas até uma nova queda.
- O Monitor de IPs mostra a lista completa com uma só rolagem vertical, colunas fixas e indicadores inteiros.

## Novidades da v3.1.77

- Na Execução em massa, cada equipamento tem 30 segundos para responder. A primeira resposta inicia mais 30 segundos para o login e o prompt.
- Em Execução em massa, abra Opções e escolha o tempo máximo por comando para a próxima rodada. O padrão é 60 segundos, com opções de 5 a 900 segundos.
- Se o tempo acabar, a sequência para só naquele equipamento. A saída parcial fica disponível e o comando não é reenviado automaticamente.
- A coluna Endereço mantém a largura para um IPv4 completo ao adicionar equipamentos ou redimensionar a lista.
- As setas de salto SSH ficaram mais finas na aba e no rodapé.
- As janelas de trabalho acopladas voltaram a usar o fundo do tema sem margens brancas. Você pode continuar desacoplando as abas.

## Novidades da v3.1.76

- O campo do IP no rodapé tem largura fixa. Os botões Copiar tudo e Limpar ficam no mesmo lugar ao trocar de endereço ou entrar e sair de saltos SSH.
- Passe o mouse sobre o endereço para ver o protocolo e o destino completo em uma linha. A porta aparece só quando é diferente da padrão. Clique para copiar o endereço completo.
- Se nenhuma nota for movida, o aviso cabe na tela. Passe o mouse sobre ele para ver o motivo.
- Corrigimos o registro de abertura das abas de Configurações no diagnóstico.

## Novidades da v3.1.75

- O botão Copiar tudo do rodapé copia a saída completa do terminal mesmo depois de vários saltos SSH. Clique no endereço para copiar o IP atual.
- Clique com o botão direito em Terminais e abra Saídas dos terminais para copiar todas as saídas, salvar um TXT único ou gerar um TXT por aba.
- As abas exibem nomes longos até o limite da faixa e mantêm os ícones alinhados ao trocar de terminal.
- Durante um salto SSH, a mesma seta curva acompanha o nome atual na aba e o endereço atual no rodapé.
- O menu Copiar ganhou a opção A senha. Ela fica desativada durante saltos SSH para proteger a credencial da sessão de origem.
- O item Seleção saiu do menu Copiar. A cópia ao selecionar e o atalho Ctrl+Shift+C continuam disponíveis.

## Novidades da v3.1.74

- O terminal acompanha vários saltos SSH. A aba indica o destino atual com uma seta curva, e o botão de copiar usa o endereço desse equipamento.
- A dica do terminal mostra nome e endereço em minúsculas e o atalho para abrir a sessão na linha de baixo.
- Ao colar um banner de várias linhas, o terminal envia o texto até o delimitador e continua os comandos seguintes.
- Na Execução em massa, o menu Editar reúne os ajustes da lista e da execução. Salvar equipamento abre o cadastro existente ou permite cadastrar apenas os novos selecionados.
- A Lixeira do Compartilhado reúne os itens excluídos de todos os cofres. Use o filtro para conferir a origem de cada item.
- As notas preservam o rascunho se a gravação falhar e respeitam a escolha de salvar ou descartar ao fechar.

## Novidades da v3.1.73

- Na Execução em massa, Limpar resultado, Limpar tudo e a remoção de linhas retiram os avisos correspondentes do contador Erros. Falhas do terminal e do Monitor de IPs continuam visíveis.
- Se o filtro Erros estiver aberto e a limpeza retirar o último aviso, a lista volta para Todas.
- A colagem no terminal continua quando o switch encurta o nome ao entrar no modo de configuração e volta ao nome completo ao sair.
- Em blocos com consultas, o modo Rápido reduz a pausa entre comandos e aguarda o prompt antes de avançar.

## Novidades da v3.1.72

- Na Execução em massa, cole uma linha por equipamento no formato IP (nome), local. O local não entra como destino.
- A lista mostra primeiro o endereço e depois o nome, seguindo a preferência de maiúsculas, minúsculas ou grafia do cadastro. O aviso de credenciais também mostra o IP antes do nome.
- Clique com o botão direito para editar o IP e o nome só na lista ou abrir o cadastro com um ou vários equipamentos novos selecionados.

## Novidades da v3.1.71

- A aba do terminal e o equipamento agora compartilham o menu Ferramentas. Use Repetir comando em uma sessão SSH conectada ou abra as ferramentas disponíveis para o endereço escolhido.
- Adicione endereços ao Monitor de IPs, ao Cliente SNMP e à Execução em massa sem perder os anteriores nem repetir destinos.
- O menu da aba ficou mais compacto. Ctrl+F continua abrindo a busca e selecionar texto continua copiando automaticamente.
- Clique com o botão direito em Erros para limpar os avisos do cofre atual sem apagar o histórico. Novas falhas voltam a aparecer.

## Novidades da v3.1.70

- Na Execução em massa, cole listas no formato Nome (IP). O endereço entre parênteses identifica cada equipamento.
- Use as caixas ou selecione linhas com Ctrl e Shift para tirar vários equipamentos da lista de uma vez, sem apagar os cadastros.
- Dê dois cliques em uma linha para abrir a conexão daquele equipamento.
- Ao colar uma sequência com show, sh ou display em um terminal, o TCPDesk reconhece a pausa --More-- e aguarda o prompt antes de enviar o próximo comando.
- A barra do terminal mostra a porta apenas quando ela difere da padrão do protocolo.

## Novidades da v3.1.69

- Ferramentas e serviços abrem em abas. Clique com o botão direito na aba para desacoplar e use Acoplar para trazê-la de volta.
- Na aba Ferramentas, escolha Fechar todas… para fechar o grupo com uma confirmação e manter os terminais e serviços abertos.
- Passe o mouse sobre uma aba de terminal para ver o nome e o IP ou endereço da conexão.
- Os atalhos de Notas, Propriedades e Configurações abrem diretamente na seção escolhida.
- Ao fechar a janela com terminais abertos, escolha manter as sessões, fechar todas ou cancelar.

## Novidades da v3.1.68

- Serviços e Ferramentas mostram as versões instaladas e permitem atualizar cada pacote separadamente. Os controles menores mantêm o tamanho.
- As notas mostram onde estão e podem ser abertas pelo ícone do cofre ou da pasta. Mover uma nota para outro cofre agora atualiza o local.
- As propriedades do equipamento mostram a origem da credencial herdada e facilitam o acesso a Usuário e senha. A árvore sinaliza senhas indisponíveis.
- Busca, notas e listas de destino seguem a preferência por maiúsculas ou minúsculas. A validação de endereços IPv4 ficou mais consistente.
- Os atalhos acompanham a cor escolhida. Corrigidos a sombra do menu da bandeja e o traço extra na primeira aba de Ferramentas.

## Novidades da v3.1.67

- Serviços e Ferramentas agora podem receber correções em dois pacotes independentes. O TCPDesk mantém os itens habilitados e aplica cada pacote compatível na próxima abertura.
- Para instalar manualmente, coloque TCPDesk.Servicos.zip ou TCPDesk.Ferramentas.zip em dados/pacotes, sem extrair. Use somente pacotes assinados para esta compilação.
- Para ativar a busca automática, crie dados/pacotes/automatico.txt com Servicos ou Ferramentas, um por linha. A busca acompanha a verificação de atualizações e só consulta grupos com itens instalados.
- Se a abertura falhar antes da confirmação, o próximo início recupera a versão anterior.

## Novidades da v3.1.66

- Em Sessões, o clique direito em uma das pastas ou equipamentos selecionados mantém o grupo destacado e abre o menu para o conjunto. Funciona também com seleções mistas por Ctrl e intervalos por Shift.
- Ao clicar com o botão direito fora do grupo, o menu vale apenas para o novo item.
- Atualização de segurança na leitura de variáveis YAML dos modelos de comando.

## Novidades da v3.1.65

- A barra de ferramentas tem margens iguais à esquerda e à direita em todos os menus, inclusive Ajuda. A altura foi mantida.
- A aba Painel fica alinhada com a borda da área de trabalho ao abrir o aplicativo e ao alternar entre abas.

## Novidades da v3.1.64

- Em Logs, a rolagem com a busca e Rolar juntos ligados ficou mais rápida em comparações grandes. Os dois lados se movem no mesmo ciclo e as linhas reaproveitam a posição dos destaques.

## Novidades da v3.1.63

- Logs e Comparar logs usam as cores do terminal para comandos, números, endereços IP e outros valores. As diferenças continuam destacadas.
- A rolagem ficou mais rápida em arquivos grandes. Comparar logs lê arquivos e prepara comparações grandes em segundo plano.
- Em Comparar logs, escolha Log individual, o dia e o horário ou Dia inteiro. Copiar tudo e Salvar log usam o conteúdo completo de cada lado, mesmo com Só diferenças ligado.
- Em Logs, Salvar log grava o conteúdo completo. Ao salvar o dia inteiro, uma linha selecionada já não deixa o arquivo vazio.
- Na execução em massa, cada sessão tem até 10 segundos para conectar e chegar ao primeiro prompt. SSH e Telnet dividem o prazo no modo AUTO. A falha libera a vaga sem nova tentativa automática. Os comandos mantêm seus próprios tempos de espera.

## Novidades da v3.1.62

- A aba selecionada voltou a ter fundo de destaque nas duas fileiras, mantendo o relevo e a linha superior.
- A última aba de terminal ficou mais compacta. Na escala de 125%, o espaço após o × passou de 16 para 9 px.
- A barra de rolagem do Painel acompanha a borda direita. O botão de mostrar ou ocultar Ações fica centralizado na faixa das abas.
- A barra de comandos passou de 105 para 110 px na escala de 125%, com mais espaço entre os comandos.

## Novidades da v3.1.61

- As duas fileiras de abas agora têm a mesma altura. Um leve relevo e uma linha colorida no topo identificam a aba selecionada em cada fileira.
- A barra de ferramentas ficou mais compacta. Na escala de 125%, ela passou de 125 para 105 px e liberou mais espaço para o terminal.
- Nos Logs, escolha o dia e depois o horário. Abra um arquivo .log, .txt ou .gz de qualquer lado para comparar com o histórico.
- Os logs usam cores para comandos, avisos, erros e sucessos. Em comparações grandes, a janela prepara os dados em segundo plano e desenha apenas as linhas visíveis.
- O Diagnóstico mantém os resultados e campos de cada consulta enquanto a janela estiver aberta. Há novas consultas, opções de Debug no FortiGate e botões separados para copiar comandos e saídas.
- O Repetidor cresce e encolhe com a lista de comandos. O botão Modelos saiu dessa janela e as opções de repetição e avanço de páginas saíram do menu de contexto do terminal.
- Corrigida a repetição de consultas de ajuda que terminam em ? quando o equipamento apaga a linha sem redesenhar o prompt.

## Novidades da v3.1.60

- A aba selecionada cresce para cima e se alinha ao topo de Sessões. O terminal permanece na mesma altura.
- O espaço entre Sessões e o terminal agora é de 2 px. A área de arraste continua mais larga para facilitar o ajuste do painel.

## Novidades da v3.1.59

- Repita um comando ou uma sequência diretamente na aba SSH. Escolha o intervalo e o número de ciclos, avance páginas automaticamente com --More-- e pressione Enter para parar o repetidor.
- As duas fileiras de abas ocupam menos espaço e mantêm os nomes alinhados ao trocar de sessão.

## Novidades da v3.1.58

- Com o Console Remoto 2.0.12, a primeira autorização permite reconectar na mesma sessão do TCPDesk, inclusive depois de parar e iniciar o servidor.
- Fechar o Console ou mudar os equipamentos encerra a aprovação. O código de acesso e a conexão TLS continuam obrigatórios.

Use as duas versões atualizadas. [Baixar o Console Remoto 2.0.12](https://github.com/Dorflex-DD/ConsoleRemoto-releases/releases/tag/v2.0.12).

## Novidades da v3.1.57

- Geral reúne as portas SSH, Telnet, HTTP, HTTPS e RDP de pastas e equipamentos. Abrir com reúne as opções de abertura conjunta.
- No terminal, Ctrl+Shift+C copia a seleção, Ctrl+Shift+A copia tudo, Ctrl+Shift+I copia o endereço e Ctrl+Shift+U copia o usuário. Ctrl+C continua interrompendo o comando.
- Túneis SSH fica logo abaixo de Arquivos nas sessões SSH com o módulo instalado.

## Novidades da v3.1.56

- Itens de menu desligados agora dizem por quê: Seleção no menu da aba, Fechar as desconectadas e Fechar todas.
- (Raiz) traduzido no Novo equipamento em inglês e testes de tela antigos revistos.

## Novidades da v3.1.55

- Telas mais alinhadas: cadastro em lista com o Nome antes do endereço, pasta raiz dos servidores sem texto sobreposto, chaves de permissão juntas, rodapés e rótulos acertados, painel Sessões abertas na largura dos outros.
- Menu Conectar com com ícone em Mais opções, × das abas de trás inteiro e janelas de trabalho abrindo com um layout a menos.

## Novidades da v3.1.54

- Motor com as bibliotecas de SSH, banco de dados, ZIP e criptografia nas versões novas; avisos de segurança antigos resolvidos.
- Parar uma execução em massa de SNMP logo no início não chega mais a consultar o primeiro equipamento.

## Novidades da v3.1.53

- Telnet: um comando de negociação que chega partido em dois pacotes não se perde mais nem aparece como letra na tela.
- A seta do seletor de cofres volta a abrir a lista sempre. Bibliotecas e motor atualizados com as últimas correções.

## Novidades da v3.1.52

- Na aba RDP aberta pelo Console Remoto, escolha Liberar tela para mostrar a sua tela a quem está no Console. Só entra o que está dentro da janela do RDP.
- Parar, trocar de aba ou desconectar encerra a visualização na hora. O terminal SSH e Telnet continua liberando o texto como antes.

## Novidades da v3.1.51

- Em Conectar com, escolha Editar portas… para configurar SSH, Telnet, HTTP, HTTPS e RDP por pasta ou equipamento.
- Cada equipamento mantém suas portas próprias. Se as portas forem diferentes, o menu da seleção mostra “Variam”. Os atalhos ficam em Mais opções.
- As abas e a lista de Terminais seguem o nome exibido em Sessões e preservam os títulos que você renomear.

## Novidades da v3.1.50

- Ao escolher SSH ou Telnet em Conectar com, o TCPDesk exibe Terminais e seleciona a nova aba.
- Com vários equipamentos selecionados, as sessões abrem em abas de Terminais. Para sites, a conexão usa o nome do host sem o caminho da página.
- Ao escolher Sem credencial ou Credencial do equipamento, a aba do terminal também vem para a frente.

## Novidades da v3.1.49

- Em Novo equipamento, digite o nome ao adicionar um único endereço. O IP ou link continua intacto e a lista aceita mais equipamentos.
- O Painel mostra o resumo compacto e as informações logo abaixo em janelas estreitas, sem a faixa vazia.
- Nos sites, Enter abre o endereço salvo e Conectar com permite escolher SSH, Telnet, HTTP, HTTPS ou RDP. O cadastro de sites preserva a credencial escolhida.

## Novidades da v3.1.48

- No terminal, arraste com Alt para selecionar uma coluna ou com Ctrl para juntar trechos. Use Alt + Shift + setas para ajustar o bloco pelo teclado.
- Com dois cliques, selecione só o IP, mesmo ao lado de uma porta ou máscara. Com três, selecione a linha inteira.
- Clique com o botão direito na seleção para copiar IPs, remover linhas repetidas, copiar como tabela ou destacar uma palavra. Com Execução em massa instalada, prepare a lista de destinos para revisar antes de iniciar.

## Novidades da v3.1.47

- A barra do terminal começa pelo protocolo, seguido do endereço e da porta. Em janelas estreitas, as ações passam para a linha de baixo.
- Em CONSOLE, digite o código de acesso no campo próprio ou cole o endereço completo com o código. Em TÚNEL TLS, abra Usuário e senha para entrar no servidor.
- Ao escolher SERIAL, a barra mostra a porta COM e a velocidade. Os controles de rede ficam ocultos.

## Novidades da v3.1.46

- Na aba de um terminal Serial, SSH ou Telnet pelo Console Remoto, escolha Liberar visualização para mostrar ao cliente o texto que aparecer a partir desse momento. Requer um cliente compatível.
- Pare pelo menu ou pelo rodapé. A visualização começa desligada em cada conexão. Interrompa antes de exibir informações confidenciais.
- O TCPDesk reduz leituras repetidas na abertura e ao acessar cofres. A árvore de sessões, a busca e o histórico do terminal também usam menos recursos.

## Novidades da v3.1.45

- O TCPDesk procura atualizações primeiro no GitHub. Se o site demorar, falhar ou não indicar uma versão nova, o app consulta também o GitLab.
- Se a conexão falhar durante o download ou ficar 30 segundos sem receber dados, o TCPDesk tenta o outro site e confere novamente a assinatura e o conteúdo do pacote.
- Se nenhum dos sites responder com uma versão válida, o diagnóstico registra as duas tentativas, inclusive quando o tempo de espera termina.

<details>
<summary>Versões anteriores</summary>

## Novidades da v3.1.44

- Ao abrir o TCPDesk, os painéis Favoritos, Recentes, Sessões abertas e Grupos salvos são carregados quando você os acessa.
- Terminais SSH ociosos usam menos recursos. Na execução em massa, o TCPDesk detecta a chegada do prompt e as pausas de paginação sem deixar de conferir o fim de cada resposta.
- O servidor SFTP usa menos memória ao transferir arquivos. Nos envios individuais e em lote, o TCPDesk confirma o tamanho do arquivo com uma consulta a menos.

## Novidades da v3.1.43

- Em Comparar logs, escolha o cliente ou cofre, depois o período e por fim o equipamento. A busca por IP ou nome só mostra equipamentos com registros no intervalo escolhido.
- Cada lado abre em Todos os cofres e Hoje. Escolha Todos os dias para reunir o histórico do equipamento em ordem de data ou Log individual para abrir um único registro.
- Ao mudar o período, a seleção é mantida se houver registros do equipamento nas novas datas. O outro lado da comparação permanece como estava.

## Novidades da v3.1.42

- Em Comandos por equipamento, o título Equipamento aparece inteiro mesmo a 80% de escala. Você ainda pode ajustar a largura da coluna.
- Em Rede e portas do Servidor de Console, a opção de escutar em todas as interfaces cabe no campo. Passe o mouse sobre ela para ver a descrição completa.
- Em Transformar em cofre, a descrição mais curta deixa mais espaço para o nome da pasta.
- Em Atalhos de teclado, a lista passa para uma coluna quando falta espaço e volta a duas quando a janela fica mais larga. As combinações de teclas ficam visíveis por inteiro.
- Em Ajuda › Sobre, o caminho da pasta de dados se adapta à largura da janela. O botão Abrir pasta fica inteiro mesmo no estilo clássico a 150% de escala.

## Novidades da v3.1.41

- Em janelas baixas, role até os botões de Encaminhar portas TCP e Teste HTTP. O quadro Informações aparece depois das ações.
- Em Adicionar IPs, protocolo e porta passam para a linha seguinte quando falta espaço. Ao redimensionar a janela, os valores escolhidos são mantidos.
- Os avisos de Juntar pastas ocupam quantas linhas precisarem. Os botões continuam acessíveis ali, nas propriedades de serviços e no gerador de senhas.
- A busca de Sessões ajusta os ícones à escala da interface. Também corrigimos o alinhamento de campos e botões nos cadastros, na Biblioteca e nas configurações dos servidores.
- No estilo clássico, ao trocar de aba, as bordas dos campos da aba anterior desaparecem.
- Procurar na rede conta cada endereço uma vez, mesmo quando vários equipamentos respondem ao mesmo tempo.

## Novidades da v3.1.40

- Em Sessões, os filtros Todas, Erros e Em uso mantêm a posição e os totais durante a busca. Os resultados aparecem abaixo dos botões.
- Copiar e colar agora fica em Configurações › Sessões, junto de Terminal.
- O Diagnóstico reconhece mais plataformas pelo texto da sessão e consulta o Inventário quando necessário, sem enviar comandos para identificar o equipamento.
- O Diagnóstico lembra a plataforma escolhida manualmente para cada endereço. Selecione novamente a opção de escolha de plataforma para apagar essa preferência.

## Novidades da v3.1.39

- Serviços e ferramentas agora são opcionais e usam um único pacote. Instalações novas começam sem itens instalados. Ao atualizar, suas escolhas e as ferramentas que já faziam parte do app são preservadas.
- Em Comparar logs, busque por IP ou nome em todos os cofres ou em um só. Compare períodos, use apenas a última coleta ou escolha um log individual. A seleção permanece visível.
- Com o Repetidor instalado, clique com o botão direito na aba SSH e escolha Repetir comando para marcar somente aquela sessão.
- Na Execução em massa, a coluna Situação acompanha os textos exibidos e encolhe quando as etapas terminam.
- A exportação de relatórios em PDF voltou a funcionar.

## Novidades da v3.1.38

- O Monitor de IPs agora fica em Ferramentas, no grupo Rede. A instalação continua opcional em Configurações.
- As telas e propriedades dos servidores aproveitam melhor a largura disponível. As versões do SNMP aparecem uma vez por linha.
- Certificados, Atalhos e Termos de Uso abrem com altura limitada e rolagem. A página Sobre inclui o LinkedIn do autor.

## Novidades da v3.1.37

- Em Credencial, os campos de Geral seguem a largura dos campos do cofre e encolhem em janelas estreitas. Os rótulos ficam alinhados com os campos.
- Em Usado por, a lista ganhou cabeçalhos e linhas mais compactas. Os pontos coloridos indicam a situação de cada sessão.
- O indicador de conexão agora identifica o equipamento pelo cadastro para distinguir sessões com nomes iguais.

## Novidades da v3.1.36

- Clique com o botão direito na aba do terminal e escolha Diagnóstico. Acompanhe e filtre novas mensagens, consulte o histórico e use as consultas SSH disponíveis para a plataforma. O diagnóstico fica vinculado à aba escolhida.
- Em Ferramentas ou na Execução em massa, abra a Biblioteca para pesquisar 25 comandos de cinco fabricantes e salvar os seus. Os comandos entram no fim da lista para revisão antes de iniciar. Os modelos salvos continuam acessíveis.
- Na Execução em massa, a seleção agora cobre a linha inteira em Equipamentos e Resultado, mesmo quando o foco muda de tabela.

## Novidades da v3.1.35

- As coletas em massa do dia ficam na mesma pasta. O resumo reúne as execuções e os totais. Cada equipamento mantém uma saída por coleta, mesmo se você repetir a coleta no mesmo segundo.
- Os pontos nas abas mostram conexão ativa em verde, login recusado em laranja e desconexão em vermelho. A aba Terminais fica verde enquanto houver uma conexão ativa.
- A coluna Situação se ajusta ao texto dos resultados. Modelo, Variáveis e Prévia usam a mesma fonte e escala de Comandos.

## Novidades da v3.1.34

- Em Comparar logs, escolha cliente ou cofre, equipamento e data em cada lado. Veja as linhas numeradas e coloridas, filtre as diferenças ou salte para a próxima.
- Novas conexões avulsas gravam em “sem cofre” por equipamento. Em “coletas em massa”, cada execução tem uma pasta com data e hora. Os arquivos antigos continuam no lugar.
- Salve um grupo pelo menu de terminais sem grupo. Uma linha fina separa os itens selecionados na árvore. Ajustamos botões, campos e títulos em escalas menores.
- A proteção contra inatividade passa a enviar um caractere nulo por minuto por padrão, inclusive ao atualizar. Você pode desativá-la em Configurações › Sessões › Terminal. Intervalos personalizados são preservados.
- Reduzimos a espera entre comandos em massa e atualizamos bibliotecas de conexão e transferência.

## Novidades da v3.1.33

- Em Configurações › Aparência, compare os três estilos de janela pelas miniaturas. Se cancelar, o estilo anterior volta.
- Em janelas estreitas, a navegação de Serviços passa para o topo e mantém a busca e a página abertas. No Inventário e no Cliente SNMP, o botão de seleção passa para baixo do campo quando falta espaço.
- Na Execução em massa, os títulos das colunas ficam alinhados com os equipamentos. Ajustamos também botões e campos nas janelas de ferramentas, transferências e credenciais.
- Os novos perfis usam escala de 100%. Quem já escolheu outra escala mantém a preferência.

## Novidades da v3.1.32

- Em Ferramentas, Execução em massa é o primeiro botão. A Calculadora de IP e Procurar na rede ficam lado a lado no grupo Rede.
- Em Exibir, os comandos estão agrupados em Painéis, Navegação, Layout, Terminais e Aparência. O botão de Ações agora cabe na barra de abas.

## Novidades da v3.1.31

- Em Configurações › Geral › Atualizações, os botões para verificar a atualização e voltar à versão anterior aparecem já na primeira abertura. Você não precisa mais mudar de seção para vê-los.

## Novidades da v3.1.30

- O botão de Ações agora aparece ao selecionar um equipamento, uma pasta ou um cofre. Ele fica oculto nas boas-vindas e nos resumos sem Ações.
- Em Backup, a chave e o seletor de cópias acompanham o alinhamento dos botões. Em Serviços, a faixa mostra a verificação da assinatura e as quantidades sem exibir o nome do arquivo.

## Novidades da v3.1.29

Clique em **Baixar e instalar** no aviso ou nas Configurações para acompanhar o progresso. Você pode cancelar durante o download. O TCPDesk verifica o pacote e o backup antes de instalar e reiniciar.

**Quem vem da v3.1.28 ou de uma versão anterior** ainda verá a confirmação antiga ao instalar a v3.1.29. O clique único vale para as próximas atualizações.

## Novidades da v3.1.28

- Ao abrir, o TCPDesk remove pastas temporárias de execução e de retorno de versão que ficavam para trás como somente leitura. A limpeza preserva execuções ativas, dados e backups.
- Os filtros de Enviar e Baixar em lote ficam alinhados aos campos. Ajustamos também a escala dos controles no seletor de ícones, em Abrir vários e no Cliente SNMP.

## Novidades da v3.1.27

- O menu ao lado do relógio ficou mais compacto, com divisórias finas e ícones que acompanham as cores do tema do TCPDesk.

## Novidades da v3.1.26

- Os quatro contadores do resumo do cofre ficaram mais compactos e se alargam para acomodar textos maiores.

## Novidades da v3.1.25

- Clique em Serviços para ver a faixa. Sem serviços instalados, ela mostra apenas Configurar serviços. A janela abre quando você clica nesse botão.
- Em Configurações › Serviços, a lista ficou mais compacta e os botões seguem o tamanho padrão das outras páginas.
- Na abertura, a faixa é preparada em etapas. A troca de terminais e a atualização dos indicadores exigem menos trabalho da interface.

## Novidades da v3.1.24

- A aba Serviços fica sempre visível. Sem serviços instalados, clique nela para abrir as configurações. Com serviços instalados, use Configurar serviços.
- Encaminhar portas TCP, Monitor de IPs e Túneis SSH agora são opcionais e ficam em Serviços.
- Em Configurações › Backup, escolha se quer uma cópia automática do banco na primeira abertura do dia e quantas manter. O padrão é cinco. Backups manuais e cópias de atualização ficam separados.

## Novidades da v3.1.23

- Os servidores agora são opcionais. Na primeira abertura, inclusive após atualizar de uma versão anterior à 3.1.23, nenhum servidor vem instalado e suas configurações são mantidas.
- Em Configurações › Serviços, instale ou desinstale cada servidor sem internet. A aba Serviços mostra apenas os instalados.
- Instalar não liga o servidor. Ao sair do TCPDesk, os servidores são encerrados.

## Novidades da v3.1.22

- Ao fechar uma nota, a seleção permanece na mesma linha em Sessões, mesmo depois de atualizar a árvore.
- Selecione uma nota, credencial, macro, OTP ou Socks para ver o nome, o caminho e a ação disponível no Painel. O conteúdo da nota e as senhas continuam ocultos.
- Com uma nota selecionada, pressione Enter ou dê um duplo clique para abri-la.

## Novidades da v3.1.21

- Em Sessões, use Excluir ou Del no cofre de origem para apagar macros, códigos OTP e credenciais de Socks. O app pede confirmação.
- Em notas de equipamentos e pastas, Excluir apaga apenas o texto. O equipamento ou a pasta continua no cofre.
- Nos atalhos compartilhados, Deixar de usar neste cofre mantém o original. Ao excluir uma macro na origem, o app remove os vínculos dela em todos os cofres.

## Novidades da v3.1.20

- Clique com o botão direito em Terminais para salvar um grupo, fechar só os terminais desconectados ou fechar todos com confirmação.
- Em Sessões, Ctrl+C copia a senha e Ctrl+Shift+C copia o cadastro. Atalhos personalizados são mantidos.
- Com vários terminais abertos, a primeira aba inteira fica junto à seta esquerda ao chegar ao fim da faixa.
- No filtro Erros, um ponto laranja no ícone identifica o login recusado.

## Novidades da v3.1.19

- Ao ocultar Ações, os cartões do Painel mantêm o tamanho e a posição. O espaço à direita fica reservado até você mostrar Ações de novo.
- Removemos o traço vertical entre Sessões e a área de trabalho. Você continua podendo arrastar a divisória para ajustar a largura.

## Novidades da v3.1.18

- Ao criar ou editar um cofre, a página Geral agora usa o mesmo alinhamento e espaçamento de Pastas e dispositivos. Os rótulos ganharam ícones e as linhas ficam sobre o fundo da página.
- Ao passar o mouse sobre Arquivo, você vê o mesmo fundo suave das outras abas, sem o contorno extra.

## Novidades da v3.1.17

- Agora você pode clicar diretamente no texto de exemplo de um campo vazio, como “core = laranja” em Palavras em destaque, para começar a digitar.
- Na busca do terminal, clicar na lupa ou no espaço livre dentro do campo também posiciona o cursor para digitar.

## Novidades da v3.1.16

- Em Sessões, a busca mostra os cofres pelo nome e os itens do cofre atual. No seletor de cofres, Enter abre o primeiro resultado. Os três campos agora têm a mesma altura e borda.
- A busca do terminal marca os resultados ao lado da barra de rolagem. Clique em um traço amarelo para ir ao trecho. O resultado atual fica em laranja. Cliques repetidos percorrem os resultados agrupados.
- O botão de limpar a tela mostra apenas a vassoura. Passe o mouse sobre o ícone para ver a dica.
- Nas pastas e sessões, os pontos de estado ficam alinhados nos cantos inferiores dos ícones. O vermelho fica à esquerda e o verde, agora mais claro, à direita.

## Novidades da v3.1.15

- A Execução em massa agora também fica em Ferramentas, ao lado de Inventário. O atalho de Início abre a mesma aba e mantém os comandos digitados.
- Credenciais salvas com senha ou chave dispensam confirmação. No modo Automático, cada equipamento usa sua credencial e o programa pergunta apenas pelos que estão sem. A opção Pedir ao executar continua disponível.
- A numeração acompanha a rolagem de listas longas de comandos.
- Corrigimos o corte da caixa de seleção e alinhamos os títulos da tabela de equipamentos. Removemos o traço entre os painéis sem alterar o ajuste de largura.

## Novidades da v3.1.14

- As janelas separadas ganharam o botão Desfazer no rodapé. O som de aviso agora tem uma opção própria.
- As tabelas ajustam a largura das colunas ao conteúdo. Revisamos o espaçamento, as cores de seleção e os indicadores de situação nos quatro visuais.
- Ajustamos os botões da Conexão rápida, a barra de título e a indicação de foco ao navegar pelo teclado.
- Corrigimos a limpeza das cópias do banco com o programa aberto. O TCPDesk mantém as dez mais recentes e preserva as cópias especiais de segurança.
- Agora é possível restaurar a cópia mais antiga mesmo quando a pasta já atingiu o limite.

## Novidades da v3.1.13

Inclui também as novidades da 3.1.12, que não chegou a ser publicada.

- **Arrastar com o mouse em quase todo o app:** sessões entre grupos e pastas, Favoritos, Macros, a lista da Execução, credenciais e SOCKS, abas de terminal e arquivos baixados do equipamento; Ctrl+Z ou Desfazer voltam o último passo.
- **Repetidor de comando** (Ferramentas › Repetidor): repete um comando de consulta nas sessões SSH escolhidas e mostra o que mudou entre as leituras, com aviso; relatório em PDF, HTML, CSV ou Markdown.
- **Modelos de comando com variáveis**, preenchidos para cada equipamento, com prévia e "Enviar para a Execução".
- **Sessões:** filtro Todas · Erros · Em uso, com o motivo curto de cada erro; pontos vermelho e verde mostram erro e conexão também nas pastas; Inspetor ao lado na Execução e no Terminal.
- **Visual num padrão só:** tabelas com linhas de 22, abas mais compactas no Moderno, barra de título de 28 em todas as janelas e botão principal colorido.
- **"Limpar ▾" com Desfazer** nas ferramentas de rede, no Histórico e nos Recentes; botão desligado explica o motivo na dica.
- **Atualização com etapas e porcentagem;** ao abrir, as cópias .bak antigas vão para backups\anteriores.

## Novidades da v3.1.11

- **Execução › Opções com tudo:** todos os ajustes da rodada ficam no próprio menu; sai a janela "Ajustes da rodada", que repetia o menu.
- **Paginação de cada fabricante…** fica no fim do submenu Desativar paginação.
- **Editar fatos do aplicativo…** e **Voltar ao padrão** ficam no menu Opções.

## Novidades da v3.1.10

- **Execução com menu Opções:** "Ao mesmo tempo" (de 1 a 50), os tempos da 2ª tentativa e a paginação ajustáveis ali mesmo; o resumo não sai mais cortado.
- **Repetir falhas:** janela nova, separada por motivo e mostrando os equipamentos de cada grupo; você escolhe o que repetir, e a credencial só é pedida para login recusado.
- **Situação com nome e cor:** a Situação mostra o nome da falha (login recusado, sem conexão, sem resposta, incompleto, falhou) com cores por estado; o filtro passa a se chamar "falhas".
- **Saída por equipamento:** "Localizar na saída" realça tudo o que acha, mostra a contagem (ex.: 3 de 12) e anda para o próximo e o anterior; a roda do mouse rola a tabela e a saída sob o ponteiro.
- **Tabelas sem cortes:** as colunas de tempo (como a Total) não cortam mais o número, e clicar numa célula cortada não rola a tabela para o lado.
- **Visual mais uniforme:** rolagem fina também no Windows 7 Normal e Clássico; botão principal azul com letra branca no tema escuro; cada bolinha de cor mostra a cor que aplica; caixa de marcar de 14 × 14 no Novo equipamento e na Conexão rápida.
- **Mais leve:** janelas menores não tremem ao redimensionar, menus e listas abrem sem efeito de rolagem e as Configurações abrem mais rápido na primeira vez.

## Novidades da v3.1.9

- **Texto cinza sem cortes estranhos:** no painel Sessões, o texto cinza ao lado do nome (Socks, credenciais, macros, notas) termina com "…" na coluna do protocolo e mostra o texto inteiro ao passar o mouse.
- **Nomes de pasta longos:** como "Sessões compartilhadas", terminam com "…" antes do número em escalas maiores, com o nome inteiro na dica; o número do OTP fica alinhado.
- **Pasta do app mais limpa:** a origem da atualização vai para o arquivo de controle e a cópia de segurança das configurações vai para backups\anteriores.

## Novidades da v3.1.8

- **Atualização mais segura:** antes de atualizar, o app guarda uma cópia dos seus dados num arquivo zip na pasta backups; se a cópia falhar, a atualização não acontece.
- **Versão anterior num zip só:** a versão anterior fica guardada num único arquivo zip, também para quem atualiza a partir das versões 1.x.
- **Voltar com conferência:** Voltar para a versão anterior confere a assinatura do autor antes de trocar os arquivos, e a cópia dos dados que ele faz também vai para um zip.
- **Pasta limpa:** depois de atualizar ou voltar, não ficam arquivos de controle soltos nem pastas vazias.

## Novidades da v3.1.7

- **Busca com IP completo:** o ▶ aparece sempre. Se o endereço já é de uma sessão cadastrada (no cofre ou no Compartilhado), Enter ou ▶ abre essa sessão, sem o Salvar; se não é, aparecem ▶ Conectar e Salvar mesmo com resultados parecidos na busca.
- **Nome com ponto** (ex.: servidor.exemplo) mostra o ▶ só quando a busca não acha resultados. Vale também para a busca do cofre fixado na barra lateral.
- **Salvar pela busca** com endereço:porta (inclusive IPv6) grava o endereço e a porta certos; ao trocar de protocolo, Conectar e Salvar usam a mesma porta.
- **Reconhece a sessão certa:** sessão web cadastrada com a URL inteira abre direto, e o mesmo IPv6 escrito de formas diferentes é reconhecido como a mesma sessão.

## Novidades da v3.1.6

- **Colar várias linhas muito mais rápido:** em Configurações › Copiar e colar › Ao colar várias linhas há 3 modos: Rápido (o novo padrão, tudo de uma vez), Linha a linha (com intervalo) e Esperar o prompt. Colar 200 linhas caiu de 76 s para 0,02 s no modo Rápido.
- **Sem mudar nada:** quem usava a pausa entre linhas continua em Linha a linha com o mesmo valor.
- **Revisar a partir de N linhas:** a revisão antes de colar só aparece quando o texto tem pelo menos esse número de linhas.
- **Colagens grandes inteiras:** por SSH não são mais cortadas em 32 KB; chegam inteiras e na ordem.
- **Busca do cofre fixado:** procura também nas etiquetas, no protocolo e nos nomes das pastas, como a busca do painel Sessões.

## Novidades da v3.1.5

- **Busca do cofre fixado:** na barra lateral, um endereço que não está salvo mostra os botões Conectar e Salvar dentro da busca, que ganhou o ✕ Limpar.
- **Árvore:** um clique numa sessão com terminal aberto leva ao terminal; a bolinha fica verde quando conectada e vermelha quando a conexão cai com a aba aberta; os ícones não aumentam mais ao passar o mouse.
- **Ctrl+clique no terminal:** num IP ou no nome de um equipamento cadastrado, abre a Conexão rápida já com o protocolo, a porta, a credencial e o Socks do equipamento de onde veio.
- **Conexão rápida e "Salvar em qual pasta?":** credencial, Socks e caminho com o nome inteiro, sem cortes; a janela da pasta pode ser esticada e lembra o tamanho.
- **Execução em massa:** a janela Credencial para esta execução abre em todo Executar, já com a credencial do cadastro, sem mostrar nem copiar a senha.
- **Salvar equipamento…** no menu da aba de uma conexão que não está salva, sem reconectar; **Novo › Equipamento… (Ctrl+N)** virou uma opção só.
- **Telas mais largas:** painéis, Credenciais, Macros, Socks, Serviços, ferramentas e Monitor de IPs usam a largura com a coluna Informações ao lado; Novo cofre e Propriedades do cofre numa janela só; textos que faltavam traduzidos.

## Novidades da v3.1.4

- **Conectar direto pela busca:** ao digitar nas Sessões um endereço que não está salvo (IP, nome com ponto ou com porta), aparecem dentro da busca os botões Conectar e Salvar.
- **Atalhos:** Enter conecta na hora pelo protocolo sugerido; Ctrl+Enter abre o Novo equipamento já preenchido; Conectar, Alt+Enter ou seta para baixo abre o menu SSH, Telnet, RDP, HTTPS e SFTP (teclas 1 a 5).
- **Lembra o que você usou:** o app guarda o último protocolo de cada endereço e conecta com a credencial e o Socks da pasta.

## Novidades da v3.1.3

- **Windows 7 Clássico mais legível:** texto e ícone aparecem em branco sobre o azul-marinho nos botões ligados da faixa de menus, no botão ativo da barra lateral, no item escolhido da árvore e nos círculos do Painel.

## Novidades da v3.1.2

- **Editar vários na medida certa:** a janela abre com 850 de largura, numa coluna só, e nada fica cortado ao estreitar a janela.
- **Windows 7 Clássico:** o botão escolhido (como “Herdado” em Herdado/Vinculado/Próprio) mostra o texto em branco.

## Novidades da v3.1.1

- **Janelas na medida certa:** as Configurações e as Propriedades da Credencial, do Socks e dos Servidores abrem com 850 de largura, numa coluna só.
- **Sem tremer e sem cortes:** a janela não treme mais ao ser redimensionada, a faixa de menus não entra mais cortada pela esquerda, os Atalhos de teclado aparecem sem botões cortados e, no Windows 7 Clássico, o “log:on” aparece inteiro.
- **Árvore e Monitor de IPs:** os ícones da árvore ficam todos do mesmo tamanho e o Monitor de IPs não tem mais a faixa vazia no topo.
- **Configurações:** o título repetido “Árvore de sessões” virou “Exibição” e a chave Ligado/Desligado segue o idioma da tela.
- **Correção** na leitura dos nomes de pasta.

## Novidades da v3.1.0

- **Propriedades de pastas e equipamentos mais simples:** 7 páginas (Geral, Aparência, Conexão, Abrir com, Terminal, Automação, Notas), a herança sempre no mesmo formato (“↑ Herdado: valor · de PASTA”) e o que é raro em “Ajustes finos”. Nada configurado se perde.
- **Cofres com Credencial padrão e Socks padrão:** as sessões em “Herdar da pasta” usam esses padrões; o cofre fixado na barra lateral mostra a árvore completa e tem busca.
- **Execução em massa renovada:** resultado com ok/nok e o motivo da falha em palavras simples, tempos de conexão, login e comandos, filtros em pílulas, “Saída por equipamento” com Localizar (Ctrl+F) e Copiar por equipamento, e “Comandos por equipamento” com “Executar só neste”.
- **Credencial para esta execução:** abre ao Executar, já preenchida; com “Pedir ao executar”, usuário e senha são digitados na hora, valem só para aquela execução e nunca são gravados.
- **Botão Limpar ▾** nas listas do Enviar em lote, do Baixar em lote e da Execução em massa: tira as linhas selecionadas, as que terminaram, as que falharam ou todas (as que estão rodando ficam).
- **Cadastrar vários de uma vez:** entende a tabela colada da planilha (Local · Hostname · IP), cria as pastas que faltam e deixa de fora quem já existe. “Importar equipamentos…” lê uma lista .csv, .txt ou .json.
- **Backup em dois botões:** “Fazer backup…” e “Restaurar backup…”, num arquivo .tcpbak conferido; com senha, as senhas abrem em outro computador.
- **Atualização mais segura:** antes de trocar de versão o app guarda uma cópia conferida da versão atual, e “Voltar para a versão anterior” usa essa cópia sem baixar nada.
- **Visual completo nas janelas:** Moderno, Windows 7 e Windows 7 Clássico aplicados em todas as janelas, com troca na hora e medidas iguais em todo o app.
- **Terminal:** o botão direito sempre cola; colar várias linhas espera o prompt antes da linha seguinte; abrir, trocar e fechar abas sem piscar; menu simples na lista de terminais.
- **Serviços:** coluna de informações (situação, endereços para conectar, contadores e últimas conexões); as janelas dos servidores abrem também na segunda vez.
- **Mais leve e organizado:** pasta do app arrumada (dados, logs e backups separados), notas com botão Salvar e janelas e menus abrindo mais rápido.

</details>

[Ver a publicação da v3.1.121](https://github.com/Dorflex-DD/TCPDesk-releases/releases/tag/v3.1.121).

## Uso por assistente (MCP)

A partir da v3.1.114, o TCPDesk tem um servidor MCP local. Um assistente com suporte a MCP, no mesmo computador, usa o TCPDesk sem abrir janela, mesmo com o programa fechado.

| | |
|---|---|
| **Cadastro** | Consultar, criar e editar cofres, pastas, equipamentos, credenciais e Socks. Pastas, equipamentos, credenciais e Socks excluídos vão para a Lixeira. |
| **Equipamentos** | Testar a conexão, executar comandos por SSH ou Telnet em um ou vários, manter uma sessão aberta e coletar as respostas em arquivos. |
| **Arquivos** | Baixar e enviar por SFTP, SCP e FTP. FTPS ainda não foi testado. |
| **Histórico** | Guardar e comparar a configuração dos equipamentos e ler os logs. |
| **Rede** | Calculadora de IP, varredura, monitor de IPs, SNMP, inventário, teste HTTP e certificados. |
| **Serviços** | TFTP, Syslog, SNMP Trap, NTP, Socks, Proxy HTTP/HTTPS, encaminhamento de portas e túneis SSH. Ficam ligados só enquanto o assistente está aberto. |

As ferramentas e os serviços opcionais precisam estar instalados. Se faltar um, o assistente diz qual é e pergunta antes de instalar.

### Ligar e configurar

1. Abra **Configurações › Serviços e ferramentas › Ferramentas** e ligue **Uso por assistente (MCP)**. Se o TCPDesk já foi aberto ou já tem cadastro, a opção vem desligada. Em uma pasta nova, o assistente pode criar o primeiro cadastro, e ela já fica ligada.
2. No mesmo lugar, clique em **Copiar comando**, **Copiar TOML** ou **Copiar JSON** e cole na configuração do assistente.
3. Abra uma conversa nova no assistente e peça a situação do TCPDesk.

Exemplo em JSON:

```json
{
  "mcpServers": {
    "tcpdesk": {
      "command": "C:\\TCPDesk\\tcpdesk.exe",
      "args": ["mcp"]
    }
  }
}
```

Exemplo em TOML:

```toml
[mcp_servers.tcpdesk]
command = "C:\\TCPDesk\\tcpdesk.exe"
args = ["mcp"]
tool_timeout_sec = 900
```

O caminho do programa faz parte da configuração. Se mudar a pasta de lugar, copie de novo.

### Senhas, confirmação e registro

- **Senhas.** As salvas no TCPDesk nunca vão na conversa. Para digitar uma, use o TCPDesk ou, com ele fechado, o terminal: `tcpdesk.exe mcp-senha <cofre> <credencial>`. Notas, macros, comandos e respostas dos equipamentos podem conter senhas: o programa esconde as que reconhece, não todas.
- **Confirmação.** O que altera ou exclui mostra um resumo e espera o seu sim na conversa. Consultas e itens novos do cadastro, em geral, não pedem. Quem pergunta é o assistente: use um em que você confia.
- **Cofres.** Em cada um, escolha **Acesso completo**, **Só consulta** ou **Bloqueado**. Desligar o uso por assistente ou mudar um cofre vale na hora, até no meio de uma tarefa. O que já foi enviado ao equipamento não volta.
- **Respostas.** O que os equipamentos respondem vai para o assistente. Em equipamento de cliente, use só com autorização.
- **Registro.** O que o assistente faz fica em um log na pasta `diagnosticos` do programa, sem as senhas salvas e sem as respostas dos equipamentos. Senha escrita em um comando é escondida nos formatos mais comuns, não em todos.
- **Programa aberto.** Com o TCPDesk aberto, o assistente consulta o cadastro, mas só a tela altera.

### O que continua só pela tela

- **Conexões.** RDP, VNC, navegador, serial e console.
- **Arquivos.** WebDAV, S3, SMB e a edição de arquivos no equipamento.
- **Senhas.** Pôr ou trocar chaves privadas, cadastrar e ver códigos OTP e configurar o Shadowsocks. Digitar ou trocar a senha de uma credencial, só na tela ou no terminal, com `mcp-senha`; a de um Socks, só na tela.
- **Cadastro.** Restaurar backup, fazer backup com senha-mestra, excluir cofre, esvaziar a Lixeira e criar ou editar notas.
- **Servidores.** FTP, SFTP, HTTP, SSH, SNMP, Console e Túnel TLS, entre outros.
- **Outros.** Snapshot agendado, inventário por REST, certificados com CA ou .pfx, saída global do Socks e atualização do TCPDesk.

Esta é a primeira versão do recurso. Comece por consultas e confira o resultado antes de alterar equipamentos em uso.

## Galeria

<table>
  <tr>
    <td width="50%" align="center">
      <img src="imagens/01-moderno-escuro.png" alt="Visual Moderno escuro" width="100%"><br>
      <sub><b>Moderno · escuro</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="imagens/02-moderno-claro.png" alt="Visual Moderno claro" width="100%"><br>
      <sub><b>Moderno · claro</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="imagens/03-windows-7.png" alt="Visual Windows 7 Normal" width="100%"><br>
      <sub><b>Windows 7 Normal</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="imagens/04-windows-7-classico.png" alt="Visual Windows 7 Clássico" width="100%"><br>
      <sub><b>Windows 7 Clássico</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="imagens/05-execucao-em-massa.png" alt="Execução em massa" width="100%"><br>
      <sub><b>Execução em massa</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="imagens/06-enviar-em-lote-limpar.png" alt="Enviar em lote com o menu Limpar" width="100%"><br>
      <sub><b>Enviar em lote, com o novo Limpar ▾</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="imagens/07-propriedades-da-pasta.png" alt="Propriedades da pasta" width="100%"><br>
      <sub><b>Propriedades da pasta</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="imagens/08-configuracoes-aparencia.png" alt="Configurações, página Aparência" width="100%"><br>
      <sub><b>Configurações › Aparência</b></sub>
    </td>
  </tr>
</table>

<sub>Todas as imagens usam dados fictícios.</sub>

## Baixar e instalar

Use Windows 10 ou 11 de 64 bits com o **.NET Desktop Runtime 11 x64** instalado.

1. Baixe o **portátil (.zip)** na [página da v3.1.121](https://github.com/Dorflex-DD/TCPDesk-releases/releases/tag/v3.1.121): `TCPDesk_v3.1.121_executavel_sem-runtime.zip`.
2. Extraia numa pasta e abra o `tcpdesk.exe`. Os dados ficam dentro da pasta do app.

### Instalar ou remover módulos

1. Abra **Configurações › Geral › Serviços e ferramentas** e escolha **Ferramentas** ou **Serviços**.
2. Clique em **Instalar** ao lado de cada item desejado. O TCPDesk baixa o pacote e verifica sua assinatura. Para executar comandos em vários equipamentos, por exemplo, instale **Execução em massa**.
3. Para remover um módulo, feche a ferramenta ou pare o serviço e clique em **Desinstalar** na mesma lista.

## Como atualizar

1. Salve o trabalho e abra **Ajuda › Verificar atualização**.
2. Em **Configurações › Geral › Atualizações**, clique em **Verificar atualização**.
3. Se houver uma versão nova, clique em **Baixar e instalar**. O TCPDesk verifica o pacote, faz uma cópia de segurança e reinicia.
4. Ao reabrir, o TCPDesk verifica os módulos com **Atualização automática** ligada. Para atualizar manualmente os módulos escolhidos nas duas abas, abra **Configurações › Geral › Serviços e ferramentas** e clique em **Atualizar todos**.

Para consultar as atualizações dos módulos, use **Verificar atualizações** nessa mesma tela. Se aparecer **Reabra o TCPDesk**, feche e abra o aplicativo para concluir.

Para voltar à versão anterior do aplicativo, abra **Configurações › Geral › Atualizações** e confirme o retorno à versão indicada, se disponível.

Cada versão traz `SHA256.txt` e `SHA256.txt.sig` para conferir os arquivos. Também no GitLab: [fabioffg/TCPDesk](https://gitlab.com/fabioffg/TCPDesk).

---

<a id="english"></a>

## English

**TCPDesk v3.1.121** manages SSH, Telnet, serial and RDP sessions in tabs on Windows. Install tools for bulk commands and batch file transfers as needed. In **Settings › Appearance**, switch between Modern (light or dark), Windows 7 and Windows 7 Classic.

Choose from 21 tools and 18 services in **Settings › General › Services and tools**. Hover over a name or icon to see what each module does. In **Settings › Backup**, you can enable a backup on the first launch of the day and choose how many to keep. The default is five.

### What's new in v3.1.121

- **Use by an assistant (MCP).** In English, answers, confirmation requests and tool explanations are now in English. Tool names do not change.
- **Files and logs.** In English, the exported run JSON, new log entries and new file names are now also in English. If your own script reads this JSON, update the field names.
- **Servers and errors.** In English, the replies from the FTP, SFTP, SCP, HTTP and TFTP servers, the network Console notices and the Windows error messages are now in English.
- **Names you gave.** In English, the names of your devices, folders, vaults, macros and credentials stay exactly as you wrote them. Before, a device named "Servidor" could appear as "Server", even in Command templates and in exported files. Compare always opens the session you picked.

### What's new in v3.1.120

- **Bulk run.** In English, failure, timeout and retry notices are now in English on screen, in Copy, and in the TXT, ZIP and log files. Retry failures keeps working the same way.
- **Files and copies.** In English, what the program writes in History, comparison, IP Monitor, SNMP, Collection and session import is now also in English, in Copy, CSV and HTML.
- **Screens and notices.** In English, more than 200 missing texts are now translated, such as the closing question, the open and save dialogs, the icon near the clock and the error messages.

### What's new in v3.1.119

- **Device details.** In English, each device's details in SNMP/API Collection are now fully in English, on screen, in Copy and in the TXT file. The CSV, the JSON and the data read from the device do not change.
- **Logs and saved outputs.** In English, what the program writes in log files (execution, terminal and browser), in the daily summary and at the beginning of outputs saved as TXT and ZIP is now in English. The history still opens logs written in Portuguese.
- **Windows errors.** In English, 40 more Windows error messages are now translated.

### What's new in v3.1.118

- **Bulk execution.** In English, the Connection heading of the Result table now shows in full.
- **Bulk execution.** In a small window, Export no longer disappears next to Copy errors. When space is short, the Result actions move to the next line.
- **Compare logs.** The last visible line on each side now shows in full at any window size.

### What's new in v3.1.117

- **English.** Inventory errors, the reasons under Latest on the server screens and the notices the program adds at the end of the device output now show in English.
- **English.** Network Console now has a single name in the menu, the windows and the hints.
- **Bulk execution.** A failure to resolve the device name no longer shows as Timed out.

### What's new in v3.1.116

- **Settings.** Back up creates the file again, and Restore works again with a password-protected backup. Before, Back up on this screen failed. Check that the backups you made there exist.
- **Arrange This Vault.** If the records change while the window is open, nothing is applied and the program asks you to open it again.
- **Archive logs.** The screen is locked while compressing, so the same logs are not compressed twice.
- **OTP.** When adding one, the code and the seconds now update on their own.
- **HTTP Server and HTTP Test.** An empty or invalid published folder and an invalid Content-Type now say what to fix.
- **Small windows and 125% or 150% scale.** Lists, buttons and text show in full in Properties, New Vault, IP Calculator, Find on Network, Repeater, Compare Logs, Command templates, Macros and the servers.
- **SSH key changed.** The window opens with both keys in full at larger scales too.
- **Servers and automatic backup.** On/off options use the same switch as the other screens.
- **English.** Text, notices and results that still showed in Portuguese have been translated.

### What's new in v3.1.115

- **Runs.** The Clear history button shows again, next to Open Result, and Close fits in full in a small window.
- **Bulk execution.** The summary next to Options takes up to two lines. Hover over it to see everything.
- **Bulk execution.** In Output per Device, hover over a cut-off address to see the full address.
- **Terminal.** With two terminals side by side at 125% or 150% scale, the Find field shows in full, without touching the bottom edge.
- **Settings.** In a tab, in a small window, buttons and fields are no longer cut off on the right. At 150%, Revert to prior version and Restore Settings show their full text.
- **Main window.** The small ribbon icons change size along with the scale, without reopening the program.
- **SSH Tunnels.** With an empty list and a small window, the table scrolls sideways to the last column.
- **Socks and Proxy servers.** In a small window, a long footer message ends with an ellipsis, and the full text shows when you hover over it.

### What's new in v3.1.114

- **Use by an assistant (MCP).** An assistant that supports MCP, on this computer, uses TCPDesk without opening a window, even when it is closed. It adds and reads devices, runs commands, transfers files and uses the network tools and some services.
- **How to turn it on.** If TCPDesk has already been opened or already has entries, the option starts turned off. Turn it on in **Settings › Services and tools › Tools**, copy the configuration for the assistant and choose what it can do in each vault.
- **Passwords and confirmation.** Passwords saved in TCPDesk never go in the conversation; notes, macros, commands and device responses may contain passwords. Whatever changes or deletes asks for confirmation, and what the assistant does is logged. Turning it off takes effect right away, even in the middle of a task.
- **Only on the screen.** RDP, VNC, browser, serial, WebDAV, S3, OTP codes, restoring a backup and some servers are still only on the screen. This is the first version of this feature: start with queries and check the result.
- **Screens.** Every screen that opens in a tab, except the terminal, starts at the same point, at the same distance from the edge and the tabs. In a small window, the buttons stay within reach.
- **Connections.** Turning on, at the same time and for the first time, two services that use the TCPDesk certificate or SSH key no longer fails.
- **Terminal.** Find in the output also highlights the address, and the link tooltip shows the address before the name. With two terminals side by side, the protocol shows in the bar again.
- **Main window.** The Colors and Zoom menus no longer go past the edge at 150% scale, and the Inspector button and the tab list arrow show in full. The list reopens right after it is closed.
- **Settings.** The Copy and paste page no longer freezes the program in the Windows 7 style at 150% scale, and Cancel now undoes the changes the first time too.
- **Appearance.** Tables no longer have alternating rows, the empty tree shows what to do and, in the English version, text that still appeared in Portuguese was translated.
- **Memory.** The credential, OTP and Socks windows are released after they are closed.
- **Certificates.** **View Details** and **Convert Certificate** now open .p7b files. If the file has more than one certificate, **View Details** shows all of them.

### What's new in v3.1.113

- **Tabs.** The two tab rows now touch, with no white space between them, in Terminals, Services and Tools. This leaves more height for the content.
- **Undo import.** When two backups have the same date, it restores the last one created.

### What's new in v3.1.112

- **Bulk execution.** Scrolling in Devices, Commands per device and Results is light, even with many devices. In Results, right-clicking a device copies its output or only its errors.
- **Stop.** In bulk execution and batches, the button responds right away and no longer holds the screen.
- **Certificates.** With FTPS, WebDAVS and S3, when the server certificate is unknown or has changed, TCPDesk shows its fingerprint and asks before connecting. This applies to Files, Batch upload and Batch download.
- **Narrow windows.** In New Socks, New credential and New OTP, the buttons move to the next line and are fully visible.

### What's new in v3.1.111

- **New device.** The New Folder link next to the Folder field creates the folder right there and selects it. Adding devices no longer checks what you typed or shows errors. Name comes before the address.
- **Setup and import.** A port typed with the address goes to the Port field. The same IP with different ports is added as separate devices, each with its own password. Lists with folder, IP and name put each value in the right place.
- **Tabs.** A thin line and a small gap separate the two rows. The corners and the colored line of the selected tab are fully visible.
- **Ribbon.** The Dashboard home icon is larger and centered in its group.
- **Terminals.** The right-click menu in the sidebar terminal list now matches the size of the list.
- **Diagnostics.** The Diagnostics screen was removed from the Tools menu and from the program. Log history is still in the terminal's Tools menu.

### What's new in v3.1.110

- **Mass execution.** The screen no longer freezes or shakes when Windows display scaling is 125%, 150%, or 175%. The problem started in v3.1.105. In the Commands field, fast mouse wheel turns are no longer lost.
- **Tabs.** Tabs overlap again, like a file folder. The selected tab sits in front and casts a shadow over its neighbors, and the tabs behind are gray.
- **Where it applies.** The top row, terminals, open screens and the IP Calculator, in the light and dark themes and in the Windows 7 style. The name and the × stay clear.
- **Dashboard.** The home button is always first on every ribbon tab, in the same place. Icons, names and margins line up across the ribbon and tabs.
- **Batch.** Batch upload and download follow the Mass execution look: lists stand out on the gray background, titles and filters have icons, and everything starts at the same edge.
- **Repeater.** From Tools, it opens in front of the terminal and lets you choose an open SSH device or open one from the vault. Start is enabled only when the connection is ready.
- **Terminals.** When you close the Repeater or other tools opened from the terminal, the Terminals tab stays selected.

### What's new in v3.1.109

- **Batch upload.** SCP marks a file as written only after checking it. In automatic mode, a rejected password is not tried again over another protocol, and an existing file is overwritten only if **Overwrite** is selected.
- **Batch download.** Repeating an interrupted download continues the same partial file.
- **Mass execution.** **Repeat failures** sends each device its own commands. **Run only this device** warns you when it has no commands.
- **Terminals.** **Esc** cancels the connection in the Terminal window. A Telnet session closed by the device shows as disconnected. Docking a tab brings back the window that was hidden near the clock.
- **Backup.** After Windows is reinstalled, restoring asks for the backup password to recover credentials. Exporting without passwords also removes the local server passwords.
- **Import.** Imported Socks entries keep the correct credential and hop.
- **Servers.** The SSH Server listens on the chosen address, and FTP does not allow renaming when changes are turned off. The network Console accepts a self-signed certificate only with a confirmed access code.
- **Modules.** **Change alert** works when installed on its own and ignores paging marks. **Update all** continues with the other modules when one fails and uses the Windows proxy. **Open files** tells you when the module is not installed.

### What's new in v3.1.108

- **Automatic updates.** Updates are on by default for **Services** and **Tools**. TCPDesk keeps any preferences you already set for each tab.
- **Your modules.** At startup, TCPDesk checks installed modules for updates and tries to restore any missing modules you previously selected. It respects each tab’s update setting and leaves unselected modules uninstalled.
- **Update all.** The button stays enabled during a check. If you click it while TCPDesk is checking packages, the update starts when the check finishes. Repeated clicks count as one request.

### What's new in v3.1.107

- **39 optional modules.** Each tool and service has its own package. The portable app still includes terminals and a vault for devices, credentials, notes, macros, OTP codes and proxy profiles.
- **Files.** **Open Files**, **Send in batch** and **Batch Download** are separate modules. Once installed, their shortcuts appear under **Tools**. **Send in batch** replaces the previous Simultaneous upload entry.
- **Menus and favorites.** Uninstalling a module hides its ribbon buttons, right-click actions and favorites. Reinstall it to restore favorites in their saved order. The command validator has been removed.
- **Certificates.** Connections still verify TLS certificates without this optional tool. **HTTP Test** and **SNMP/API Collection** require a trusted certificate for HTTPS connections.
- **Webhook.** The tooltip now explains what the service sends when a Bulk Execution run has errors. When active, the service sends counts of devices, failures and rejected commands to the configured HTTPS destination.

### What's new in v3.1.106

- Right-click tools and services to pin them to Favorites on Home. Returning to Tools keeps your current ribbon selection.
- Simultaneous upload in Services and tools opens batch upload. Check devices and right-click to add files. Start still sends to all destinations in the batch.
- Batch upload and download now leave more room for lists while keeping text and button sizes.
- Console, FTP and SFTP buttons and IP Monitor thresholds now match the height of adjacent fields.

### What's new in v3.1.105

- In the terminal menu, the Tools used while watching the device open in a window instead of covering the whole screen: Repeat command, Monitor, Diagnostics, SNMP Client, HTTP Test, Check Certificate, Log History and Device summary. The Dock button turns the window into a tab.
- In the Bulk Execution result, double-clicking a row opens the device terminal and Enter expands the output.
- In Copy errors, the Grouped report no longer merges different commands that are shown as hidden.
- Closed terminals release the memory they were using.
- When pasting multiple lines, the terminal waits for the prompt after ping and traceroute before sending the next command.
- Password-based servers require explicit credentials. Saved passwords must be readable. New configurations use the loopback address. Socks4 and Socks4a servers only accept local connections.
- In Bulk Execution, the lists and the editor scroll separately. The address stays visible when scrolling sideways and the counters sit closer together.
- When copying the running configuration to startup, the Dell save prompt (y/n) accepts an explicit reply on the next line. Without a reply, the run reports the pending confirmation.

### What's new in v3.1.104

- In Batch execution, Copy errors now offers Grouped and Detailed reports. Grouped combines matching responses to the same command and counts the affected devices.
- Both formats list each rejected command with the address, device name and Global line number when available. IP addresses are also sorted numerically in the error tooltip.
- Fixed the Sort by name icon in the session tree menu.

### What's new in v3.1.103

- In Bulk Execution, a command rejected by the device appears as "with errors", with the command under Reason, and counts as a failure. The row used to show ok.
- Bulk Execution notices right away when a device closes the connection. A sequence ending in exit no longer waits for the time limit, and a drop before the first command appears as a failure.
- Over Telnet, the user name and password are sent when the device asks for them. A slow login no longer loses the password.
- An unexpected failure on one device does not stop the others in the run.
- Change alerts finds the query command each device accepts, shows the reason when a check fails and records the first check as Reference created.
- In Change alerts, the header checkbox selects all devices and the table fills the window width. The SSH key notice no longer counts as a change.

### What's new in v3.1.102

- Batch uploads and downloads show the total volume before starting. During transfers, the combined speed and estimated time remaining appear together automatically.
- Estimates account for queued files and the slowest destination. Each device still shows its own transfer speed.
- Under Services, Change alerts checks selected SSH devices using show running-config. Compare, copy and acknowledge changes using protected history.

### What's new in v3.1.101

- The open tabs arrow is centered and fully visible. Device and folder names line up with the favorite star.
- In Terminal settings, the highlighted words label lines up with its field. In batch editing, the links to restore inheritance start in the same column.
- The repeater aligns the session and reading headings and panels. Diagnostics and network search align controls with their labels without enlarging the windows.

### What's new in v3.1.100

- Batch upload and download show each device’s speed and the combined rate of active transfers. When the batch finishes, check the average. Hover over a rate to see it in bits per second.
- In batch upload, hover over the individual files column to see separate lists of device-specific and shared files, with one name per line.
- To apply the same path to every device, enter the common path and press Enter. This also updates edited rows and devices hidden by a filter.
- In batch execution, the empty command field shows how to use @todos, @all and @IP. Hover over the run summary or Copy errors for details. Tooltips hide sensitive commands.
- Column values now line up with their headings in batch execution, upload, download, run history, vault management and Socks credentials.

### What's new in v3.1.99

- In batch upload, import devices from a TXT or CSV file. Choose files for all devices, selected devices or one device using its row button.
- Upload and download columns are closer together. Address, device, protocol, port and credential keep their widths.
- Bulk execution reuses vault lookups. Selecting and removing large groups of devices is faster in batch transfers.
- Session search and opening Properties are faster. Comparing large logs takes less work when scrolling.
- The OTP hint explains when to use your organization’s app for activation or push approval.
- Removing a device from bulk execution updates the device and command lists together.
- The results and Copy errors keep the device name you pasted or edited, even if it is not saved in the vault.

### What's new in v3.1.98

- The session tree avoids measuring off-screen rows when expanding all folders.
- Properties calculates its position before opening when display scaling permits. Search responds sooner.
- Long jumps in logs cancel unnecessary line preparation. Global reuses command blocks to locate errors.

### What's new in v3.1.97

- In bulk execution, Copy errors collects failures by device. Stop on error is off by default.
- Seven new tools let you preview and check commands, analyze interfaces, audit, collect, schedule and compare configurations.
- Five optional services include Syslog, SNMP Trap, NTP, Webhook and Configuration files.

### What's new in v3.1.96

- In bulk execution, paste blocks into the global editor or press Enter after @IP to add devices without duplicating existing entries.
- Removing the last marker for a device removes its automatic entry. Manually added or edited entries and devices with extra commands stay in the list.

### What's new in v3.1.95

- In bulk execution, @all and @todos apply the following commands to every device in the list. Both are case-insensitive. Without markers, global commands still apply to everyone.
- If a device in the list is named all, using @all blocks the run. Use @todos for the entire list or @ followed by the IP address for one device.

### What's new in v3.1.94

- In bulk execution, start a device block with @ followed by its IP address on a separate line. Use @todos to resume commands for the entire list.
- Preview each device's sequence with extra commands shown separately. Unknown or ambiguous targets block the run.

### What's new in v3.1.93

- Settings buttons now align on the right in Copy and paste, Updates, Backup, Advanced and Session tree.
- The paste interval and line count fields line up in both tabs and detached windows without enlarging controls.

### What's new in v3.1.92

- The main window reuses theme colors and avoids two extra passes over its controls at startup.
- Large logs prepare upcoming lines and search highlights while idle and reuse scrolling panels in synchronized comparisons.

### What's new in v3.1.91

- The main window can appear before the notification area icon is ready. Starting minimized still prepares the icon immediately.
- Large log comparisons reserve space for rows and synchronize scrollbar jumps before layout.

### What's new in v3.1.90

- Large log comparisons reuse matching lines and their formatting on both sides.
- Synchronized scrolling with search highlights allocates less memory.

### What's new in v3.1.89

- Fixed sending SNMPv3 notifications and identifying SNMPv1 alerts in the service.
- Large logs reuse recently viewed lines while scrolling and comparing files.
- Bulk execution uses a bounded work queue and keeps each device's time limits independent.
- Tools and services check installed modules faster and preserve your choices.

### What's new in v3.1.88

- Use Detach in the upper right to open the active tab in a separate window. Tab widths stay the same.
- Docking returns the tab to its original position, even if you close a neighboring tab.
- You can now read Keyboard Shortcuts, What's New and the Terms of Use in tabs or separate windows.
- Fixed a crash when resizing the SOCKS credentials list on displays with fractional scaling.

### What's new in v3.1.87

- In Bulk Execution, the Commands editor now shows six full lines by default at the same font size.
- Line numbers and macro markers stay aligned with the text in the tab, the expanded editor and detached windows.
- Drag the handle below Commands to adjust the height. Double-click the handle to restore six lines.

### What's new in v3.1.86

- In Bulk Execution, use the double arrow next to Macro to expand Commands in the same tab. Press Esc or use the same button to return.
- The editor keeps your selection, changes and undo history. Running commands brings the device list and results back into view.
- The action bar has equal spacing above and below its buttons. Credential, SOCKS, protocol and port labels now match the text size in their fields, including in detached windows.

### What's new in v3.1.85

- Clicking a command keeps the line in place, even with a long script and many devices in the list.
- In Bulk Execution, the mouse wheel scrolls the commands under the pointer. The device column only scrolls when you reach the start or end of the text.

### What's new in v3.1.84

- The address now comes before the device name in lists and forms for adding or editing devices.
- In Bulk Execution, clicking a line in a long script keeps that line in view.
- Select a macro in Commands to run it before the script. The login macro, terminal inventory and custom facts editor options have been removed from the run settings. SNMP/API Collection remains available in Tools.
- Running a single device now uses the timeouts set for the run. Each device gets separate timeouts for connection, login and each command, with a default of 60 seconds each. Time spent in the queue does not count.

### What's new in v3.1.83

- IP Monitor keeps its results table at the minimum height even when the header needs more space. The list still grows with the number of addresses.
- Inventory is now called SNMP/API Collection. Open it from Tools for one device, multiple selected devices or a folder. Review the addresses and click Read to start.
- The context menus for a device, a multiple selection and a folder now share the same width of 256 px at 125% scale.

### What's new in v3.1.82

- Batch uploads and downloads share the same first five columns in the same order and widths. Address comes first, followed by Device, Protocol, Port and Credential.
- Right-clicking a device, a group of devices or a folder shows common actions in the same order. Tools groups bulk execution, uploads, downloads, monitoring and log history.
- Services appears directly below Tools and lists only installed services. The submenu stays hidden when no services are installed.

### What's new in v3.1.81

- Batch uploads and downloads now show a fixed-width Address column first. Device names use the remaining space and the protocol selector displays the full name.
- All vaults show the global Recycle Bin and shared notes. A people icon identifies the Shared vault and its categories.
- Move to Vault moves a linked note to the root of the destination vault and keeps the original folder or device in place. Under Appearance, Sort by name sorts the whole vault.
- Tabs have equal side margins. In IP Monitor, Add selected appends the selected devices to the current list.

### What's new in v3.1.80

- In Bulk Execution, Address comes first and stays the same width across all three lists. Nine result columns keep their widths throughout the run.
- Copy table, Copy outputs and Export are grouped under Results. The action bar has equal spacing above and below the buttons.
- IP Monitor keeps outages and recoveries in its own view. These events no longer affect connection indicators or error alerts in Sessions.
- When you select multiple devices, the menu shows the count next to each action. Use Files for uploads and downloads, and Tools for bulk execution, monitoring and log history.

### What's new in v3.1.79

- In Bulk Execution, open Run options to set separate timeouts for connection, login and first prompt, and each command.
- Each timeout defaults to 60 seconds. Choose from 5 to 900 seconds per stage, including 90 seconds, for the next run.
- The login timer starts when the device first responds. Each command gets its own timer.

### What's new in v3.1.78

- In Sessions, separate saved names or IP addresses with commas or spaces and press Enter to open matching devices. Each entry opens once.
- The green dot indicates a connected terminal. Clearing alerts removes red dots from devices and folders until another outage.
- IP Monitor shows the full list with one vertical scrollbar, fixed column widths and unclipped status dots.

### What's new in v3.1.77

- In bulk execution, each device has 30 seconds to respond. The first response starts a separate 30-second window for login and the prompt.
- In Bulk execution, open Options to set the time limit per command for the next run. The default is 60 seconds, with choices from 5 to 900 seconds.
- When time runs out, the sequence stops only on that device. Partial output remains available and the command is not sent again automatically.
- The Address column keeps a fixed width for a full IPv4 address when you add devices or resize the list.
- SSH hop arrows are thinner on the tab and in the footer.
- Docked workspaces use the theme background again without white margins. You can still detach tabs.

### What's new in v3.1.76

- The IP field in the terminal footer now has a fixed width. Copy all and Clear stay in place as addresses change and SSH hops start or end.
- Hover over the address to see the protocol and full destination on one line. Only nonstandard ports are shown. Click to copy the full address.
- When no notes are moved, the message fits on screen. Hover over it to see why.
- Diagnostics now correctly record when Settings tabs open.

### What's new in v3.1.75

- The Copy all button in the status bar copies the full terminal output even after multiple SSH hops. Click the address to copy the current IP.
- Right-click Terminals and open Terminal output to copy all outputs or save them in one TXT file or a separate TXT file per tab.
- Tabs display long names up to the width of the tab strip and keep icons aligned when switching terminals.
- During an SSH hop, the same curved arrow marks the current name in the tab and the current address in the status bar.
- The Copy menu now includes Password. This option is disabled during SSH hops to protect the original session's credentials.
- Selection was removed from the Copy menu. Copy on selection and Ctrl+Shift+C remain available.

### What's new in v3.1.74

- The terminal tracks multiple SSH hops. A curved arrow marks the current destination in the tab, and the copy button uses that device's address.
- Terminal tooltips show the name and address in lowercase, with the shortcut to open the session on the next line.
- When pasting a multiline banner, the terminal sends the text up to the delimiter and continues with the remaining commands.
- In Bulk execution, Edit groups list and execution settings. Save device opens an existing record or lets you add only new devices from the selection.
- The Recycle Bin in Shared lists deleted items from all vaults. Filter by vault to check where each item came from.
- Notes keep your draft if saving fails and respect your choice to save or discard changes when closing.

### What's new in v3.1.73

- In Bulk execution, clearing results, clearing everything or removing rows clears the corresponding alerts from the Errors counter. Terminal and IP Monitor failures remain visible.
- If the Errors filter is open and the last alert is cleared, the list returns to All.
- Terminal paste continues when the switch shortens its name in configuration mode and restores its full name on exit.
- For blocks containing queries, Fast mode reduces the pause between commands while still waiting for the prompt.

### What's new in v3.1.72

- In Bulk execution, paste one device per line as IP (name), location. The location is excluded from the target list.
- The list shows the address first and the name second, using your uppercase, lowercase or original spelling preference. The missing credentials message also shows the IP before the name.
- Right-click to edit an IP and name in the list only or review one or more selected new devices before saving them.

### What's new in v3.1.71

- Terminal tabs and devices now share the Tools menu. Repeat a command in a connected SSH session or open an available tool for the selected address.
- Add addresses to IP Monitor, SNMP Client and Bulk execution without losing earlier entries or adding duplicates.
- The tab menu is more compact. Ctrl+F still opens search and selecting text still copies it automatically.
- Right-click Errors to clear alerts for the current vault while keeping its history. New failures still appear.

### What's new in v3.1.70

- In Bulk execution, paste lists in Name (IP) format. The address in parentheses identifies each device.
- Use checkboxes or select rows with Ctrl and Shift to remove multiple devices from the list without deleting saved entries.
- Double-click a row to open a connection to that device.
- When pasting a sequence with show, sh or display in one terminal, TCPDesk handles the --More-- pause and waits for the prompt before sending the next command.
- The terminal bar shows the port only when it differs from the protocol default.

### What's new in v3.1.69

- Tools and services open in tabs. Right-click a tab to detach it and use Dock to bring it back.
- Right-click Tools and choose Close all… to close the group with one confirmation while keeping terminals and services open.
- Hover over a terminal tab to see its name and IP address or hostname.
- Notes, Properties and Settings shortcuts open directly to the requested section.
- When closing the window with open terminals, keep them open, close them all or cancel.

### What's new in v3.1.68

- Services and Tools now show installed versions and separate update controls. Smaller controls keep their size.
- Notes show their location. Open them from the vault or folder icon. Moving a note to another vault now updates its location.
- Equipment properties show the source of inherited credentials and make manual sign-in easier to find. The tree flags unavailable passwords.
- Search, notes and destination lists follow the selected name case. IPv4 input checks are more consistent.
- Shortcuts follow the accent color. Fixed the tray menu shadow and the extra border on the first tool tab.

### What's new in v3.1.67

- Services and Tools can now receive fixes in two independent packages. TCPDesk keeps your enabled items and applies compatible packages on the next launch.
- For manual installation, place TCPDesk.Servicos.zip or TCPDesk.Ferramentas.zip in dados/pacotes without extracting it. Only use signed packages for this build.
- To enable automatic checks, create dados/pacotes/automatico.txt with Servicos or Ferramentas, one per line. TCPDesk checks groups with installed items when checking for updates.
- If startup fails before confirmation, the previous version is restored on the next launch.

### What's new in v3.1.66

- In Sessions, right-clicking a selected folder or device keeps the group highlighted and opens the menu for the entire selection. This includes mixed Ctrl selections and Shift ranges.
- Right-clicking an item outside the group targets only that item.
- Security update for reading YAML variables in command templates.

### What's new in v3.1.65

- The toolbar now has equal left and right margins across all menus, including Help. Its height is unchanged.
- The Dashboard tab aligns with the workspace edge at startup and when switching tabs.

### What's new in v3.1.64

- In Logs, scrolling large comparisons is faster with search and synchronized scrolling enabled. Both sides move in the same update and each line reuses its search highlight positions.

### What's new in v3.1.63

- Logs and Compare logs use terminal colors for commands, numbers, IP addresses and other values. Differences remain highlighted.
- Large logs scroll faster. Compare logs reads files and prepares large comparisons in the background.
- In Compare logs, choose Single log, a date and a time or Full day. Copy all and Save log use the full contents of each side even when only differences are shown.
- In Logs, Save log writes the full contents. Selecting a blank line no longer produces an empty file when saving a full day.
- In batch runs, each session has up to 10 seconds to connect and reach the first prompt. SSH and Telnet share this limit in AUTO mode. A failure frees the slot without an automatic retry. Commands keep their own timeouts.

### What's new in v3.1.62

- The selected tab has its highlighted background back in both rows, along with the subtle shadow and top line.
- The last terminal tab is more compact. At 125% scaling, the space after the × decreased from 16 to 9 px.
- The dashboard scrollbar now sits on the right edge. The button to show or hide Actions is centered vertically in the tab row.
- The ribbon height increased from 105 to 110 px at 125% scaling for more space between commands.

### What's new in v3.1.61

- Both tab rows now have the same height. A subtle shadow and a colored line along the top mark the selected tab in each row.
- The toolbar is more compact. At 125% scaling, its height dropped from 125 to 105 px, leaving more room for the terminal.
- In Logs, choose a day and then a time. Open a .log, .txt or .gz file on either side to compare it with your history.
- Logs use colors for commands, warnings, errors and successes. Large comparisons run in the background and render only visible lines.
- Diagnostics keeps each query's results and fields while the window is open. New queries, FortiGate debug options and separate buttons for copying commands and output are available.
- The command repeater grows and shrinks with the command list. The Templates button has been removed from this window and the repeat and automatic paging options have been removed from the terminal context menu.
- Help queries ending in ? now repeat when the device clears the line without redrawing the prompt.

### What's new in v3.1.60

- The selected tab extends upward to align with the top of Sessions. The terminal stays at the same height.
- The gap between Sessions and the terminal is now 2 px. The wider drag area makes it easy to resize the panel.

### What's new in v3.1.59

- Repeat a command or a sequence in the SSH tab. Choose the interval and number of cycles, automatically advance past --More-- prompts, and press Enter to stop repeating.
- Both tab rows take up less space and keep labels aligned as you switch sessions.

### What's new in v3.1.58

- With Console Remoto 2.0.12, the first approval lets you reconnect in the same TCPDesk session, even after stopping and starting the server.
- Closing Console Remoto or changing the device list revokes approval. The access code and TLS connection are still required.

Update both applications. [Get Console Remoto 2.0.12](https://github.com/Dorflex-DD/ConsoleRemoto-releases/releases/tag/v2.0.12).

### What's new in v3.1.57

- General groups SSH, Telnet, HTTP, HTTPS and RDP ports for folders and devices. Open with groups options for launching multiple actions together.
- In the terminal, Ctrl+Shift+C copies the selection, Ctrl+Shift+A copies all text, Ctrl+Shift+I copies the address and Ctrl+Shift+U copies the username. Ctrl+C still interrupts the command.
- SSH tunnels now appears just below Files in SSH sessions when the module is installed.

### What's new in v3.1.56

- Disabled menu items now say why: Selection on the tab menu, Close the disconnected ones and Close All.
- (Root) translated in New Device in English, and old screen tests reviewed.

### What's new in v3.1.55

- Tidier screens: list entry with Name before the address, servers' root folder without overlapping text, permission switches together, footers and labels fixed, Open sessions panel as wide as the others.
- Connect with menu with an icon on More options, back tabs' × fully drawn and work windows opening with one layout pass less.

### What's new in v3.1.54

- Engine with the SSH, database, ZIP and cryptography libraries on their new versions; old security advisories resolved.
- Stopping an SNMP bulk run right at the start no longer queries the first device.

### What's new in v3.1.53

- Telnet: a negotiation command split across two packets is no longer lost or shown as stray characters.
- The vault selector arrow always opens the list again. Libraries and engine updated with the latest fixes.

### What's new in v3.1.52

- In an RDP tab opened through Remote Console, choose Share screen to show your screen to the person at the Console. Only what is inside the RDP window is sent.
- Stopping, switching tabs or disconnecting ends the view immediately. SSH and Telnet terminals keep sharing text as before.

### What's new in v3.1.51

- Choose Edit ports… under Connect with to set SSH, Telnet, HTTP, HTTPS and RDP ports for a folder or device.
- Device settings take priority. The selection menu shows “Mixed” for different ports. Shortcuts are grouped under More options.
- Terminal tabs and the terminal list follow the name shown in Sessions and keep manually renamed titles.

### What's new in v3.1.50

- Choosing SSH or Telnet in Connect with brings Terminals to the front and selects the new tab.
- When you select multiple devices, sessions open in terminal tabs. For websites, the connection uses the hostname without the page path.
- Choosing no credentials or the device credentials also brings the terminal tab to the front.

### What's new in v3.1.49

- Name a single device without editing its IP address or URL. You can still add more devices to the list.
- On narrow windows, the dashboard shows information just below the compact summary without a blank strip.
- For websites, Enter opens the saved URL and Connect with lets you choose SSH, Telnet, HTTP, HTTPS or RDP. New website entries keep the selected credential.

### What's new in v3.1.48

- In the terminal, drag with Alt to select a column or with Ctrl to combine separate ranges. Use Alt + Shift + arrow keys to adjust the block.
- Double-click to select just the IP address, even next to a port or subnet mask. Triple-click to select the entire line.
- Right-click selected text to copy IP addresses, copy unique lines, copy as a table or highlight a word. With Bulk execution installed, prepare a target list for review before starting.

### What's new in v3.1.47

- The terminal toolbar starts with the protocol, followed by the address and port. In narrow windows the actions move to a second row.
- In CONSOLE, enter the access code in its own field or paste the full address with the code. In TLS Tunnel, open Username and password to sign in to the server.
- Selecting SERIAL shows the COM port and speed and hides the network controls.

### What's new in v3.1.46

- In a Serial, SSH or Telnet tab through Remote Console, select Share terminal to show the client new text from that point on. Requires a compatible client.
- Stop sharing from the menu or footer. Sharing starts off on every connection. Stop before displaying confidential information.
- TCPDesk reduces repeated reads at startup and when accessing vaults. The session tree, terminal search and history also use fewer resources.

### What's new in v3.1.45

- TCPDesk checks GitHub for updates first. If the site is slow, fails or reports no newer version, the app also checks GitLab.
- If the connection fails or no data arrives for 30 seconds during a download, TCPDesk tries the other site and verifies the signature and package contents again.
- If neither site returns a valid version, the diagnostic log records both attempts, including timeouts.

<details>
<summary>Previous releases</summary>

### What's new in v3.1.44

- When TCPDesk starts, it loads Favorites, Recent, Open Sessions and Saved Groups only when you open those panels.
- Idle SSH terminals use fewer resources. Batch execution detects prompts and pagination pauses as they arrive and still checks that each response is complete.
- The SFTP server uses less memory during file transfers. For individual and batch uploads, TCPDesk verifies the file size with one fewer request.

### What's new in v3.1.43

- In Compare Logs, choose the client or vault, then the period, then the device. Searching by IP or host name only shows devices with logs in the selected period.
- Both sides start with All vaults and Today. Choose All days to combine the device's logs in chronological order or Single log to open one record.
- Changing the period keeps the selected device if it has logs in the new date range. The other side of the comparison stays unchanged.

### What's new in v3.1.42

- In Commands per Device, the Device heading fits even at 80% zoom. You can still resize the column.
- Under Network and ports in Console Server, the option to listen on all interfaces fits the field. Hover over it for the full description.
- In Convert to Vault, a shorter description leaves more room for the folder name.
- Keyboard Shortcuts switches to one column when space is tight and back to two when the window is wider. Key combinations stay fully visible.
- In Help › About, the data folder path adjusts to the window width. The Open Folder button stays fully visible even in the classic style at 150% zoom.

### What's new in v3.1.41

- In short windows, scroll to reach the buttons in TCP Port Forwarding and HTTP Test. The Information panel appears below the actions.
- In Add IPs, the protocol and port move to the next line when space is tight. Resizing the window keeps your selections.
- Merge Folders wraps long messages. The buttons stay within reach there, in service properties and in the password generator.
- Session search icons follow the interface scale. Fields and buttons now line up in forms, the Library and server settings.
- In the classic style, switching tabs hides the field borders from the previous tab.
- Network search counts each address once, even when several devices respond at the same time.

### What's new in v3.1.40

- In Sessions, the All, Errors and In use filters keep their position and totals during searches. Results appear below the buttons.
- Copy and paste is now under Settings › Sessions, next to Terminal.
- Diagnostics recognizes more platforms from session text and checks Inventory when needed, without sending commands to identify the device.
- Diagnostics remembers the platform you select for each address. Return to the platform selection prompt to clear this preference.

### What's new in v3.1.39

- Services and tools are now optional and share one package. New installations start with none installed. Updates preserve your choices and previously built-in tools.
- In Compare logs, search by IP or host name in one vault or across all vaults. Compare time periods, use the latest collection only or select an individual log. The selection stays visible.
- With Repeater installed, right-click an SSH tab and choose Repeat command to select just that session.
- In Bulk execution, the Status column fits the displayed text and shrinks when the steps finish.
- PDF report export works again.

### What's new in v3.1.38

- IP Monitor is now under Tools in the Network group. Installation remains optional in Settings.
- Server pages and properties make better use of the available width. Each SNMP version appears once per row.
- Certificates, Shortcuts and Terms of Use now open with a height limit and scrolling. About links to the author's LinkedIn profile.

### What's new in v3.1.37

- In credential properties, General fields match the vault form and shrink in narrow windows. Labels align with their fields.
- Used by now shows column headings, more compact rows and colored dots for each session's status.
- Connection indicators now use the device record to distinguish sessions with identical names.

### What's new in v3.1.36

- Right-click a terminal tab and choose Diagnostics. Follow and filter new messages, open log history and use the SSH queries available for your platform. Diagnostics stays linked to the selected tab.
- Open the Library from Tools or Bulk execution to search 25 commands from five vendors and save your own. Commands are appended for review before you start. Saved templates remain accessible.
- In Bulk execution, selection now spans the entire row in Devices and Results, even when focus moves between tables.

### What's new in v3.1.35

- Batch runs now share a daily folder. The summary lists runs and totals. Each device keeps a separate output file for each run, even when two runs start in the same second.
- Tab dots show active connections in green, refused logins in orange and disconnected sessions in red. The Terminals tab stays green while any connection is active.
- The Status column fits the result text. Template, Variables and Preview use the same font and scaling as Commands.

### What's new in v3.1.34

- In Compare logs, choose a client or vault, device and date on each side. See numbered, color-coded lines, filter differences or jump to the next change.
- New standalone sessions save logs by device under “sem cofre”. Each batch run gets a dated folder under “coletas em massa”. Existing logs stay in place.
- Save a group from the ungrouped terminals menu. A fine line separates selected tree items. Buttons, fields and headings fit better at smaller scales.
- Idle protection now sends a null character every minute by default, including after updating. Turn it off under Settings › Sessions › Terminal. Custom intervals are preserved.
- We reduced the delay between batch commands and updated connection and transfer libraries.

### What's new in v3.1.33

- In Settings › Appearance, compare the three window styles using thumbnails. Cancel restores the previous style.
- In narrow windows, Services moves navigation to the top and keeps your search and current page. In Inventory and the SNMP client, the selection button moves below the field when space is tight.
- In bulk execution, column headers line up with the device rows. Buttons and fields also fit better in tools, file transfers and credential windows.
- New profiles start at 100% scale. Existing profiles keep their selected scale.

### What's new in v3.1.32

- In Tools, bulk execution comes first. The IP calculator and network search now sit side by side in the Network group.
- View now groups commands under Panels, Navigation, Layout, Terminals and Appearance. The Actions button fits within the tab bar.

### What's new in v3.1.31

- In Settings › General › Updates, the buttons to check for updates and roll back to the previous version now appear as soon as you open the page. You no longer need to switch sections to see them.

### What's new in v3.1.30

- The Actions toggle now appears for devices, folders and vaults. It stays hidden on the welcome screen and on summaries without Actions.
- In Backup, the switch and retention selector align with the buttons. Services shows signature status and counts without the package filename.

### What's new in v3.1.29

Click **Download and Install** in the notification or Settings to see progress immediately. You can cancel during the download. TCPDesk verifies the package and backup before installing and restarting.

**Upgrading from v3.1.28 or earlier?** The old confirmation still appears when installing v3.1.29. One-click updates start with your next upgrade.

### What's new in v3.1.28

- Startup cleanup now removes leftover read-only execution and rollback folders while preserving active sessions, data and backups.
- Batch upload and download filters align with the other controls. The icon picker, Open multiple and SNMP client buttons follow the interface scale.

### What's new in v3.1.27

- The system tray menu is more compact, with thin dividers and icons that follow the TCPDesk theme.

### What's new in v3.1.26

- The four counters in the vault overview are more compact and expand to fit longer labels.

### What's new in v3.1.25

- Select Services to view the ribbon. With no services installed, only Configure services is shown. Select that button to open settings.
- Settings › Services uses a more compact list and the standard button height.
- The ribbon loads in stages at startup. Switching terminals and refreshing tab indicators require less work.

### What's new in v3.1.24

- Services stays visible. When no services are installed, select the tab to open settings. Otherwise, select Configure services.
- TCP port forwarding, IP monitoring and SSH tunnels are now optional and available under Services.
- In Settings › Backup, choose whether to back up the database on the first launch of the day and how many daily copies to keep. The default is five. Manual and update backups are kept separately.

### What's new in v3.1.23

- Servers are now optional. New installations and upgrades from versions before 3.1.23 start with no servers installed. Existing settings are preserved.
- Install or uninstall individual servers offline in Settings › Services. The Services tab only shows installed servers.
- Installing a server does not start it. Exiting TCPDesk stops all servers.

### What's new in v3.1.22

- When you close a note, Sessions keeps the same row selected even after the tree refreshes.
- Select a note, credential, macro, OTP or Socks entry to see its name, path and available action in the dashboard. Note contents and passwords stay hidden.
- Press Enter or double-click a selected note to open it.

### What's new in v3.1.21

- In Sessions, use Delete or press Del in the original vault to remove macros, OTP codes and Socks credentials. The app asks for confirmation.
- Deleting a device or folder note clears only the text. The device or folder stays in the vault.
- For shared shortcuts, Stop using in this vault keeps the original. Deleting a macro in its original vault removes its links across all vaults.

### What's new in v3.1.20

- Right-click Terminals to save a group, close disconnected terminals only, or close all terminals after confirmation.
- In Sessions, Ctrl+C copies the password and Ctrl+Shift+C copies the entry. Custom shortcuts are preserved.
- When you scroll to the end of the terminal tab bar, the first full tab now sits next to the left arrow.
- In the Errors filter, an orange dot marks a rejected login.

### What's new in v3.1.19

- Hiding Actions keeps dashboard cards in place at the same size. The space on the right stays reserved until you show Actions again.
- Removed the vertical line between Sessions and the workspace. You can still drag the divider to resize the pane.

### What's new in v3.1.18

- When creating or editing a vault, the General page now matches the alignment and spacing of Folders and devices. Labels have icons and the rows use the page background.
- Hovering over File now shows the same subtle background as the other tabs, without the extra outline.

### What's new in v3.1.17

- You can now click the hint text in an empty field, such as the example in Highlighted words, to start typing.
- In terminal search, clicking the magnifying glass or the empty space inside the field now focuses the search box.

### What's new in v3.1.16

- Search in Sessions now shows vaults by name and items in the current vault. Press Enter in the vault picker to open the first result. All three fields now have matching heights and borders.
- Terminal search marks matches beside the scrollbar. Click a yellow mark to jump to a match. The current match is orange. Click repeatedly to cycle through grouped matches.
- The Clear screen button now shows only the broom icon. Hover over it to see the tooltip.
- Status dots now line up at the bottom corners of folder and session icons. Red appears on the left and a lighter green on the right.

### What's new in v3.1.15

- Mass execution is now also available under Tools, next to Inventory. The Home shortcut opens the same tab and keeps your commands.
- Saved credentials with a password or key no longer require confirmation. In Automatic mode, each device uses its own credentials and the app prompts only for devices without them. You can still choose to be prompted on every run.
- Line numbers now scroll with long lists of commands.
- We fixed the clipped selection checkbox and aligned the device table headings. We removed the divider line between panes while keeping them resizable.

### What's new in v3.1.14

- Separate windows now have an Undo button in the footer. The alert sound has its own setting.
- Table columns now fit their contents. We adjusted spacing, selection colors and status indicators in all four themes.
- We updated the Quick Connect buttons, title bar and keyboard focus indicators.
- Fixed backup cleanup while the app is open. TCPDesk keeps the ten most recent database backups and preserves special safety copies.
- You can now restore the oldest backup even when the folder has reached its limit.

### What's new in v3.1.13

Also includes the changes from 3.1.12, which was never published.

- **Drag with the mouse almost everywhere:** sessions between groups and folders, Favorites, Macros, the Execution list, credentials and SOCKS, terminal tabs and files downloaded from the device; Ctrl+Z or Undo reverts the last step.
- **Command repeater** (Tools › Repeater): repeats a read-only command on the chosen SSH sessions and shows what changed between readings, with an alert; report as PDF, HTML, CSV or Markdown.
- **Command templates with variables**, filled in for each device, with a preview and "Send to Execution".
- **Sessions:** All · Errors · In use filter, with the short reason for each error; red and green dots show errors and connections on folders too; side Inspector in Execution and Terminal.
- **One visual pattern:** tables with 22-high rows, more compact tabs in Modern, a 28-high title bar in every window and a colored main button.
- **"Clear ▾" with Undo** in the network tools, History and Recent; a disabled button explains why in its tooltip.
- **Update with steps and percentage;** on startup, old .bak copies move to backups\anteriores.

### What's new in v3.1.11

- **Execution › Options with everything:** all round settings stay in the menu itself; the "Round settings" window, which repeated the menu, is gone.
- **Paging per Vendor…** is at the end of the Disable paging submenu.
- **Edit application facts…** and **Reset to Default** are in the Options menu.

### What's new in v3.1.10

- **Execution with an Options menu:** "At the Same Time" (1 to 50), the 2nd attempt times and paging adjustable right there; the summary is no longer cut off.
- **Retry Failed:** a new window, split by reason and showing the devices in each group; you choose what to repeat, and a credential is only asked for denied logins.
- **Status with name and color:** the Status column shows the failure name (login denied, no connection, no response, incomplete, failed) with colors per state; the filter is now called "failures".
- **Output per Device:** "Find" in the output highlights every match, shows the count (e.g. 3 of 12) and moves to the next and previous one; the mouse wheel scrolls the table and the output under the pointer.
- **Tables without cuts:** time columns (such as Total) no longer cut off the number, and clicking a cut-off cell no longer scrolls the table sideways.
- **More consistent look:** thin scrolling also in Windows 7 Normal and Classic; blue main button with white text in the dark theme; each color dot shows the color it applies; 14 × 14 check box in New Device and Quick Connect.
- **Lighter:** smaller windows no longer flicker when resized, menus and lists open without a scrolling effect, and Settings open faster the first time.

### What's new in v3.1.9

- **Gray text without odd cuts:** in the Sessions panel, the gray text next to the name (Socks, credentials, macros, notes) ends with "…" at the protocol column and shows the full text on mouse hover.
- **Long folder names:** such as "Shared Sessions", end with "…" before the number at larger scales, with the full name in the tooltip; the OTP number stays aligned.
- **Cleaner app folder:** the update source goes to the control file and the settings backup copy goes to backups\anteriores.

### What's new in v3.1.8

- **Safer updates:** before updating, the app saves a copy of your data in a zip file in the backups folder; if the copy fails, the update does not happen.
- **Previous version in a single zip:** the previous version is kept in a single zip file, also when updating from 1.x versions.
- **Checked go back:** Go back to the previous version checks the author signature before replacing the files, and the data copy it makes is also saved in a zip file.
- **Clean folder:** after updating or going back, no loose control files or empty folders are left behind.

### What's new in v3.1.7

- **Search with a complete IP:** the ▶ always shows. If the address already belongs to a saved session (in the vault or in Shared), Enter or ▶ opens that session, without Save; if not, ▶ Connect and Save show even when the search finds similar results.
- **A name with a dot** (e.g. server.example) shows the ▶ only when the search finds no results. This also applies to the search of the vault pinned to the sidebar.
- **Save from the search** with address:port (IPv6 included) stores the right address and port; when switching protocol, Connect and Save use the same port.
- **Finds the right session:** a web session saved with the full URL opens directly, and the same IPv6 address written in different ways is recognized as the same session.

### What's new in v3.1.6

- **Much faster multi-line paste:** in Settings › Copy and paste › When Pasting Multiple Lines there are 3 modes: Fast (the new default, all at once), Line by line (with an interval) and Wait for the prompt. Pasting 200 lines went from 76 s to 0.02 s in Fast mode.
- **Nothing to change:** if you used the pause between lines, you stay in Line by line with the same value.
- **Review From N lines:** the review before pasting only shows up when the text has at least that many lines.
- **Large pastes arrive complete:** over SSH they are no longer cut off at 32 KB; they arrive complete and in order.
- **Pinned vault search:** also looks in tags, protocol and folder names, like the Sessions panel search.

### What's new in v3.1.5

- **Pinned vault search:** in the sidebar, an address that is not saved shows Connect and Save buttons inside the search box, which also got a ✕ Clear button.
- **Tree:** a single click on a session with an open terminal takes you to the terminal; the dot is green while connected and red when the connection drops with the tab open; icons no longer grow on mouse hover.
- **Ctrl+click in the terminal:** on an IP or the name of a saved device, opens Quick Connect already with the protocol, port, credential and Socks of the device it came from.
- **Quick Connect and "Save in which folder?":** credential, Socks and path shown in full, without cuts; the folder window can be resized and remembers its size.
- **Bulk Execution:** the Credential for this run window opens on every Run, with the saved record's credential already chosen, never showing or copying the password.
- **Save device…** in the tab menu of a connection that is not saved, without reconnecting; **New › Device… (Ctrl+N)** is now a single option.
- **Wider screens:** dashboards, Credentials, Macros, Socks, Services, tools and IP Monitor use the width with the Information column beside them; New vault and Vault properties in a single window; missing translations added.

### What's new in v3.1.4

- **Connect straight from the search:** when you type an address in Sessions that is not saved (IP, name with a dot or with a port), Connect and Save buttons appear inside the search box.
- **Shortcuts:** Enter connects right away with the suggested protocol; Ctrl+Enter opens New Device already filled in; Connect, Alt+Enter or the down arrow opens the SSH, Telnet, RDP, HTTPS and SFTP menu (keys 1 to 5).
- **Remembers what you used:** the app keeps the last protocol for each address and connects with the folder's credential and Socks.

### What's new in v3.1.3

- **Easier to read in Windows 7 Classic:** text and icons are shown in white on the navy blue in toggled buttons on the menu ribbon, the active sidebar button, the selected tree item and the Dashboard circles.

### What's new in v3.1.2

- **Edit several at the right size:** the window opens 850 wide, in a single column, and nothing is cut off when the window is narrowed.
- **Windows 7 Classic:** the chosen button (such as “Inherited” in Inherited/Linked/Own) shows its text in white.

### What's new in v3.1.1

- **Windows at the right size:** Settings and the Credential, Socks and Servers properties open 850 wide, in a single column.
- **No shaking, nothing cut off:** the window no longer shakes while being resized, the menu ribbon no longer slides in cut off on the left, Keyboard shortcuts show no cut-off buttons and, in Windows 7 Classic, “log:on” is shown in full.
- **Tree and IP Monitor:** tree icons are all the same size and the IP Monitor no longer has the empty strip at the top.
- **Settings:** the repeated “Sessions Tree” title is now “Display” and the On/Off switch follows the screen language.
- **Fix** when reading folder names.

### What's new in v3.1.0

- **Simpler folder and device Properties:** 7 pages (General, Appearance, Connection, Open with, Terminal, Automation, Notes), one inheritance format (“↑ Inherited: value · from FOLDER”) and rare options under “Fine-tuning”. Nothing already set is lost.
- **Vaults with Default credential and Default Socks:** sessions set to “Inherit from folder” use them; a vault pinned to the sidebar shows the full tree and has its own search.
- **Bulk execution reworked:** ok/nok results with a plain-language failure reason, connection, login and command times, pill filters, “Output per device” with Find (Ctrl+F) and per-device Copy, and “Commands per device” with “Run on this one only”.
- **Credential for this run:** opens on Run, already filled in; with “Ask when running”, the username and password are typed on the spot, used only for that run and never saved.
- **Clear ▾ button** in the device lists of Batch Upload, Batch Download and Bulk Execution: removes the selected, finished, failed or all rows (rows still running stay).
- **Add several at once:** understands a table pasted from a spreadsheet (Location · Hostname · IP), creates missing folders and skips devices that already exist. “Import Devices…” reads a .csv, .txt or .json list.
- **Backup in two buttons:** “Back up…” and “Restore backup…”, in one verified .tcpbak file; with a password, passwords open on another computer.
- **Safer updates:** before switching versions the app keeps a verified copy of the current version, and “Go back to the previous version” uses it without downloading anything.
- **Complete window styles:** Modern, Windows 7 and Windows 7 Classic applied to every window, switching instantly, with the same sizes across the app.
- **Terminal:** right-click always pastes; pasting several lines waits for the prompt; opening, switching and closing tabs without flicker; a simple menu in the terminal list.
- **Services:** an information column (status, addresses to connect, counters and latest connections); server windows also open the second time.
- **Lighter and tidier:** organized app folder (data, logs and backups apart), notes with a Save button, and windows and menus that open faster.

</details>

### Use by an assistant (MCP)

From v3.1.114 on, TCPDesk has a local MCP server. An assistant that supports MCP, on the same computer, uses TCPDesk without opening a window, even when the program is closed.

| | |
|---|---|
| **Entries** | Read, create and edit vaults, folders, devices, credentials and Socks. Deleted folders, devices, credentials and Socks go to the Recycle Bin. |
| **Devices** | Test the connection, run commands over SSH or Telnet on one or several devices, keep a session open and collect the responses into files. |
| **Files** | Download and upload over SFTP, SCP and FTP. FTPS has not been tested yet. |
| **History** | Save and compare device configurations and read the logs. |
| **Network** | IP Calculator, scan, IP Monitor, SNMP, inventory, HTTP Test and certificates. |
| **Services** | TFTP, Syslog, SNMP Trap, NTP, Socks, HTTP/HTTPS Proxy, port forwarding and SSH tunnels. They stay on only while the assistant is open. |

Optional tools and services must be installed. If one is missing, the assistant says which one and asks before installing it.

#### Turn it on and set it up

1. Open **Settings › Services and tools › Tools** and turn on **Use by an assistant (MCP)**. If TCPDesk has already been opened or already has entries, the option starts turned off. In a new folder, the assistant can create the first entries, and it is already on.
2. In the same place, click **Copy command**, **Copy TOML** or **Copy JSON** and paste it into the assistant's settings.
3. Start a new conversation in the assistant and ask for the TCPDesk status.

JSON example:

```json
{
  "mcpServers": {
    "tcpdesk": {
      "command": "C:\\TCPDesk\\tcpdesk.exe",
      "args": ["mcp"]
    }
  }
}
```

TOML example:

```toml
[mcp_servers.tcpdesk]
command = "C:\\TCPDesk\\tcpdesk.exe"
args = ["mcp"]
tool_timeout_sec = 900
```

The program path is part of the configuration. If you move the folder, copy it again.

#### Passwords, confirmation and log

- **Passwords.** The ones saved in TCPDesk never go in the conversation. To type one, use TCPDesk or, with it closed, a terminal: `tcpdesk.exe mcp-senha <vault> <credential>`. Notes, macros, commands and device responses may contain passwords: the program hides the ones it recognizes, not all of them.
- **Confirmation.** Whatever changes or deletes shows a summary and waits for your yes in the conversation. Queries and new entries usually do not ask. The assistant is the one asking: use one you trust.
- **Vaults.** For each one, choose **Full access**, **Query only** or **Blocked**. Turning the use by an assistant off or changing a vault takes effect right away, even in the middle of a task. What was already sent to the device is not undone.
- **Responses.** What the devices answer goes to the assistant. On a customer's device, use it only with authorization.
- **Log.** What the assistant does is logged in the program's `diagnosticos` folder, without the saved passwords or the device responses. A password written in a command is hidden in the most common formats, not in all of them.
- **Program open.** With TCPDesk open, the assistant reads the entries, but only the screen changes them.

#### What is still only on the screen

- **Connections.** RDP, VNC, browser, serial and console.
- **Files.** WebDAV, S3, SMB and editing files on the device.
- **Passwords.** Adding or changing private keys, adding and viewing OTP codes, and setting up Shadowsocks. Typing or changing a credential password works only on the screen or in a terminal, with `mcp-senha`; a Socks password, only on the screen.
- **Entries.** Restoring a backup, making a backup with a master password, deleting a vault, emptying the Recycle Bin and creating or editing notes.
- **Servers.** FTP, SFTP, HTTP, SSH, SNMP, Console and TLS Tunnel, among others.
- **Other.** Scheduled snapshots, inventory over REST, certificates with a CA or .pfx, global Socks output and updating TCPDesk.

This is the first version of the feature. Start with queries and check the result before changing devices in use.

### Download and install

TCPDesk requires 64-bit Windows 10 or 11 and **.NET Desktop Runtime 11 x64**.

1. Download the **portable (.zip)** from the [v3.1.121 release page](https://github.com/Dorflex-DD/TCPDesk-releases/releases/tag/v3.1.121): `TCPDesk_v3.1.121_executavel_sem-runtime.zip`.
2. Extract it to a folder and open `tcpdesk.exe`. Your data stays inside the app folder.

### Install or remove modules

1. Open **Settings › General › Services and tools** and select **Tools** or **Services**.
2. Click **Install** next to each item you want. TCPDesk downloads the package and verifies its signature. For example, install **Bulk Execution** to run commands on multiple devices.
3. To remove a module, close the tool or stop the service and click **Uninstall** in the same list.

### How to update

1. Save your work and open **Help › Check for Updates**.
2. In **Settings › General › Updates**, click **Check for Updates**.
3. If an update is available, click **Download and Install**. TCPDesk verifies the package, backs up your data and restarts.
4. When TCPDesk reopens, it checks modules with **Automatic updates** enabled. To update your selected modules across both tabs manually, open **Settings › General › Services and tools** and click **Update all**.

To check for module updates, click **Check for updates** on the same screen. If you see **Reopen TCPDesk**, close and reopen the app to finish.

To return to a previous app version, open **Settings › General › Updates** and confirm the rollback if available.

Each release includes `SHA256.txt` and `SHA256.txt.sig` to check the files. Also on GitLab: [fabioffg/TCPDesk](https://gitlab.com/fabioffg/TCPDesk). All screenshots use fictitious data.

---

### Uso e Licença / License & Access

Aplicativo proprietário. Uso permitido somente mediante autorização por escrito do autor.
Para solicitar acesso ou autorização, envie um e-mail para **fabio.s91@icloud.com** informando **TCPDesk** no assunto.
Termos completos em [LICENSE](LICENSE) (em inglês: [LICENSE-en](LICENSE-en)).
© 2024-2026 Fabio Fernando Giacomelli. Todos os direitos reservados.
