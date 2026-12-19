# Rafael Déciga García

Estudio Ingeniería Telemática en la UPIITA del IPN y soy becario de ingeniería de proyecto en Grupo CISA. Trabajo con Python y visión artificial para identificar autobuses. En mi proyecto terminal investigo cómo proteger una conexión Wi-Fi desde Android.

[LinkedIn](https://www.linkedin.com/in/rafael-deciga-a14495192/) · [Caso de estudio: SARU](https://github.com/Rafadeciga/saru-caso-de-estudio) · [Proyecto terminal: Wi-Fi Guard](https://github.com/Rafadeciga/wifi-guard-android)

## Visión artificial en Grupo CISA

Un autobús puede aparecer en varias imágenes casi idénticas. Si una se usa para entrenar y otra para evaluar, el resultado puede parecer mejor de lo que es. En **SARU** desarrollé un flujo en Python que agrupa las imágenes de cada pasada antes de dividir los datos. También selecciona casos difíciles y compara modelos nuevos con el de referencia.

- El equipo integró el flujo de reentrenamiento y evaluación. Aporté **99 pruebas con pytest** y configuré su ejecución en GitHub Actions.
- Para revisar números inclinados, trabajé en un visor local que permite girar el recuadro de un dígito sin mover los demás. La propuesta está en revisión y cuenta con **11 pruebas de geometría e interfaz**.

[Cómo evaluamos la lectura del número completo](https://github.com/Rafadeciga/saru-caso-de-estudio#cómo-evaluamos-la-lectura)

## Seguridad Wi-Fi en Android

Una conexión lenta no basta para concluir que hay un ataque. En **Wi-Fi Guard** estudio cómo combinar señales de latencia, DNS y TLS para decidir cuándo activar una VPN WireGuard sin acceso root. Ya ejecuté una simulación del motor de decisión y documenté el diseño de la aplicación. La validación en teléfonos sigue pendiente.

[Diseño y avance del prototipo](https://github.com/Rafadeciga/wifi-guard-android/pull/1)

## Herramientas

- **Desarrollo y pruebas:** Python, pytest, Git, GitHub Actions, JavaScript, Linux y Docker.
- **Visión artificial y datos:** YOLO, Label Studio, Roboflow y NumPy.
- **Redes y móvil:** Android, Kotlin, Java, WireGuard y DNS sobre HTTPS.

## In English

I'm a Telematics Engineering student at UPIITA-IPN in Mexico City and a project engineering intern at Grupo CISA. I built a Python workflow for retraining and evaluating computer vision models, contributed 99 pytest tests and set up CI with GitHub Actions. My Android capstone explores when to activate a WireGuard VPN on public Wi-Fi. Device testing is still ahead.
