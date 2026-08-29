| [Português 🇧🇷](README.md) | [English 🇺🇸](README-en.md) |
|---|---|

# GaloDoTempo - Monitoramento Climático IoT
## 📌 Sobre o Projeto
O projeto **Galo do Tempo** foi desenvolvido para proporcionar o acompanhamento dinâmico e em tempo real de dados de temperatura e umidade. A aplicação conecta informações capturadas por um circuito físico (sensor DHT11) e enviadas para a nuvem (ThingSpeak), refletindo os dados diretamente em uma interface web interativa.

O visual e a proposta da aplicação foram inspirados no clássico **Galo do Tempo** - aquele famoso enfeite retrô que muda de cor de acordo com o clima e a umidade do ar. Na versão digital e automatizada do projeto, a interface altera sua identidade visual seguindo a seguinte lógica de umidade:

- **🌵 Seco:** Umidade relativa do ar menor ou igual a **39%**.
- **🌤️ Moderado:** Umidade relativa do ar entre **40%** e **69%**.
- **🌧️ Muito Úmido:** Umidade relativa do ar acima de **69%**.

## 🚀 Funcionalidades
- **Consumo de API IoT:** Leitura e processamento de dados de temperatura e umidade em tempo real via ThingSpeak.
- **Interface Dinâmica:** Alterações visuais, cores e ilustrações personalizadas conforme o clima detectado.
- **Exibição de Status e Histórico:** Acompanhamento instantâneo das condições climáticas e últimas leituras registradas.
- **Seção Informativa:** Página "Sobre" detalhando o funcionamento do sistema, arquitetura do projeto e montagem do circuito.

## 🛠️ Tecnologias Utilizadas
- **HTML5**
- **CSS3**
- **JavaScript**
- **PHP**
- **Sensor DHT11 & ESP32**
- **ThingSpeak API**
- **C/C++ (Arduino)**

## 📸 Capturas de Tela
<p align="center">
  <img width="270" height="auto" alt="seco" src="https://github.com/user-attachments/assets/6b661fa5-fd1f-4724-b404-b278830f9ded" />
  <img width="270" height="auto" alt="moderado" src="https://github.com/user-attachments/assets/340e6b0c-f7d7-4673-a60a-d7d95b13c9a6" />
  <img width="270" height="auto" alt="umido" src="https://github.com/user-attachments/assets/fec2676c-9cea-4e8c-812a-14fad56af1ee" />
</p>
