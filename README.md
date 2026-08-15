# 🖥️ Painel de Controle Avançado - 

O **Painel de Controle Avançado** é um bot de monitoramento e gerenciamento remoto para sistemas operacionais (Windows/Linux) controlado inteiramente através de comandos em um canal do Discord. Ele permite supervisionar múltiplas máquinas de forma simultânea ou individual, capturando mídias, dados de hardware e executando ações administrativas remotamente.

> ✨ **Nota:** Ideal para quem deseja monitorar seus próprios computadores de forma prática ou gerenciar terminais sem a necessidade de softwares pesados de acesso remoto.
---

## 🛠️ Desenvolvimento

Este projeto foi desenvolvido por mim com o apoio de ferramentas de Inteligência Artificial (IA), utilizadas para acelerar a escrita do código e auxiliar nos testes das funções. 

---

## ⚠️ Aviso Legal e Uso Responsável

**Use esta ferramenta com total responsabilidade.** 

Este software foi desenvolvido exclusivamente para fins educacionais, de administração de sistemas próprios ou para suporte autorizado. O uso desta ferramenta de forma antiética — como monitorar ou acessar dispositivos de terceiros sem o consentimento explícito e legal do proprietário — constitui **crime** cibernético (como a invasão de dispositivo informático prevista na legislação penal). 

O desenvolvedor não se responsabiliza por quaisquer danos, uso indevido ou atividades ilícitas realizadas com este código.

---

## 🚀 Funcionalidades principais

### 🔗 Seleção de Terminais
*   **`!maquinas`**: Lista a contagem e os nomes exatos de todas as máquinas conectadas e online.
*   **`!usar [Nome_do_PC]`**: Foca os comandos apenas no computador escolhido para controle individual.
*   **`!usar todas`**: Volta a controlar todos os computadores simultaneamente.

### 📸 Captura e Mídia
*   **`!print_tela`**: Tira um print do monitor da máquina selecionada e envia direto no chat do Discord.
*   **`!webcam`**: Captura uma foto usando a webcam padrão do sistema.
*   **`!gravar [segundos]`**: Grava o áudio do microfone de forma otimizada.

### 📊 Sistema e Hardware
*   **`!status`**: Mostra o uso em tempo real de CPU, memória RAM e nível da bateria.
*   **`!janelas`**: Lista os 10 processos mais pesados ativos no sistema.

### 🎭 Funções Interativas & Criativas
*   **`!falar [texto]`**: Faz o Windows ditar uma mensagem em voz alta (conversão de texto em fala).
*   **`!alerta [mensagem]`**: Exibe uma caixa de aviso (pop-up) oficial na tela do usuário.
*   **`!volume [0-100]`**: Ajusta o volume geral do áudio do Windows.
*   **`!bips [quantidade]`**: Emite bipes sonoros de aviso no alto-falante do computador.

### ⚡ Administração
*   **`!bloquear_pc`**: Bloqueia instantaneamente a sessão atual do Windows (tela de bloqueio).
*   **`!desligar_bot`**: Desconecta e encerra a execução do script na máquina alvo.

---

## 🛠️ Tecnologias Utilizadas

*   **Python 3.x**
*   **Discord.py**: Para a integração, escuta e resposta de comandos via mensagens e painéis *embed*.
*   **PyAutoGUI / Pillow**: Para captura de tela e interações com o sistema operacional.
*   **PSUtil**: Para coleta de métricas de hardware (CPU, RAM, Processos e Bateria).
