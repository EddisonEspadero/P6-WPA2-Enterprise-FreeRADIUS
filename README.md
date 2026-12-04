# Practica P6 - Redes Inalambricas

Universidad de Cuenca

## Objetivo

Implementar y analizar una infraestructura de autenticacion
WPA2-Enterprise mediante FreeRADIUS, OpenSSL y EAP.

## Infraestructura

- Ubuntu 24.04: PKI y servidor FreeRADIUS.
- Kali Linux: hostapd y wpa_supplicant.
- VirtualBox: red interna LAB-WPA.
- mac80211_hwsim: simulacion de interfaces inalambricas.

## Direccionamiento

- Ubuntu: 192.168.50.10/24
- Kali: 192.168.50.20/24

## Escenarios implementados

1. WPA2-Personal.
2. WPA2-Enterprise PEAP-MSCHAPv2.
3. WPA2-Enterprise EAP-TLS.
4. Rechazo por credenciales incorrectas.
5. Revocacion de certificado mediante CRL.

## Resultados

Los resultados experimentales se encuentran en resultados/.

## Seguridad

Las configuraciones contienen marcadores en lugar de
contrasenas y secretos compartidos.

No se incluyen claves privadas ni capturas originales.
Las rutas y credenciales deben adaptarse para reproducir
la practica.

## Limitaciones

- Medio inalambrico simulado.
- Clientes Linux virtuales.
- Implementacion WPA2 en lugar de WPA3.
- PMF opcional.
- Una medicion por escenario exitoso.
- Interrupcion de Ubuntu durante la prueba de revocacion.
- Estado de la sesion existente tras publicar la CRL
  no confirmado.
