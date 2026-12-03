CLUB PENGUIN 3D - ISLA BOREAL
Autora: Dana Saely Albreo Zapata

FUNCIONES DEL PROTOTIPO
- Explorar mundo 3D con pingüino controlado por WASD/flechas y recoger monedas.
- Chat de demostración local con filtro de palabras.
- Personalizar nombre y color del pingüino. Iglú decorativo en el escenario.
- Comprar tres objetos con monedas y consultar inventario.
- Minijuego de pregunta con recompensa.
- Panel de moderación para añadir palabras bloqueadas.

ALCANCE Y LIMITACIONES
El chat es local y no conecta usuarios reales. No hay cuentas, base de datos ni servidor.
La moderación solo funciona en la sesión del navegador. El iglú aparece como elemento
decorativo; no cuenta todavía con editor de muebles. Es un prototipo académico.

CÓMO EJECUTAR
1. Descomprime el ZIP.
2. Abre en VS Code la carpeta principal Club_Penguin_3D_Dana_Listo_Para_Subir.
   En el primer nivel deben aparecer index.html, README.txt, src y diagramas.
3. Instala Live Server.
4. Clic derecho en index.html > Open with Live Server.
5. Requiere internet para cargar Three.js desde jsDelivr.

ARQUITECTURA
MVC: model contiene entidades y estado; view muestra la interfaz; controller coordina
las acciones del jugador.
Patrón Observer/callbacks: la vista registra eventos de botones y los comunica al controlador.
Entity es una clase base abstracta simulada: JavaScript no tiene clases abstractas nativas.
No hay interfaces nativas en JavaScript; se usa un contrato por convención entre clases.

PUBLICACIÓN
Crea un repositorio en GitHub y sube TODO el contenido de esta carpeta.
Luego: Settings > Pages > Deploy from a branch > main > /(root) > Save.
Cuando GitHub publique el sitio, pega el enlace aquí:
LINK GITHUB PAGES: [PEGAR ENLACE]

Antes de entregar, verifica la rúbrica y reemplaza los diagramas si tu profesor exige
una notación o plantilla específica.
