<p align="center">
  <img src="imagens/v4/01-moderno-escuro.png" alt="TCPDesk — Visual Moderno Escuro" width="100%">
</p>

<h1 align="center">TCPDesk</h1>

<p align="center">
  <a href="https://github.com/Dorflex-DD/TCPDesk-releases/releases/latest"><img src="https://img.shields.io/github/v/release/Dorflex-DD/TCPDesk-releases?label=vers%C3%A3o&amp;color=0B5CAD" alt="Versão estável"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(x64)-0078D4" alt="Windows 10 e 11 x64">
  <img src="https://img.shields.io/badge/WinUI%203-.NET%2011%20Native%20AOT-512BD4" alt="WinUI 3 .NET 11 Native AOT">
  <img src="https://img.shields.io/badge/Motor-Rust%20Nativo-B7410E" alt="Motor em Rust">
  <img src="https://img.shields.io/badge/Visuais-Moderno%20%7C%20Padr%C3%A3o%20%7C%20Cl%C3%A1ssico-2EA44F" alt="3 Visuais Integrados">
  <img src="https://img.shields.io/badge/Atualiza%C3%A7%C3%A3o-ECDSA%20P--256-F28C28" alt="Assinatura ECDSA P-256">
</p>

<p align="center">
  <b>Estação completa de redes para Windows: terminais SSH, Telnet, Serial e TCP em grade dividida, execução em massa paralela, gerenciador SFTP/SCP, cofres com busca instantânea SQLite FTS5, ferramentas de diagnóstico em Rust e 3 visuais integrados no mesmo aplicativo.</b><br>
  <sub><i>Complete Windows network workstation: split-grid SSH, Telnet, Serial and TCP terminals, parallel bulk execution, dual-pane SFTP/SCP file manager, SQLite FTS5 instant search, native Rust diagnostic tools and 3 integrated visual styles in a single executable.</i></sub>
</p>

<p align="center">
  <a href="https://github.com/Dorflex-DD/TCPDesk-releases/releases/latest"><b>⬇️ Baixar versão / Download</b></a> ·
  <a href="#os-3-visuais-integrados-na-mesma-versão">3 Visuais</a> ·
  <a href="#principais-funcionalidades">Funcionalidades</a> ·
  <a href="#galeria-de-telas-e-menus">Galeria</a> ·
  <a href="#instalação-requisitos-e-segurança">Instalação</a> ·
  <a href="#english">English</a>
</p>

> ⚠️ **Aviso:** aos finais de semana (sábado e domingo) o acesso público aos canais de atualização pode ficar restrito. / *Public download channels may be restricted on weekends.*

---

## Os 3 Visuais Integrados na Mesma Versão

Um **único executável nativo** reúne os **3 visuais oficiais integrados**, com troca imediata e sem reiniciar em **Configurações → Aparência**:

