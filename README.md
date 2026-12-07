<p align="center">
  <img src="telas/3-visuais/01-hero-moderno-escuro.png" alt="TCPDesk — Visual Moderno Escuro" width="100%">
</p>

<h1 align="center">TCPDesk</h1>

<p align="center">
  <a href="https://github.com/Dorflex-DD/TCPDesk-releases/releases/latest"><img src="https://img.shields.io/badge/vers%C3%A3o-v2.0.2-0B5CAD" alt="Versão v2.0.2"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(x64)-0078D4" alt="Windows 10 e 11 x64">
  <img src="https://img.shields.io/badge/WinUI%203-.NET%2011%20Native%20AOT-512BD4" alt="WinUI 3 Native AOT">
  <img src="https://img.shields.io/badge/Motor-Rust%20Nativo-B7410E" alt="Motor em Rust">
  <img src="https://img.shields.io/badge/Visuais-Moderno%20%7C%20W7%20Normal%20%7C%20Cl%C3%A1ssico-2EA44F" alt="3 Visuais Integrados">
  <img src="https://img.shields.io/badge/Atualiza%C3%A7%C3%A3o-ECDSA%20P--256-F28C28" alt="Assinatura ECDSA P-256">
</p>

<p align="center">
  <b>Estação completa de redes para Windows: terminais SSH, Telnet, Serial e RDP, execução em massa, SFTP e túneis SOCKS/SSH com motor nativo em Rust e 3 visuais integrados.</b><br>
  <sub><i>Complete Windows network workstation: tabbed SSH, Telnet, Serial and RDP terminals, mass execution, SFTP file manager and SOCKS/SSH tunnels powered by a native Rust engine with 3 integrated themes.</i></sub>
</p>

<p align="center">
  <a href="https://github.com/Dorflex-DD/TCPDesk-releases/releases/latest"><b>⬇️ Baixar versão / Download</b></a> ·
  <a href="#os-3-visuais-integrados-na-mesma-versão">3 Visuais</a> ·
  <a href="#principais-funcionalidades">Funcionalidades</a> ·
  <a href="#galeria-de-telas">Galeria</a> ·
  <a href="#instalação-requisitos-e-segurança">Instalação</a> ·
  <a href="#english">English</a>
</p>

> ⚠️ **Aviso:** aos finais de semana (sábado e domingo) o acesso público aos canais de atualização pode ficar fechado. / *Public access may be restricted on weekends.*

---

## Novidades da v2.0.2

- Ao trocar de cofre, a árvore e o Painel passam a mostrar as pastas e os equipamentos do cofre escolhido.
- As sete páginas de Configurações podem ser usadas em português ou inglês. A escala muda na hora, **Cancelar** restaura as preferências da sessão e **OK** as mantém ao reabrir.
- Os seletores de importação e exportação de backup voltaram a abrir. A exportação inclui as chaves de identificação dos servidores e preserva a cópia anterior quando a gravação falha.

## Os 3 Visuais Integrados na Mesma Versão

Um **único executável portátil** trazendo os **3 visuais oficiais integrados**, com troca imediata e sem reiniciar em **Configurações → Aparência**:

<table>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/01-hero-moderno-escuro.png" alt="TCPDesk Moderno Escuro" width="100%"><br>
      <b>Moderno (Fluent 2 / Carbon Pro — Escuro)</b><br>
      <sub>Mica/Acrylic GPU · Paleta Azul Ardósia · Paleta de comandos <code>Ctrl+K</code></sub>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/02-moderno-claro.png" alt="TCPDesk Moderno Claro" width="100%"><br>
      <b>Moderno (Fluent 2 / Carbon Pro — Claro)</b><br>
      <sub>Alto contraste · Ícones vetoriais · Listas virtualizadas fluidas</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/03-w7-normal.png" alt="TCPDesk Windows 7 Normal" width="100%"><br>
      <b>Windows 7 Normal (Basic Oficial)</b><br>
      <sub>Moldura azul-clara opaca fiel · Grupos clássicos · Botões 50/51%</sub>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/04-w7-classico.png" alt="TCPDesk Windows 7 Clássico" width="100%"><br>
      <b>Windows 7 Clássico</b><br>
      <sub>Relevo 3D tradicional · Barra azul-marinho · Zero bordas arredondadas</sub>
    </td>
  </tr>
</table>

---

## Principais Funcionalidades

