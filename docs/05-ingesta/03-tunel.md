# El túnel

> **En resumen.** Los eventos viajan del servidor de sensores a casa por WireGuard. El túnel lo
> abre el colector desde dentro, así que el router de casa no expone nada. Termina en el
> contenedor de Wazuh, no en el anfitrión, y por él solo pasa el tráfico del agente.

## Por qué así

| Decisión | Por qué |
|---|---|
| WireGuard, no una VPN gestionada | Sin un tercero en medio coordinando las conexiones, con una configuración que cabe en una pantalla |
| Lo abre el colector | Casa no tiene ningún puerto abierto a internet; el servidor de sensores solo espera conexiones |
| Mantenimiento cada 25 segundos | El túnel se mantiene vivo aunque el router de casa cierre las conexiones inactivas |
| Termina en el contenedor de Wazuh | Si el servidor de sensores cayera en manos de un atacante, lo único que tendría delante es el puerto del agente, no Proxmox |

## Qué puede pasar por el túnel

| Desde | Hacia | Permitido |
|---|---|---|
| Servidor de sensores | Wazuh · registro y envío del agente | Sí, y nada más |
| Servidor de sensores | Cualquier otro servicio del colector | No |
| Honeypots | El túnel | No |
| Internet | Colector | No: no hay nada que escuche |

En el contenedor de Wazuh, nftables solo acepta por la interfaz del túnel los dos puertos del
agente y solo desde el extremo del servidor de sensores.

## Los honeypots no ven el túnel

El túnel termina en el servidor de sensores, que también aloja los honeypots. Un atacante que
escapara de un honeypot no debería poder usarlo para llegar a casa. El honeywall bloquea que las
redes de los honeypots alcancen el túnel, igual que les bloquea el resto de la salida
([contención](../04-honeypots/05-contencion.md)).

Al conectar el túnel apareció un fallo: las reglas del honeywall no cubrían las redes de los
honeypots tal como las crea Docker, así que los contenedores habían quedado sin contención. Se
corrigió el script para incluirlas y para fijar las reglas del túnel. Es el tipo de error que solo
aparece al juntar piezas, y el motivo de que la contención se compruebe desde fuera y no solo se
lea en la configuración.