1. **Moderno (Fluent 2 / Carbon Pro — Escuro e Claro):** Mica via GPU, paleta Azul Ardósia dessaturada, barra lateral recolhível, listas densas e Paleta de Comandos `Ctrl+K`.
2. **Padrão (Moldura clássica em degradê com 10 cores):** barra de título, barra de menus, barra de ferramentas, árvore estilo Explorer e grupos clássicos fielmente desenhados, com seleção em **10 cores de janela** (*Céu, Crepúsculo, Mar, Folha, Sol, Abóbora, Rosa, Violeta, Chocolate e Ardósia*).
3. **Clássico (Relevo 3D cinza e cantos retos):** bordas chanfradas em relevo 3D real, barra de título em degradê azul-marinho e cantos retos sem arredondamento.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="imagens/v4/01-moderno-escuro.png" alt="TCPDesk Moderno Escuro" width="100%"><br>
      <b>Moderno — Escuro (Fluent 2 / Carbon Pro)</b><br>
      <sub>Mica GPU · Paleta Azul Ardósia · Painel operacional e árvore de sessões</sub>
    </td>
    <td width="50%" align="center">
      <img src="imagens/v4/02-moderno-claro.png" alt="TCPDesk Moderno Claro" width="100%"><br>
      <b>Moderno — Claro (Fluent 2 / Carbon Pro)</b><br>
      <sub>Alto contraste · Ícones vetoriais finos · Busca instantânea <code>Ctrl+K</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="imagens/v4/03-padrao-w7.png" alt="TCPDesk Visual Padrão" width="100%"><br>
      <b>Padrão (10 Cores de Moldura)</b><br>
      <sub>Barra de menus + toolbar + árvore densa + botões 50/51%</sub>
    </td>
    <td width="50%" align="center">
      <img src="imagens/v4/04-classico.png" alt="TCPDesk Visual Clássico" width="100%"><br>
      <b>Clássico (Relevo 3D)</b><br>
      <sub>Relevo 3D tradicional · Cantos retos · Seleção azul-marinho em alto contraste</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="imagens/v4/05-configuracoes-3visuais.png" alt="Configurações de Aparência — troca ao vivo dos 3 visuais e 10 cores de janela" width="100%"><br>
  <sub><b>Configurações › Aparência:</b> escolha visual ao vivo entre <b>Moderno</b>, <b>Padrão</b> e <b>Clássico</b>, grade com 10 cores de moldura, estilo de ícones e escala da interface.</sub>
</p>

---

## Principais Funcionalidades

| Recurso / Feature | O que oferece / What it provides |
|---|---|
| **Terminais multi-painel (`1×1`, `1×2`, `2×2`)** | Sessões SSH (`russh` / Ed25519 / AES-256-GCM), Telnet, Serial e TCP em abas e grade dividida com envio simultâneo para todos os terminais abertos.<br><sub>*Multi-pane SSH, Telnet, Serial and TCP terminals with simultaneous broadcast bar.*</sub> |
| **Execução em massa paralela** | Selecione dezenas de switches, roteadores e servidores do cofre e execute lotes/macros em paralelo no motor assíncrono em Rust com resultado consolidado.<br><sub>*Run scripts and macros across multiple vault targets in parallel using the Rust async engine.*</sub> |
| **Gerenciador de arquivos SFTP / SCP** | Transferência dual-pane integrada (`Computador Local ↔ Servidor Remoto SFTP`) diretamente para o equipamento selecionado na árvore.<br><sub>*Integrated dual-pane SFTP/SCP browser per selected device.*</sub> |
| **Cofres isolados & Busca SQLite FTS5** | Múltiplos cofres, pastas hierárquicas, credenciais protegidas por Windows DPAPI, proxies SOCKS5, macros, chaves SSH e busca instantânea com `Ctrl+K`.<br><sub>*Multi-vault inventory, Windows DPAPI credential storage, SOCKS5 proxies, macros and instant `Ctrl+K` FTS5 search.*</sub> |
| **Servidores embutidos & Túneis SSH** | Servidores locais SFTP, SSH, FTP/FTPS, TFTP, HTTP, SOCKS5, Proxy HTTP e SNMP em Rust, além de túneis SSH `-L` / `-R` / `-D`.<br><sub>*Built-in Rust SFTP, SSH, FTP, TFTP, HTTP, SOCKS5 and SNMP servers alongside SSH port forwarding.*</sub> |
| **Central de ferramentas de rede** | Calculadora IPv4 / VLSM, varredura TCP paralela, monitor de alcance TCP, gerador de senhas & TOTP 2FA, comparador de logs/configs, inspeção TLS e consulta SNMP.<br><sub>*IPv4/VLSM calculator, parallel TCP scanner, endpoint monitor, password/TOTP generator, diff viewer, TLS inspector and SNMP query.*</sub> |
| **3 visuais na mesma versão** | Troca imediata em **Configurações → Aparência** entre **Moderno (Escuro/Claro)**, **Padrão** e **Clássico**, incluindo menus e diálogos 100% padronizados.<br><sub>*Live theme switching across all windows, menus and modal dialogs with zero restart.*</sub> |

