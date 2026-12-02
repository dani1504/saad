# Defensa · Variante 3
## Paso 1 · La avería
- Pruebas que se pusieron en rojo:
✘ A4 · Desde la calle se ve la tienda en la IP de la bodega, puerto 80 (DNAT)
    💡 hacen falta las dos cosas: el dnat de A7 (prerouting) y dejarle pasar en forward (A4)
✘ A4b · …y también por el 443
    💡 el dnat y la regla de A4 tienen que llevar { 80, 443 }
✘ A4c · Desde la calle NO se llega al SSH de la tienda
    primero tiene que funcionar A4
✘ A6c · La tienda NO sale a la calle (si la asaltan, no descarga nada)
    primero tiene que funcionar A4
✘ A8 · Desde la calle NO se llega a las oficinas (SSH del PC)
    primero tiene que funcionar A4
- Qué miré para encontrarla (orden y lo que vi):
Lo que miré fue las reglas forward con lab.sh ver. Vi que había tres reglas con drop.

- Qué estaba mal y por qué rompía esas pruebas:
    iifname "wan" oifname "dmz" drop
    iifname "wan" oifname "dmz" drop
    iifname "wan" oifname "dmz" drop
- Cómo lo arreglé:
	Quitando las reglas ya que como las reglas se ejecutan de arriba abajo todo el tráfico que viene de la calle lo tira sin pasar por las otras reglas.
## Paso 2 · El cambio
- La regla que he puesto o cambiado (cópiala):
	- Lo que he cambiado ha sido todas las reglas borrandolas.
- En qué tabla y cadena, y por qué ahí:
	- En la tabla inet bodega en la cadena forward ya que es la cadena en la que el firewall pasa el tráfico de una zona a otra.
- Lo que sale en la comprobación:
✔ 👀 A0 · El vigilante tiene política drop en input y en forward
✔ 👀 A0b · Las oficinas entran al firewall por SSH
✔ 👀 A0c · La calle NO entra al firewall por SSH
✔ A1 · La memoria del vigilante (established,related) está en forward
✔ A2 · Las oficinas navegan por la calle
✔ A3 · Las oficinas ven la web de la tienda (80)
✔ A3b · Las oficinas administran la tienda por SSH (22)
✔ A4 · Desde la calle se ve la tienda en la IP de la bodega, puerto 80 (DNAT)
✔ A4b · …y también por el 443
✔ A4c · Desde la calle NO se llega al SSH de la tienda
✔ A5 · La tienda consulta el stock en el ERP (5432)
✔ A5b · La tienda NO llega a la intranet del ERP (8080)
✔ A6 · La tienda NO entra en el PC de la oficina
✔ A6b · El intento se cuenta (counter en la regla dmz -> lan)
✔ A6c · La tienda NO sale a la calle (si la asaltan, no descarga nada)
✔ A7 · Fuera ven la IP de la bodega, no la del PC (masquerade)
✔ A8 · Desde la calle NO se llega a las oficinas (SSH del PC)
✔ A9 · respuestas.md tiene la salida de nmap pegada
- Pruebas del comprobador que cambian, y por qué:
Cambian todas estas: 
	✘ A4 · Desde la calle se ve la tienda en la IP de la bodega, puerto 80 (DNAT)
    💡 hacen falta las dos cosas: el dnat de A7 (prerouting) y dejarle pasar en forward (A4)
	✘ A4b · …y también por el 443
    💡 el dnat y la regla de A4 tienen que llevar { 80, 443 }
	✘ A4c · Desde la calle NO se llega al SSH de la tienda
    primero tiene que funcionar A4
	✘ A6c · La tienda NO sale a la calle (si la asaltan, no descarga nada) primero tiene que funcionar A4
	✘ A8 · Desde la calle NO se llega a las oficinas (SSH del PC) primero tiene que funcionar A4

 Cambian porque son reglas con el tráfico proveniente de la calle, si con la avería dejamos drop tiraría todo el tráfico de la calle sin dejar pasar a nadie que venga de "WAN".