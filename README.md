# Informe de Auditoría de Red Wi-Fi Insegura

**Alumna:** Betiana Marquez  
**Proyecto:** Práctica Wi-Fi Segura  
**Fecha:** diciembre de 2026

---

## 1. Introducción

En esta práctica realicé un análisis de una conexión a una página web que utiliza el protocolo HTTP. El objetivo fue identificar qué información se transmite durante una solicitud y comprender los riesgos de navegar mediante redes Wi-Fi públicas sin una conexión cifrada.

También investigué cómo una VPN puede ayudar a proteger la privacidad y la información durante la navegación.

## 2. Sitio web analizado

El sitio utilizado para realizar la práctica fue:

http://neverssl.com

Para analizar la conexión utilicé Google Chrome y sus herramientas de desarrollador (F12), ingresando en la pestaña Network (Red).

Después de recargar la página, seleccioné la solicitud principal llamada `online/` y observé sus características.

## 3. Evidencia observada

Durante el análisis pude identificar los siguientes datos:

| Elemento | Resultado |
|---|---|
| URL solicitada | http://wonderoussoothingmajesticplay.neverssl.com/online/ |
| Método HTTP | GET |
| Código de estado | 200 OK |
| Protocolo | HTTP |
| Dirección remota | 34.223.124.45 |
| Puerto | 80 |
| Host | wonderoussoothingmajesticplay.neverssl.com |

### Encabezados HTTP observados

En la sección Request Headers pude identificar:

- Host: wonderoussoothingmajesticplay.neverssl.com
- Accept: text/html y otros formatos compatibles.
- Accept-Language: es-ES, es, en.
- Accept-Encoding: gzip, deflate.
- Cache-Control: max-age=0.
- Connection: keep-alive.
- Referer: http://neverssl.com/
- User-Agent: Chrome 158 en Android 16, Pixel 10.

Estos datos permiten conocer información sobre la solicitud, el servidor de destino y algunas características del navegador y dispositivo declaradas por el cliente.

## 4. Análisis de seguridad

### 4.1 ¿Qué protocolo utiliza el sitio?

El sitio utiliza HTTP (Hypertext Transfer Protocol).

Se puede comprobar porque la dirección comienza con `http://` y la solicitud observada utiliza el puerto 80.

A diferencia de HTTPS, HTTP no cifra por sí mismo la comunicación entre el navegador y el servidor.

### 4.2 ¿Qué información puede observarse durante la solicitud?

Durante el análisis pude observar diferentes elementos:

1. El Host, que identifica el servidor al que se realiza la solicitud.
2. La URL, que indica el recurso solicitado.
3. El método GET, que se utiliza para solicitar información al servidor.
4. Los encabezados HTTP, que contienen información sobre el navegador, los formatos aceptados y el idioma.
5. El User-Agent, que informa características del navegador y del dispositivo.

Esta información permite comprender cómo se realiza una comunicación web.

### 4.3 ¿Qué riesgos existen al navegar mediante HTTP desde una red Wi-Fi pública?

Navegar mediante HTTP en una red Wi-Fi pública puede representar un riesgo para la seguridad.

Como la comunicación no está cifrada, una persona que consiga interceptar el tráfico podría observar información transmitida entre el navegador y el servidor.

Entre los principales riesgos se encuentran:

- Exposición de información personal.
- Intercepción de datos enviados mediante formularios.
- Modificación del contenido recibido.
- Seguimiento de la actividad de navegación.
- Posibilidad de ataques de intermediario (Man-in-the-Middle).

Por este motivo, es importante evitar enviar información confidencial mediante conexiones HTTP.

## 5. ¿Cómo ayuda una VPN?

Una VPN (Virtual Private Network o Red Privada Virtual) permite establecer un túnel cifrado entre el dispositivo y un servidor VPN.

Sus principales beneficios son:

**Cifrado:** protege el tráfico dentro del túnel VPN para dificultar que otras personas en la misma red puedan leerlo.

**Túnel seguro:** crea una conexión protegida entre el dispositivo y el servidor VPN.

**Protección del tráfico:** reduce la exposición del tráfico frente a otros usuarios de una red Wi-Fi pública.

**Privacidad:** oculta la dirección IP de origen frente a los sitios web, que normalmente ven la IP de salida del servidor VPN.

Es importante tener en cuenta que una VPN no convierte automáticamente una conexión HTTP en HTTPS. El tráfico HTTP puede seguir siendo visible después de salir del servidor VPN. Por eso, también es necesario utilizar sitios HTTPS.

## 6. Mis 3 Reglas de Oro para navegar en redes Wi-Fi públicas

**1. Utilizar siempre HTTPS.**

Antes de ingresar información personal o contraseñas, comprobar que el sitio utilice una conexión HTTPS.

**2. Evitar realizar operaciones sensibles.**

No ingresar datos bancarios ni realizar operaciones importantes cuando se utiliza una red Wi-Fi pública que no ofrece garantías de seguridad.

**3. Utilizar una VPN confiable.**

Conectarse mediante una VPN confiable para proteger el tráfico entre el dispositivo y el servidor VPN cuando se utiliza una red pública.

## 7. Conclusión

Con esta práctica pude comprender las diferencias entre HTTP y HTTPS y observar qué información se transmite durante una solicitud web.

El análisis de NeverSSL permitió identificar el método GET, el Host, la URL y diferentes encabezados HTTP.

También comprendí que las redes Wi-Fi públicas pueden presentar riesgos cuando se utilizan conexiones sin cifrado y que herramientas como las VPN ayudan a mejorar la privacidad y la protección del tráfico.

Finalmente, considero importante adoptar hábitos de navegación seguros para proteger nuestros datos personales y evitar posibles ataques informáticos.

---

**Fin del informe.**