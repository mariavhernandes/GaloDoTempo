| [Português 🇧🇷](README.md) | [English 🇺🇸](README-en.md) |
|---|---|

# GaloDoTempo - IoT Weather Monitoring

## 📌 About the Project
The **Galo do Tempo** (Weather Rooster) project was developed to provide real-time, dynamic tracking of temperature and humidity data. The application connects information collected by a physical circuit (DHT11 sensor) and sent to the cloud (ThingSpeak), displaying the data directly on an interactive web interface.

The visual theme and concept of the application were inspired by the classic Portuguese/Brazilian **Galo do Tempo** — a famous retro souvenir souvenir that changes color according to the weather and air humidity. In this digital, automated version of the project, the interface updates its visual identity based on the following humidity logic:

- **🌵 Dry:** Relative humidity less than or equal to **39%**.
- **🌤️ Moderate:** Relative humidity between **40%** and **69%**.
- **🌧️ Very Humid:** Relative humidity above **69%**.

## 🚀 Features
- **IoT API Integration:** Real-time reading and processing of temperature and humidity data via ThingSpeak.
- **Dynamic Interface:** Automatic changes to colors, visual theme, and illustrations based on the detected weather condition.
- **Status & History Display:** Instant tracking of weather conditions along with recent readings.
- **Informative Section:** An "About" page explaining system architecture, project concepts, and circuit setup.

## 🛠️ Technologies Used
- **HTML5**
- **CSS3**
- **JavaScript**
- **PHP**
- **DHT11 Sensor & ESP32**
- **ThingSpeak API**
- **C/C++ (Arduino)**

## 📸 Screenshots
<p align="center">
  <img width="270" height="auto" alt="dry status" src="https://github.com/user-attachments/assets/6b661fa5-fd1f-4724-b404-b278830f9ded" />
  <img width="270" height="auto" alt="moderate status" src="https://github.com/user-attachments/assets/340e6b0c-f7d7-4673-a60a-d7d95b13c9a6" />
  <img width="270" height="auto" alt="humid status" src="https://github.com/user-attachments/assets/fec2676c-9cea-4e8c-812a-14fad56af1ee" />
</p>
