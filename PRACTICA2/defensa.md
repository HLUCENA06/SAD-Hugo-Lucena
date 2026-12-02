# Defensa · Variante 1
## Paso 1 · La avería
- Pruebas que se pusieron en rojo:
> ✘ A5 · La tienda consulta el stock en el ERP (5432)

> ✘ A5b · La tienda NO llega a la intranet del ERP (8080)

> ✘ A6 · La tienda NO entra en el PC de la oficina

> ✘ A6b · El intento se cuenta (counter en la regla dmz -> lan)

- Qué miré para encontrarla (orden y lo que vi):
> Miro el cortafuegos (fichero nftables), especificamente el forward

- Qué estaba mal y por qué rompía esas pruebas:
> El fallo lo provocaba una regla establecida al principio del forward:
> iifname "dmz" oifname "lan" drop
> El fallo ocurria porque esa linea dice "Si DMZ va a traves de LAN, fuera", y para llegar de DMZ a ERP tiene que pasar a traves de LAN

- Cómo lo arreglé:
> Lo he arreglado borrando esa linea

## Paso 2 · El cambio
- La regla que he puesto o cambiado (cópiala):
- En qué tabla y cadena, y por qué ahí:
- Lo que sale en la comprobación:
- Pruebas del comprobador que cambian, y por qué:
