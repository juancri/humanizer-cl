# Humanizer CL

Skill para agentes que reescribe textos en español con olor a IA para que se lean como los escribiría una persona en Chile, sin cambiar lo que dicen.

Es una adaptación de [blader/humanizer](https://github.com/blader/humanizer) 5.0.2, que solo cubre inglés.

| Borrador | Reescritura |
|---|---|
| Hemos habilitado el pago del alquiler desde el móvil. Añade tu tarjeta y olvídate de encender el ordenador. | Ya puedes pagar el arriendo desde el celular. Agrega tu tarjeta y olvídate de prender el computador. |
| La administración informa que procederá a realizar la mantención del ascensor el jueves, por lo que solicita no hacer uso del mismo entre las 9:00 y las 13:00. | El jueves haremos la mantención del ascensor. Por favor, no lo usen entre las 9:00 y las 13:00. |
| ¡Excelente pregunta! Aquí tienes un resumen. La entrega se cambió al jueves. | La entrega se cambió al jueves. |

No agrega "po" ni "cachai" para que suene local. Los conserva si la persona escribe así.

## Instalación

En Claude Code, desde la carpeta de este repositorio:

```bash
ln -s "$PWD" ~/.claude/skills/humanizer-cl
```

En otros agentes, copia [SKILL.md](SKILL.md) a una carpeta `humanizer-cl` dentro de su directorio de skills.

## Uso

| Qué quieres | Qué pedir |
|---|---|
| Solo la reescritura | `/humanizer-cl` seguido del texto |
| Ver los cambios | `Humaniza esto y muéstrame los cambios.` |
| Solo comentarios | `Revisa si esto suena a IA. No lo reescribas.` |
| Editar un archivo | `Humaniza la prosa de docs/aviso.md.` |
| Con tu voz | Pega dos o tres párrafos tuyos como muestra, además del borrador |

La skill puede agregar datos que no estaban en el borrador. Revísalos antes de publicar, o pídele que use solo los tuyos.

## Qué cambia respecto del original

- Instrucciones, listas de frases y ejemplos están escritos para el español, no traducidos.
- El patrón 10 (pares con guion en inglés) se reemplazó por conectores en fila.
- Los patrones 7, 17, 20 y 22 cubren sujetos de más, gerundios de relleno, "cuenta con" y títulos con mayúsculas a la inglesa.
- La sección G agrega cuatro patrones: calcos del inglés (29), palabras de otros países (30), lenguaje de oficina (31) y chilenismo de utilería (32).
- Los patrones 12 y 13 agregan el carrusel de sinónimos y los rangos que no son rangos.
- Hay reglas de registro (tú, usted, voseo) y de cortesía. "Junto con saludar" y "quedo atento" no se tratan como restos de chatbot.

## Pruebas

[tests/casos.md](tests/casos.md) tiene casos para revisar a mano después de cambiar la skill.

## Créditos

- [blader/humanizer](https://github.com/blader/humanizer), de Siqi Chen: el proyecto original, del que adaptamos la estructura y la mayoría de los patrones.
- [mattc95/Humanizer-es](https://github.com/mattc95/Humanizer-es): de esta otra adaptación al español sacamos ideas para los patrones 12 (carrusel de sinónimos), 13 (rangos que no son rangos), 15 (desafíos con final feliz) y 31 (frases de relleno). La redacción y los ejemplos son nuestros.

## Licencia

[MIT](LICENSE). Conserva el aviso de derechos de autor del proyecto original.
