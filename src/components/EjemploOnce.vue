<script setup lang="ts">
/*
  Tiras de colores que ondulan y se cruzan con el texto "FELIZ AÑO 2027",
  para celebrar el año nuevo.

  Cómo se interactúa:
  - Al acercar el ratón, las tiras se apartan.
  - Al hacer clic, salta confeti con los números de 2027 y una onda sacude las tiras.
*/
import p5 from 'p5';
import { useP5 } from '../composables/useP5';
import { onMounted } from 'vue';

type Tira = {
  x: number
  inclinacion: number
  onda: number
  fase: number
  ancho: number
  color: p5.Color
  velocidad: number
  empuje: number
  centroY: number
}

type Onda = {
  x: number
  y: number
  radio: number
  fuerza: number
}

type Papel = {
  x: number
  y: number
  vx: number
  vy: number
  giro: number
  vGiro: number
  tam: number
  color: p5.Color
  numero: string
}


const { continens } = useP5((p: p5) => {

  let tiras: Tira[] = []
  let papeles: Papel[] = []
  let ondas: Onda[] = []

  const frase = 'FELIZ AÑO 2027   '
  const paleta = ['#ff6b4a', '#ffc93c', '#f7b7d2', '#3ec9a7', '#4b6bff', '#fff4dc', '#b79cff', '#e8343f', '#9fd8ff', '#c6e04a']
  const radio = 150
  const gravedad = 0.22

  const dentroDelLienzo = () => p.mouseX >= 0 && p.mouseX <= p.width && p.mouseY >= 0 && p.mouseY <= p.height

  // Forma de la tira: una línea inclinada que ondula con el seno
  const posicionBase = (tira: Tira, y: number) =>
    tira.x + tira.inclinacion * (y - p.height / 2) + p.sin(y * 0.008 + p.frameCount * 0.012 + tira.fase) * tira.onda

  // Suma a la forma el empuje del ratón y el de las ondas de los clics
  const posicionX = (tira: Tira, y: number) => {
    let x = posicionBase(tira, y) + tira.empuje * p.exp(-((y - tira.centroY) ** 2) / 20000)

    let empujeOndas = 0
    for (const onda of ondas) {
      const dx = x - onda.x
      const distancia = p.dist(x, y, onda.x, onda.y)
      empujeOndas += Math.sign(dx) * onda.fuerza * p.exp(-((distancia - onda.radio) ** 2) / 1800)
    }

    return x + empujeOndas
  }

  // Aparta la tira del ratón poco a poco, con lerp
  const apartar = (tira: Tira) => {
    let objetivo = 0

    if (dentroDelLienzo()) {
      const dx = posicionBase(tira, p.mouseY) - p.mouseX
      if (p.abs(dx) < radio) {
        objetivo = Math.sign(dx) * (radio - p.abs(dx))
      }
      tira.centroY = p.lerp(tira.centroY, p.mouseY, 0.2)
    }

    tira.empuje = p.lerp(tira.empuje, objetivo, 0.08)
  }

  const dibujarLinea = (tira: Tira) => {
    p.beginShape()
    for (let y = -20; y <= p.height + 20; y += 10) {
      p.vertex(posicionX(tira, y), y)
    }
    p.endShape()
  }

  // Coloca las letras una a una y las gira para que sigan la curva
  const escribirTexto = (tira: Tira) => {
    p.push()
    p.noStroke()
    p.fill(0)
    p.textFont('Helvetica')
    p.textStyle(p.BOLD)
    p.textSize(tira.ancho * 0.6)
    p.textAlign(p.CENTER, p.CENTER)

    const separacion = tira.ancho * 0.6 * 0.08

    let periodo = 0
    for (const letra of frase) {
      periodo += p.fontWidth(letra) + separacion
    }

    const puntos: { x: number, y: number, d: number }[] = []
    let d = 0
    for (let y = -20; y <= p.height + 20; y += 2) {
      const x = posicionX(tira, y)
      if (puntos.length > 0) {
        const anterior = puntos[puntos.length - 1]
        d += p.dist(anterior.x, anterior.y, x, y)
      }
      puntos.push({ x, y, d })
    }

    let distancia = -((p.frameCount * tira.velocidad) % periodo)
    let i = 0
    let j = 0

    while (j < puntos.length - 1) {
      const letra = frase[i % frase.length]
      const w = p.fontWidth(letra) + separacion
      const centro = distancia + w / 2

      while (j < puntos.length - 1 && puntos[j].d < centro) {
        j++
      }

      if (centro >= 0 && j > 0) {
        const a = puntos[j - 1]
        const b = puntos[j]
        const t = (centro - a.d) / (b.d - a.d)
        p.push()
        p.translate(p.lerp(a.x, b.x, t), p.lerp(a.y, b.y, t))
        p.rotate(p.atan2(b.y - a.y, b.x - a.x))
        p.text(letra, 0, 0)
        p.pop()
      }

      distancia += w
      i++
    }

    p.pop()
  }

  // Crea 70 papeles que salen en todas direcciones; uno de cada cuatro es un número
  const lanzarPapeles = (x: number, y: number) => {
    for (let i = 0; i < 70; i++) {
      const angulo = p.random(p.TWO_PI)
      const fuerza = p.random(2, 9)
      const esNumero = i % 4 === 0

      papeles.push({
        x: x,
        y: y,
        vx: p.cos(angulo) * fuerza,
        vy: p.sin(angulo) * fuerza,
        giro: p.random(p.TWO_PI),
        vGiro: p.random(-0.2, 0.2),
        tam: esNumero ? p.random(30, 50) : p.random(6, 12),
        color: tiras[p.floor(p.random(tiras.length))].color,
        numero: esNumero ? '2027'[p.floor(p.random(4))] : ''
      })
    }
  }

  const dibujarPapel = (papel: Papel) => {
    p.push()
    p.translate(papel.x, papel.y)
    p.rotate(papel.giro)
    p.fill(papel.color)

    if (papel.numero !== '') {
      p.stroke(0)
      p.strokeWeight(3)
      p.textFont('Helvetica')
      p.textStyle(p.BOLD)
      p.textSize(papel.tam)
      p.textAlign(p.CENTER, p.CENTER)
      p.text(papel.numero, 0, 0)
    } else {
      p.noStroke()
      p.rectMode(p.CENTER)
      p.rect(0, 0, papel.tam, papel.tam * 0.6)
    }

    p.pop()
  }

  p.setup = () => {
    p.createCanvas(800, 600)
    p.noFill()
    p.strokeJoin(p.ROUND)

    const posiciones: number[] = []
    for (let i = 0; i < 10; i++) {
      posiciones.push(p.map(i, 0, 9, 80, 720) + p.random(-15, 15))
    }

    for (let i = 0; i < 10; i++) {
      tiras.push({
        x: posiciones[i],
        inclinacion: p.random(-0.5, 0.5),
        onda: p.random(20, 80),
        fase: p.random(p.TWO_PI),
        ancho: p.random(34, 60),
        color: p.color(paleta[i]),
        velocidad: p.random(0.3, 1),
        empuje: 0,
        centroY: p.height / 2
      })
    }
  }

  p.draw = () => {
    p.background(0)

    for (let i = ondas.length - 1; i >= 0; i--) {
      ondas[i].radio += 9
      ondas[i].fuerza *= 0.965

      if (ondas[i].fuerza < 1) {
        ondas.splice(i, 1)
      }
    }

    // Cada tira tiene debajo una línea negra más ancha que la separa en los cruces
    for (const tira of tiras) {
      apartar(tira)

      p.stroke(0)
      p.strokeWeight(tira.ancho + 10)
      dibujarLinea(tira)

      p.stroke(tira.color)
      p.strokeWeight(tira.ancho)
      dibujarLinea(tira)

      escribirTexto(tira)
    }

    for (let i = papeles.length - 1; i >= 0; i--) {
      const papel = papeles[i]

      // La gravedad hace que el papel caiga cada vez más rápido
      papel.vy += gravedad
      papel.x += papel.vx
      papel.y += papel.vy
      papel.giro += papel.vGiro

      dibujarPapel(papel)

      if (papel.y - papel.tam > p.height) {
        papeles.splice(i, 1)
      }
    }

  }


  p.mousePressed = () => {
    if (p.mouseX < 0 || p.mouseX > p.width || p.mouseY < 0 || p.mouseY > p.height) return;

    lanzarPapeles(p.mouseX, p.mouseY)
    ondas.push({ x: p.mouseX, y: p.mouseY, radio: 0, fuerza: 70 })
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
