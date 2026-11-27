# Rafael Déciga García

**Detecto ataques en redes Wi-Fi públicas y protejo al usuario solo cuando hace falta.**

Estudiante de último año de Ingeniería Telemática en la UPIITA-IPN (Ciudad de México). Mi proyecto terminal es una app Android que vigila la red, reconoce los patrones de un ataque y activa una VPN de forma automática. También trabajo en visión artificial en producción como becario de proyectos en Grupo CISA.

## Proyecto principal

### [Wi-Fi pública → VPN dinámica](https://github.com/Rafadeciga/wifi-guard-android)
*Aplicación móvil para la detección y mitigación de ataques en redes Wi-Fi públicas mediante una VPN dinámica* · Proyecto terminal, en desarrollo

| Detecta | Observa | Responde |
|---|---|---|
| ARP spoofing, DNS spoofing y man-in-the-middle | Latencia y jitter al gateway, DNS frente a DoH y un canario TLS con SPKI fijado | Levanta un túnel WireGuard solo con evidencia suficiente, sin root |

**Los patrones que delatan un ataque:** latencia extra hacia el gateway, respuestas DNS que no coinciden con DoH y un certificado distinto al esperado. Un motor estadístico (Jacobson–Karels, CUSUM y fusión noisy-OR) junta esas señales y decide cuándo pasar de vigilancia a protección.

## También

### [SARU — Sistema Automatizado de Reconocimiento de Unidades](https://github.com/Rafadeciga/saru-caso-de-estudio) · Grupo CISA
Lee el número económico de los autobuses que entran y salen de un patio, con tres modelos YOLO en cascada sobre una NVIDIA Jetson Orin. Mi parte: el pipeline de reentrenamiento y evaluación de los modelos.

## Herramientas

| Área | |
|---|---|
| Seguridad y redes | WireGuard · DoH · TLS/SPKI · tcpdump · Linux |
| Móvil | Android · Kotlin · Java |
| Visión e IA | YOLO · ByteTrack · TensorRT · NVIDIA Jetson · Roboflow |
| Código y datos | Python · pytest · PostgreSQL · Docker · Git · LaTeX |
| Desarrollo con IA | Claude Code (revisión, pruebas y documentación) |

---

## In English

**I detect attacks on public Wi-Fi and protect users only when it's needed.**

Final-year Telematics Engineering student at UPIITA-IPN (Mexico City). **Main project:** a non-root Android app that spots ARP spoofing, DNS spoofing and MITM attacks and turns on a WireGuard VPN automatically. **Also:** project intern at Grupo CISA, working on SARU, a computer-vision system that runs on an NVIDIA Jetson.

[LinkedIn](https://www.linkedin.com/in/rafael-deciga-a14495192/)
