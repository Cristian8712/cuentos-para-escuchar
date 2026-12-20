<div align="center">

<img src="banner.png" alt="Cuentos para escuchar" width="100%" />

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Web_Speech_API-7B5CD6?style=flat-square" />
  <img src="https://img.shields.io/badge/estado-en_uso-2bb3a3?style=flat-square" />
</p>

</div>

## 🌙 ¿Qué es?

**Cuentos para escuchar** es una app web de audiocuentos para la hora de dormir. Los niños eligen cómo quieren que sea su cuento y la app crea una historia larga, de **20 a 30 minutos**, dividida en capítulos y leída en voz alta.

Nació de una necesidad real en casa: los audiocuentos que se encuentran gratis suelen ser muy cortos, y aquí queríamos historias largas y hechas a medida.

## ✨ Funcionalidades

- 👧 **Perfiles por edad** (8 y 12 años), cada uno con su propia biblioteca y un estilo de cuento adaptado.
- 🧩 **Cuentos a medida**: se elige protagonista, lugar y tono, o se escribe una idea propia.
- 📚 **Por capítulos**, con duración estimada de cada cuento.
- 🔊 **Lectura en voz alta** con la voz del propio dispositivo, sin servicios de pago.
- 🔁 **Secuelas y adaptaciones** de cuentos clásicos.
- 🌗 Modo claro y oscuro, diseño adaptado al móvil y animaciones suaves que respetan "reducir movimiento".

## 🛠️ Cómo está hecha

| Parte | Tecnología |
|---|---|
| Interfaz | HTML, CSS (variables, grid, `light-dark()`) y JavaScript sin frameworks |
| Voz | Web Speech API (`speechSynthesis`) |
| Historias | Generación con IA a partir de las elecciones del usuario |
| Datos | Biblioteca de cuentos en JSON |

## 🚧 Estado

La app está **en uso en casa** desde el móvil y la tablet. El código no está publicado por ahora porque depende de servicios privados. Este repositorio sirve para presentar el proyecto.

### Próximos pasos
- [ ] Versión instalable (APK) para la tablet
- [ ] Más voces y velocidad de lectura ajustable
- [ ] Temporizador de apagado para dormir

---

<div align="center"><sub>Hecho por <a href="https://github.com/Cristian8712">Cristian Martínez</a> 🌟</sub></div>
