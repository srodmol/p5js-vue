<script setup lang="ts">
import p5 from 'p5';
import { useP5 } from '../composables/useP5';
import { onMounted } from 'vue';


const { continens } = useP5((p: p5) => {

  // Los espacios hacen la pausa en blanco antes de la última palabra
  const palabras = ['Con', 'este', 'vaivén', 'finaliza', 'el', 'curso', 'de', 'Apps', 'y', 'arte', 'multimedia', '     ', 'Hasta pronto']

  let indice = 0
  let x = 0
  let sentido = 1
  let angulo = 0

  p.setup = () => {
    p.createCanvas(800, 600)

  }

  p.draw = () => {
    p.background(108)

    p.fill(255)
    p.textSize(100)

    const palabra = palabras[indice]
    const ancho = p.textWidth(palabra)
    // Las palabras cortas dejan más espacio libre, por eso van más rápido
    const velocidad = p.map(p.width - ancho, 0, p.width, 0, 12)

    if (indice < palabras.length - 1) {
      p.text(palabra, x, p.height / 2)

      x += velocidad * sentido

      // Al chocar con un borde, cambia de sentido y sale la siguiente palabra
      if (sentido === 1 && x + ancho >= p.width) {
        indice++
        sentido = -1
        x = p.width - p.textWidth(palabras[indice])
      } else if (sentido === -1 && x <= 0) {
        indice++
        sentido = 1
        x = 0
      }
    } else {
      // La última palabra gira sobre el centro del lienzo
      p.push()
      p.translate(p.width / 2, p.height / 2)
      p.rotate(p.radians(angulo))
      p.textAlign(p.CENTER, p.CENTER)
      p.text(palabra, 0, 0)
      p.pop()

      angulo += 4
    }

  }


  p.mousePressed = () => {
    if (p.mouseX < 0 || p.mouseX > p.width || p.mouseY < 0 || p.mouseY > p.height) return;

    // El clic pasa a la siguiente palabra; si ya es la última, vuelve a empezar
    if (indice < palabras.length - 1) {
      indice++
      sentido *= -1
      x = p.constrain(x, 0, p.width - p.textWidth(palabras[indice]))
    } else {
      indice = 0
      x = 0
      sentido = 1
      angulo = 0
    }
  }

});

onMounted(() => {
  if (continens.value) {
    continens.value.style.boxShadow = '2px 2px 10px rgba(0, 0, 0, 0.15)'
  }
})

</script>

<template>
  <div class="flex justify-center mt-6">
    <div class="w-fit" ref="continens"></div>
  </div>

</template>


<style scoped>

</style>
