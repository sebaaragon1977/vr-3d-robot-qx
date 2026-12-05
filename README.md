# Robot QX — Consola v2

Abrir https://sebaaragon1977.github.io/vr-3d-robot-qx/ en el navegador del casco y pulsar ENTER VR.

## Primera prueba

1. Sentarse mirando al frente. La consola se centra al entrar.
2. Abrir ambas manos una vez: I/D deben indicar CONECTADA.
3. Mover las muñecas. Escala por defecto 3:1.
4. Acercar las mordazas a una esfera y juntar pulgar e índice para tomar. Abrir para soltar; retomar con la otra mano suma transferencia.
5. Embrague: pulgar y medio juntos con índice abierto. Reposicionar y soltar el gesto. El embrague abre las mordazas y suelta el objeto.
6. Apuntar y hacer pinza en los botones bajo la pantalla para recalibrar, cambiar ejercicio, reiniciar o alternar registro.

Mandos alternativos: movimiento por grip pose, gatillo cierra, squeeze embraga. Cada fuente se asigna por handedness. Perder seguimiento congela la punta, abre las mordazas y exige abrir la mano al recuperar señal.

## Visión e instrumentos

Dos cámaras endoscópicas separadas 6 mm generan una textura por ojo. Óptica fija y consola situada frente al usuario. En monitor: una imagen; vista doble permite inspeccionar el par sin crear profundidad binocular en una pantalla convencional.

Anatomía volumétrica esquemática: base de lengua anterior, valéculas, epiglotis y entrada laríngea posterior con pliegues vocales. No es reconstrucción de paciente.

Movimiento XYZ reducido de 1:1 a 5:1; orientación por cuaterniones; giro axial libre; flexión y desviación limitadas a ±80°. Filtro exponencial independiente de frecuencia de cuadros con 45/90 ms y slerp de orientación. Estos parámetros son del prototipo, sin equivalencia validada con un modelo da Vinci. No hay háptica, resistencia mecánica ni colisión continua con tejido.

## Ejercicios

- Toma y transferencia: objeto con único propietario; soltar y retomar con la otra mano.
- Corte guiado: cerrar en los puntos dorados marca segmentos una vez. No se corta una malla deformable.
- Paso de aguja: tomar el arco y cruzar con el extremo el plano de la marca verde, luego la azul. Se dibuja un puente de hilo. Sin nudos, tensión ni física de sutura.

## Registro

Inicio automático en VR o botón Iniciar registro. Hasta 30 muestras/s y 54.000 muestras. Posición en metros, tiempos en ms, cuaterniones xyzw, datos crudos de entrada, pose mapeada previa al filtro y pose filtrada, agarre, embrague, seguimiento, escala y ejercicio. Eventos y longitud de trayecto por mano.

Solo memoria y almacenamiento local del navegador al detener/salir; no se transmiten movimientos a servidores. Descargar JSON antes de cerrar o iniciar otro registro. Si localStorage se llena, se informa y los datos quedan en memoria.

## PC

1/2 seleccionan instrumento; arrastrar mueve X/Y; rueda mueve profundidad. Q/E cierran izquierda/derecha. A/D giro, W/S flexión, Z/X desviación del seleccionado. C embrague; R calibración.

## Validación

La prueba en PC no valida hand tracking ni profundidad binocular. Pendiente confirmar con casco real: asignación I/D, calibración, agarre, pérdida/recuperación, embrague, separación por ojo, comodidad visual, orientación de muñeca, latencia y rendimiento. Prototipo educativo sin validación clínica.

Implementación: Three.js 0.160.0 y WebXR getJointPose/inputSources.