---

## Galeria de Telas e Menus

<table>
  <tr>
    <td width="50%" align="center">
      <img src="imagens/v4/06-terminais-2x2.png" alt="Terminais em grade 2x2 com envio simultâneo" width="100%"><br>
      <sub><b>Terminais em grade 2×2 + envio simultâneo para todas as sessões</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="imagens/v4/07-menus-c23.png" alt="Menu de contexto do botão direito padronizado" width="100%"><br>
      <sub><b>Menus de botão direito padronizados (atalhos de conexão, cópia, fixação e propriedades)</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="imagens/v4/08-execucao-em-massa.png" alt="Execução em massa paralela no motor Rust" width="100%"><br>
      <sub><b>Execução em massa paralela com seleção rápida e resumo de saída</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="imagens/v4/09-sftp-dual-pane.png" alt="Gerenciador SFTP dual-pane integrado" width="100%"><br>
      <sub><b>Gerenciador de arquivos dual-pane SFTP / SCP integrado (<code>russh-sftp</code>)</b></sub>
    </td>
  </tr>
  <tr>
    <td width="100%" colspan="2" align="center">
      <img src="imagens/v4/10-ferramentas-rust.png" alt="Calculadora IPv4 e divisão VLSM no motor Rust" width="85%"><br>
      <sub><b>Central de Ferramentas em Rust: Calculadora IPv4 / VLSM, Varredura TCP, TOTP, Diff de Configs, TLS e SNMP</b></sub>
    </td>
  </tr>
</table>

---

## Instalação, Requisitos e Segurança

- **Sistema:** Windows 10 ou Windows 11 (64 bits, x64).
- **Portátil autossuficiente (Native AOT + Windows App SDK):** não requer instalação separada do runtime .NET. Basta extrair o pacote `.zip` portátil (ou usar o instalador `.msi` disponível nos lançamentos) e abrir o aplicativo.
- **Atualizações assinadas:** cada lançamento oficial acompanha `SHA256.txt` assinado com **ECDSA P-256** (`SHA256.txt.sig`), validado pelo aplicativo antes de atualizar ou voltar à versão anterior compatível.
- **Canais oficiais:** [GitHub Releases (`Dorflex-DD/TCPDesk-releases`)](https://github.com/Dorflex-DD/TCPDesk-releases) · [GitLab (`fabioffg/TCPDesk`)](https://gitlab.com/fabioffg/TCPDesk) · [Perfil GitHub (`Dorflex-DD`)](https://github.com/Dorflex-DD) · [Perfil GitLab (`fabioffg`)](https://gitlab.com/fabioffg)

---

## English

**TCPDesk** is a self-contained **Windows 10 / 11 (x64)** network operations workstation built with **WinUI 3 + .NET 11 Native AOT**, a **native Rust engine**, and **SQLite FTS5** instant search, shipping **all three visual styles inside the same executable**:

- **Modern (Dark & Light):** Windows 11 Fluent 2 / Carbon Pro with GPU Mica, desaturated slate-blue accents, and `Ctrl+K` Command Palette.
- **Standard (`Padrão`):** Crisp desktop frame with 10 selectable window color presets, dense toolbar/menu strips, Explorer tree, and classic gradient controls.
- **Classic (`Clássico`):** True 3D beveled `#D4D0C8` chrome, sharp `0px` corners, and navy `#0A246A` active headers/selections.

No external .NET runtime is required. Updates and version rollbacks are verified with **ECDSA P-256** (`SHA256.txt.sig`).

---

### Uso e Licença / License & Access

Aplicativo proprietário. Uso permitido somente mediante autorização por escrito do autor.
Para solicitar acesso ou autorização, envie um e-mail para **fabio.s91@icloud.com** informando **TCPDesk** no assunto.

© 2024-2026 Fabio Fernando Giacomelli. Todos os direitos reservados.