| Recurso / Feature | O que oferece / What it provides |
|---|---|
| **Terminais em abas e grade dividida** | SSH, Telnet, porta serial (COM) e RDP em abas, lado a lado ou grade 2×2 com troca rápida de perfis.<br><sub>*Tabbed & split-grid SSH, Telnet, Serial COM and RDP sessions.*</sub> |
| **Execução em massa paralela** | Envie lotes de comandos e macros para dezenas de switches, roteadores e servidores com acompanhamento individual de saída.<br><sub>*Run command batches and macros across dozens of devices in parallel.*</sub> |
| **Transferência SFTP / SCP & Túneis** | Envio e recebimento de arquivos integrados por dispositivo e gerenciamento de túneis locais/SOCKS/SSH (	cp-motor em Rust).<br><sub>*Integrated per-device SFTP/SCP transfers and SOCKS/SSH tunnel routing.*</sub> |
| **Cofres e pastas virtuais** | Listas virtualizadas para centenas de dispositivos, pastas organizadas, credenciais cifradas e busca instantânea.<br><sub>*Virtualized device lists for 500+ entries, encrypted credentials and instant search.*</sub> |
| **Servidores e caixa de ferramentas** | Servidores SSH, HTTP, SOCKS5, TFTP e ferramentas de diagnóstico (Calc IP, Port Scan, Ping) prontos no app.<br><sub>*Built-in SSH, HTTP, SOCKS5, TFTP servers plus IP calculator and Port Scanner.*</sub> |
| **3 visuais na mesma versão** | Troca imediata em *Configurações → Aparência* entre **Moderno (Fluent 2 Escuro/Claro com Mica)**, **Windows 7 Normal (Basic)** e **Windows 7 Clássico**.<br><sub>*Live switching between **Modern Fluent 2 (Dark/Light)**, **Windows 7 Basic** and **Windows 7 Classic**.*</sub> |
| **Ícone ao lado do relógio** | Em *Configurações → Windows e Bandeja*, escolha se o ícone deve aparecer e se o botão Fechar encerra o TCPDesk ou o recolhe à bandeja.<br><sub>*Choose whether to show the tray icon and whether Close exits TCPDesk or minimizes it to the system tray.*</sub> |

---

## Galeria de Telas

<table>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/05-funcionalidade-1.png" alt="Terminais em grade 2×2 (SSH, Telnet, Serial e RDP) / Split 2×2 terminal grid" width="100%"><br>
      <sub><b>Terminais em grade 2×2 (SSH, Telnet, Serial e RDP) / Split 2×2 terminal grid</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/06-funcionalidade-2.png" alt="Execução em massa em dezenas de equipamentos / Parallel mass execution" width="100%"><br>
      <sub><b>Execução em massa em dezenas de equipamentos / Parallel mass execution</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/07-funcionalidade-3.png" alt="Gerenciador de arquivos SFTP/SCP integrado / Built-in SFTP/SCP file manager" width="100%"><br>
      <sub><b>Gerenciador de arquivos SFTP/SCP integrado / Built-in SFTP/SCP file manager</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/08-funcionalidade-4.png" alt="Paleta de comandos rápida (Ctrl+K) e busca instantânea / Command Palette (Ctrl+K)" width="100%"><br>
      <sub><b>Paleta de comandos rápida (Ctrl+K) e busca instantânea / Command Palette (Ctrl+K)</b></sub>
    </td>
  </tr>
</table>

---

## Instalação, Requisitos e Segurança

- **Sistema:** Windows 10 ou Windows 11 (64 bits, x64).
- **Portátil autossuficiente (.NET 11 Native AOT + Windows App SDK):** não exige instalar runtime .NET separado no computador. Basta extrair o pacote portátil .zip (ou instalar o .msi quando disponível) e executar.
- **Atualização manual na v2.0.2.** Feche o TCPDesk. Na edição portátil, extraia o ZIP na pasta existente, preservando a pasta `Dados`. Na edição instalada, use o MSI. Os arquivos `SHA256.txt` e `SHA256.txt.sig` acompanham os pacotes.
- **Canais oficiais:** Canal principal no GitLab: [**fabioffg/TCPDesk**](https://gitlab.com/fabioffg/TCPDesk) · [Visão geral da suíte](https://github.com/Dorflex-DD) · [Perfil no GitLab](https://gitlab.com/fabioffg)

---

## English

**TCPDesk (v2.0.2)** runs on **Windows 10 / 11 (x64)** using **WinUI 3 + .NET 11 Native AOT + a native Rust engine**, shipping all **three official themes in the same portable executable** (**Modern Fluent 2 Dark/Light**, **Windows 7 Basic**, and **Windows 7 Classic**). No separate .NET runtime installation is required. Update manually and keep your existing `Dados` folder. Each release includes a signed SHA-256 checksum list.

Version 2.0.2 fixes vault switching, language and scale settings, and the backup file pickers. Cancel restores the preferences from the start of the settings session. Confirmed settings persist after restart.

---

### Uso e Licença / License & Access

Aplicativo proprietário. Uso permitido somente mediante autorização por escrito do autor.
Para solicitar acesso ou autorização, envie um e-mail para **fabio.s91@icloud.com** informando **TCPDesk** no assunto.

© 2024-2026 Fabio Fernando Giacomelli. Todos os direitos reservados.
