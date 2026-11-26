# Práctica: Configuración y prueba de una LAN básica

## Caso
Se requiere conectar dos estaciones de trabajo dentro de una misma red local y permitir que se comuniquen entre sí y con su puerta de enlace.

## Materiales
- 1 router
- 1 switch
- 2 PCs
- Cables Ethernet en Cisco Packet Tracer

## Configuración sugerida
| Equipo | IP | Máscara | Gateway |
|---|---|---|---|
| Router | 192.168.10.1 | 255.255.255.0 | — |
| PC-1 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC-2 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |

## Procedimiento de laboratorio
1. Arrastra los dispositivos al área de trabajo.
2. Conecta PC-1 y PC-2 al switch. Conecta el switch al router.
3. En el router, abre CLI y configura la interfaz conectada a la LAN con la IP `192.168.10.1 255.255.255.0`. Usa `no shutdown` para habilitarla.
4. En cada PC, abre Desktop → IP Configuration y asigna los valores de la tabla.
5. Desde PC-1, abre Command Prompt y ejecuta `ping 192.168.10.11`.
6. Prueba también `ping 192.168.10.1`.
7. Guarda el proyecto `.pkt`.

## Comandos de verificación en router (Cisco IOS)
```text
show ip interface brief
show running-config
```

## Resultados
| Prueba | Resultado esperado | Resultado observado |
|---|---|---|
| PC-1 a PC-2 | Respuestas ICMP | [Completar] |
| PC-1 a router | Respuestas ICMP | [Completar] |

## Diagnóstico básico
Si no hay conectividad, comprueba cableado, estado de interfaces, IP/máscara, gateway y posibles errores de configuración.

## Conclusión
[Escribe qué aprendiste, qué dificultades surgieron y cómo las resolviste.]
