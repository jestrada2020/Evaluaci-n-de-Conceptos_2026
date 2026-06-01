---
title: "Evaluación: Área y Sumas de Riemann"
---







# Área y Sumas de Riemann





```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ1_1"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ1_1",
  text: "Seleccione las fórmulas correctas del <strong>Teorema 4.2</strong> (propiedades de la notación sigma):",
  answers: [{"text":"<span class=\"math inline\">\\(\\sum_{i=1}^{n} c = cn\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\sum_{i=1}^{n} i = \\dfrac{n(n+1)}{2}\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\sum_{i=1}^{n} i^2 = \\dfrac{n(n+1)(2n+1)}{6}\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\sum_{i=1}^{n} i^3 = \\left[\\dfrac{n(n+1)}{2}\\right]^2\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\sum_{i=1}^{n} i = \\dfrac{n(n-1)}{2}\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\sum_{i=1}^{n} i^2 = \\dfrac{n(n+1)}{2}\\)</span>","correct":false,"originalIndex":5},{"text":"<span class=\"math inline\">\\(\\sum_{i=1}^{n} i^3 = \\dfrac{n^2(n+1)^2}{2}\\)</span>","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ2_2"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ2_2",
  text: "<strong>Ejercicio 1.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{6}(3i + 2)\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{6}(3i+2) = 3\\sum_{i=1}^{6}i + 2\\cdot 6\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{6}i = \\dfrac{6\\cdot 7}{2} = 21\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(3\\cdot 21 + 12 = 63 + 12 = 75\\)</span>","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(\\mathbf{75}\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{6}i = 15\\)</span>","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(63\\)</span>","correct":false,"originalIndex":5},{"text":"El resultado es <span class=\"math inline\">\\(87\\)</span>","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ3_3"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ3_3",
  text: "<strong>Ejercicio 2.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\sum_{k=5}^{8} k(k-4)\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Cuando <span class=\"math inline\">\\(k=5\\)</span>: <span class=\"math inline\">\\(\\;5(5-4) = 5\\cdot 1 = 5\\)</span>","correct":true,"originalIndex":0},{"text":"Cuando <span class=\"math inline\">\\(k=6\\)</span>: <span class=\"math inline\">\\(\\;6(6-4) = 6\\cdot 2 = 12\\)</span>","correct":true,"originalIndex":1},{"text":"Cuando <span class=\"math inline\">\\(k=7\\)</span>: <span class=\"math inline\">\\(\\;7(7-4) = 7\\cdot 3 = 21\\)</span>","correct":true,"originalIndex":2},{"text":"Cuando <span class=\"math inline\">\\(k=8\\)</span>: <span class=\"math inline\">\\(\\;8(8-4) = 8\\cdot 4 = 32\\)</span>","correct":true,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(5+12+21+32 = \\mathbf{70}\\)</span>","correct":true,"originalIndex":4},{"text":"Cuando <span class=\"math inline\">\\(k=6\\)</span>: <span class=\"math inline\">\\(\\;6(6-4)=6\\cdot3=18\\)</span>","correct":false,"originalIndex":5},{"text":"El resultado es <span class=\"math inline\">\\(60\\)</span>","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ4_4"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ4_4",
  text: "<strong>Ejercicio 3.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\sum_{k=0}^{4} \\dfrac{1}{k^2+1}\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La suma tiene <span class=\"math inline\">\\(5\\)</span> términos: <span class=\"math inline\">\\(k=0,1,2,3,4\\)</span>","correct":true,"originalIndex":0},{"text":"El término para <span class=\"math inline\">\\(k=0\\)</span> es <span class=\"math inline\">\\(\\dfrac{1}{0^2+1} = 1\\)</span>","correct":true,"originalIndex":1},{"text":"El término para <span class=\"math inline\">\\(k=3\\)</span> es <span class=\"math inline\">\\(\\dfrac{1}{9+1} = \\dfrac{1}{10}\\)</span>","correct":true,"originalIndex":2},{"text":"El término para <span class=\"math inline\">\\(k=4\\)</span> es <span class=\"math inline\">\\(\\dfrac{1}{16+1} = \\dfrac{1}{17}\\)</span>","correct":true,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(\\dfrac{158}{85} \\approx 1.859\\)</span>","correct":true,"originalIndex":4},{"text":"La suma tiene <span class=\"math inline\">\\(4\\)</span> términos","correct":false,"originalIndex":5},{"text":"El término para <span class=\"math inline\">\\(k=4\\)</span> es <span class=\"math inline\">\\(\\dfrac{1}{4}\\)</span>","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ5_5"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ5_5",
  text: "<strong>Ejercicio 15.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{12} 7\\)</span> usando las propiedades de la notación sigma. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Por el Teorema 4.2: <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{n}c = cn\\)</span>, entonces <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{12}7 = 7\\cdot12\\)</span>","correct":true,"originalIndex":0},{"text":"El resultado es <span class=\"math inline\">\\(7 \\cdot 12 = \\mathbf{84}\\)</span>","correct":true,"originalIndex":1},{"text":"En esta suma, la variable <span class=\"math inline\">\\(i\\)</span> no afecta el valor de cada término","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(7 + 12 = 19\\)</span>","correct":false,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{12}7 = 7^{12}\\)</span>","correct":false,"originalIndex":4}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ6_6"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ6_6",
  text: "<strong>Ejercicio 17.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{24} 4i\\)</span> usando las propiedades de la notación sigma. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{24}4i = 4\\sum_{i=1}^{24}i\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{24}i = \\dfrac{24\\cdot 25}{2} = 300\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(4\\cdot 300 = \\mathbf{1200}\\)</span>","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(\\mathbf{1200}\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{24}i = 276\\)</span>","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(300\\)</span>","correct":false,"originalIndex":5},{"text":"El resultado es <span class=\"math inline\">\\(600\\)</span>","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ7_7"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ7_7",
  text: "<strong>Ejercicio 18.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{16}(5i - 4)\\)</span> usando las propiedades de la notación sigma. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{16}(5i-4) = 5\\sum_{i=1}^{16}i - 4\\sum_{i=1}^{16}1\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{16}i = \\dfrac{16\\cdot 17}{2} = 136\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(5\\cdot136 - 4\\cdot16 = 680 - 64 = 616\\)</span>","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(\\mathbf{616}\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{16}i = 120\\)</span>","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(680\\)</span>","correct":false,"originalIndex":5},{"text":"El resultado es <span class=\"math inline\">\\(552\\)</span>","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ8_8"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ8_8",
  text: "<strong>Ejercicio 19.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{20}(i-1)^2\\)</span> usando las propiedades de la notación sigma. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Haciendo la sustitución <span class=\"math inline\">\\(j = i-1\\)</span>, la suma se convierte en <span class=\"math inline\">\\(\\displaystyle\\sum_{j=0}^{19}j^2\\)</span>","correct":true,"originalIndex":0},{"text":"Como el término <span class=\"math inline\">\\(j=0\\)</span> aporta <span class=\"math inline\">\\(0\\)</span>, equivale a <span class=\"math inline\">\\(\\displaystyle\\sum_{j=1}^{19}j^2\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{j=1}^{19}j^2 = \\dfrac{19\\cdot 20\\cdot 39}{6} = 2470\\)</span>","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(\\mathbf{2470}\\)</span>","correct":true,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(\\dfrac{20\\cdot 21\\cdot 41}{6} = 2870\\)</span>","correct":false,"originalIndex":4},{"text":"La suma equivale a <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{20}i^2\\)</span>","correct":false,"originalIndex":5}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ9_9"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ9_9",
  text: "<strong>Ejercicio 27.</strong> Sea <span class=\"math inline\">\\(f(x) = 2x + 5\\)</span> en <span class=\"math inline\">\\([0,\\, 2]\\)</span>. Use <strong>4 rectángulos</strong> con puntos terminales <strong>derechos</strong> para aproximar el área bajo la curva. Seleccione las afirmaciones correctas:",
  answers: [{"text":"El ancho de cada rectángulo es <span class=\"math inline\">\\(\\Delta x = \\dfrac{2-0}{4} = 0.5\\)</span>","correct":true,"originalIndex":0},{"text":"Los puntos terminales derechos son <span class=\"math inline\">\\(x_1=0.5,\\; x_2=1,\\; x_3=1.5,\\; x_4=2\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(f(0.5)=6,\\; f(1)=7,\\; f(1.5)=8,\\; f(2)=9\\)</span>","correct":true,"originalIndex":2},{"text":"La aproximación es <span class=\"math inline\">\\(0.5\\,(6+7+8+9) = 0.5\\cdot30 = 15\\)</span>","correct":true,"originalIndex":3},{"text":"Como <span class=\"math inline\">\\(f\\)</span> es creciente, los puntos terminales derechos <strong>sobreestiman</strong> el área real (<span class=\"math inline\">\\(\\int_0^2(2x+5)\\,dx = 14\\)</span>)","correct":true,"originalIndex":4},{"text":"La aproximación del área es <span class=\"math inline\">\\(14\\)</span>","correct":false,"originalIndex":5},{"text":"El ancho de cada rectángulo es <span class=\"math inline\">\\(\\Delta x = 0.25\\)</span>","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ10_10"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ10_10",
  text: "<strong>Ejercicio 28.</strong> Sea <span class=\"math inline\">\\(f(x) = 9 - x\\)</span> en <span class=\"math inline\">\\([2,\\, 4]\\)</span>. Use <strong>6 rectángulos</strong> con puntos terminales <strong>derechos</strong> para aproximar el área bajo la curva. Seleccione las afirmaciones correctas:",
  answers: [{"text":"El ancho de cada rectángulo es <span class=\"math inline\">\\(\\Delta x = \\dfrac{4-2}{6} = \\dfrac{1}{3}\\)</span>","correct":true,"originalIndex":0},{"text":"Los puntos terminales derechos son <span class=\"math inline\">\\(\\dfrac{7}{3},\\,\\dfrac{8}{3},\\,3,\\,\\dfrac{10}{3},\\,\\dfrac{11}{3},\\,4\\)</span>","correct":true,"originalIndex":1},{"text":"Los valores de <span class=\"math inline\">\\(f\\)</span> en esos puntos son <span class=\"math inline\">\\(\\dfrac{20}{3},\\dfrac{19}{3},6,\\dfrac{17}{3},\\dfrac{16}{3},5\\)</span>","correct":true,"originalIndex":2},{"text":"La aproximación es <span class=\"math inline\">\\(\\dfrac{1}{3}\\cdot\\dfrac{105}{3} = \\dfrac{35}{3} \\approx 11.67\\)</span>","correct":true,"originalIndex":3},{"text":"Como <span class=\"math inline\">\\(f\\)</span> es decreciente, los puntos terminales derechos <strong>subestiman</strong> el área real (<span class=\"math inline\">\\(\\int_2^4(9-x)\\,dx = 12\\)</span>)","correct":true,"originalIndex":4},{"text":"La aproximación del área es <span class=\"math inline\">\\(12\\)</span>","correct":false,"originalIndex":5},{"text":"Como <span class=\"math inline\">\\(f\\)</span> es decreciente, los puntos derechos sobreestiman el área","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ11_11"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ11_11",
  text: "<strong>Ejercicio 37.</strong> Encuentre <span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty} s(n)\\)</span> donde <span class=\"math inline\">\\(s(n) = \\dfrac{81}{n^4}\\left[\\dfrac{n^2(n+1)^2}{4}\\right]\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(s(n) = \\dfrac{81}{n^4}\\cdot\\dfrac{n^2(n+1)^2}{4} = \\dfrac{81}{4}\\cdot\\dfrac{(n+1)^2}{n^2}\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\dfrac{(n+1)^2}{n^2} = \\left(1+\\dfrac{1}{n}\\right)^2 \\xrightarrow{n\\to\\infty} 1\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty} s(n) = \\dfrac{81}{4}\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty} s(n) = 81\\)</span>","correct":false,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty} s(n) = \\dfrac{81}{2}\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty} s(n) = \\dfrac{81}{16}\\)</span>","correct":false,"originalIndex":5}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ12_12"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ12_12",
  text: "<strong>Ejercicio 38.</strong> Encuentre <span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty} s(n)\\)</span> donde <span class=\"math inline\">\\(s(n) = \\dfrac{64}{n^3}\\left[\\dfrac{n(n+1)(2n+1)}{6}\\right]\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(s(n) = \\dfrac{64}{6}\\cdot\\dfrac{(n+1)(2n+1)}{n^2}\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\dfrac{(n+1)(2n+1)}{n^2} = \\lim_{n\\to\\infty}\\left(1+\\dfrac{1}{n}\\right)\\left(2+\\dfrac{1}{n}\\right) = 2\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty} s(n) = \\dfrac{64}{6}\\cdot 2 = \\dfrac{64}{3}\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty} s(n) = \\dfrac{64}{3}\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty} s(n) = \\dfrac{64}{6} = \\dfrac{32}{3}\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty} s(n) = 64\\)</span>","correct":false,"originalIndex":5}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ13_13"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ13_13",
  text: "<strong>Ejercicio 49.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\sum_{i=1}^{n}\\dfrac{24i}{n^2}\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{n}\\frac{24i}{n^2} = \\frac{24}{n^2}\\sum_{i=1}^{n}i = \\frac{24}{n^2}\\cdot\\frac{n(n+1)}{2}\\)</span>","correct":true,"originalIndex":0},{"text":"Simplificando: <span class=\"math inline\">\\(= \\dfrac{12(n+1)}{n} = 12\\left(1+\\dfrac{1}{n}\\right)\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\sum_{i=1}^{n}\\frac{24i}{n^2} = 12\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\sum_{i=1}^{n}\\frac{24i}{n^2} = 24\\)</span>","correct":false,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\sum_{i=1}^{n}\\frac{24i}{n^2} = 6\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\sum_{i=1}^{n}\\frac{24i}{n^2} = 0\\)</span>","correct":false,"originalIndex":5}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ14_14"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ14_14",
  text: "<strong>Ejercicio 50.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\sum_{i=1}^{n}\\left(\\dfrac{2i}{n}\\right)\\left(\\dfrac{2}{n}\\right)\\)</span> e interprételo como un área. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{n}\\frac{2i}{n}\\cdot\\frac{2}{n} = \\frac{4}{n^2}\\sum_{i=1}^{n}i = \\frac{4}{n^2}\\cdot\\frac{n(n+1)}{2}\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(= \\dfrac{2(n+1)}{n} \\xrightarrow{n\\to\\infty} 2\\)</span>","correct":true,"originalIndex":1},{"text":"El resultado es <span class=\"math inline\">\\(\\mathbf{2}\\)</span>","correct":true,"originalIndex":2},{"text":"Esta suma de Riemann representa <span class=\"math inline\">\\(\\int_0^2 x\\,dx = \\left[\\dfrac{x^2}{2}\\right]_0^2 = 2\\)</span>","correct":true,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(4\\)</span>","correct":false,"originalIndex":4},{"text":"Esta suma representa <span class=\"math inline\">\\(\\int_0^2 x^2\\,dx\\)</span>","correct":false,"originalIndex":5},{"text":"El resultado es <span class=\"math inline\">\\(1\\)</span>","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ15_15"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ15_15",
  text: "<strong>Ejercicio 54.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\sum_{i=1}^{n}\\left(1+\\dfrac{2i}{n}\\right)^3\\!\\left(\\dfrac{2}{n}\\right)\\)</span> e interprételo como un área. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Esta expresión es una suma de Riemann para <span class=\"math inline\">\\(\\int_0^2(1+x)^3\\,dx\\)</span>, con <span class=\"math inline\">\\(\\Delta x = \\dfrac{2}{n}\\)</span> y <span class=\"math inline\">\\(x_i^* = \\dfrac{2i}{n}\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\int_0^2(1+x)^3\\,dx = \\left[\\dfrac{(1+x)^4}{4}\\right]_0^2\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(= \\dfrac{(1+2)^4}{4} - \\dfrac{(1+0)^4}{4} = \\dfrac{81}{4} - \\dfrac{1}{4} = \\dfrac{80}{4} = 20\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\sum_{i=1}^{n}\\left(1+\\frac{2i}{n}\\right)^3\\!\\left(\\frac{2}{n}\\right) = 20\\)</span>","correct":true,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(\\dfrac{81}{4}\\)</span>","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(16\\)</span>","correct":false,"originalIndex":5},{"text":"Esta suma representa <span class=\"math inline\">\\(\\int_0^2 x^3\\,dx\\)</span>","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ16_16"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ16_16",
  text: "<strong>Ejercicio 4.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\sum_{j=4}^{7} \\dfrac{2}{j}\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La suma tiene <span class=\"math inline\">\\(4\\)</span> términos: <span class=\"math inline\">\\(j=4,5,6,7\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\dfrac{2}{4} + \\dfrac{2}{5} + \\dfrac{2}{6} + \\dfrac{2}{7} = \\dfrac{1}{2} + \\dfrac{2}{5} + \\dfrac{1}{3} + \\dfrac{2}{7}\\)</span>","correct":true,"originalIndex":1},{"text":"Usando denominador común <span class=\"math inline\">\\(210\\)</span>: <span class=\"math inline\">\\(\\dfrac{105+84+70+60}{210} = \\dfrac{319}{210}\\)</span>","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(\\dfrac{319}{210} \\approx 1.519\\)</span>","correct":true,"originalIndex":3},{"text":"La suma tiene <span class=\"math inline\">\\(3\\)</span> términos","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(\\dfrac{2}{4+5+6+7} = \\dfrac{2}{22}\\)</span>","correct":false,"originalIndex":5}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ17_17"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ17_17",
  text: "<strong>Ejercicio 5.</strong> Evalúe <span class=\"math inline\">\\(\\displaystyle\\sum_{k=1}^{4} c\\)</span>, donde <span class=\"math inline\">\\(c\\)</span> es una constante. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Por el Teorema 4.2: <span class=\"math inline\">\\(\\displaystyle\\sum_{k=1}^{n}c = cn\\)</span>, entonces <span class=\"math inline\">\\(\\displaystyle\\sum_{k=1}^{4}c = 4c\\)</span>","correct":true,"originalIndex":0},{"text":"El resultado es <span class=\"math inline\">\\(\\mathbf{4c}\\)</span>","correct":true,"originalIndex":1},{"text":"La variable <span class=\"math inline\">\\(k\\)</span> no aparece en el sumando, por lo que cada uno de los <span class=\"math inline\">\\(4\\)</span> términos vale <span class=\"math inline\">\\(c\\)</span>","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(c^4\\)</span>","correct":false,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(c + 4\\)</span>","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(\\dfrac{4(4+1)}{2}c = 10c\\)</span>","correct":false,"originalIndex":5}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ18_18"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ18_18",
  text: "<strong>Ejercicio 6.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{4}\\left[(i-1)^2 + (i+1)^3\\right]\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Para <span class=\"math inline\">\\(i=1\\)</span>: <span class=\"math inline\">\\((0)^2 + (2)^3 = 0 + 8 = 8\\)</span>","correct":true,"originalIndex":0},{"text":"Para <span class=\"math inline\">\\(i=2\\)</span>: <span class=\"math inline\">\\((1)^2 + (3)^3 = 1 + 27 = 28\\)</span>","correct":true,"originalIndex":1},{"text":"Para <span class=\"math inline\">\\(i=3\\)</span>: <span class=\"math inline\">\\((2)^2 + (4)^3 = 4 + 64 = 68\\)</span>","correct":true,"originalIndex":2},{"text":"Para <span class=\"math inline\">\\(i=4\\)</span>: <span class=\"math inline\">\\((3)^2 + (5)^3 = 9 + 125 = 134\\)</span>","correct":true,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(8 + 28 + 68 + 134 = \\mathbf{238}\\)</span>","correct":true,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(200\\)</span>","correct":false,"originalIndex":5},{"text":"Para <span class=\"math inline\">\\(i=4\\)</span>: <span class=\"math inline\">\\((4)^2 + (4)^3 = 16 + 64 = 80\\)</span>","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ19_19"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ19_19",
  text: "<strong>Ejercicio 16.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{30}(-18)\\)</span> usando las propiedades de la notación sigma. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Por el Teorema 4.2: <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{n}c = cn\\)</span>, con <span class=\"math inline\">\\(c = -18\\)</span> y <span class=\"math inline\">\\(n = 30\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{30}(-18) = (-18)\\cdot 30 = -540\\)</span>","correct":true,"originalIndex":1},{"text":"El resultado es <span class=\"math inline\">\\(\\mathbf{-540}\\)</span>","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(540\\)</span>","correct":false,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(-18 + 30 = 12\\)</span>","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(-18^{30}\\)</span>","correct":false,"originalIndex":5}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ20_20"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ20_20",
  text: "<strong>Ejercicio 20.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{10}(i^2 - 1)\\)</span> usando las propiedades de la notación sigma. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{10}(i^2-1) = \\sum_{i=1}^{10}i^2 - \\sum_{i=1}^{10}1\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{10}i^2 = \\dfrac{10\\cdot11\\cdot21}{6} = 385\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{10}1 = 1\\cdot10 = 10\\)</span>","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(385 - 10 = \\mathbf{375}\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{10}i^2 = \\dfrac{10\\cdot11}{2} = 55\\)</span>","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(385\\)</span>","correct":false,"originalIndex":5}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ21_21"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ21_21",
  text: "<strong>Ejercicio 21.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{15} i(i-1)^2\\)</span> usando las propiedades de la notación sigma. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Expandiendo: <span class=\"math inline\">\\(i(i-1)^2 = i^3 - 2i^2 + i\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{15}i^3 = \\left[\\dfrac{15\\cdot16}{2}\\right]^2 = 120^2 = 14400\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{15}i^2 = \\dfrac{15\\cdot16\\cdot31}{6} = 1240\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{15}i = \\dfrac{15\\cdot16}{2} = 120\\)</span>","correct":true,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(14400 - 2(1240) + 120 = \\mathbf{12040}\\)</span>","correct":true,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(14400\\)</span>","correct":false,"originalIndex":5},{"text":"<span class=\"math inline\">\\(i(i-1)^2 = i^3 - i^2 + i\\)</span>","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ22_22"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ22_22",
  text: "<strong>Ejercicio 22.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{10} i(i^2 + 1)\\)</span> usando las propiedades de la notación sigma. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Expandiendo: <span class=\"math inline\">\\(i(i^2+1) = i^3 + i\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{10}i^3 = \\left[\\dfrac{10\\cdot11}{2}\\right]^2 = 55^2 = 3025\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{10}i = \\dfrac{10\\cdot11}{2} = 55\\)</span>","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(3025 + 55 = \\mathbf{3080}\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(i(i^2+1) = i^2 + i\\)</span>","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(3025\\)</span>","correct":false,"originalIndex":5},{"text":"<span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^{10}i^3 = \\dfrac{10\\cdot11\\cdot21}{6} = 385\\)</span>","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ23_23"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ23_23",
  text: "<strong>Ejercicio 29.</strong> Sea <span class=\"math inline\">\\(g(x) = 2x^2 - x - 1\\)</span> en <span class=\"math inline\">\\([2,\\,5]\\)</span>. Use <strong>6 rectángulos</strong> con puntos terminales <strong>derechos</strong> para aproximar el área bajo la curva. Seleccione las afirmaciones correctas:",
  answers: [{"text":"El ancho de cada rectángulo es <span class=\"math inline\">\\(\\Delta x = \\dfrac{5-2}{6} = \\dfrac{1}{2}\\)</span>","correct":true,"originalIndex":0},{"text":"Los puntos terminales derechos son <span class=\"math inline\">\\(2.5,\\;3,\\;3.5,\\;4,\\;4.5,\\;5\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(g(2.5)=9,\\;g(3)=14,\\;g(3.5)=20,\\;g(4)=27,\\;g(4.5)=35,\\;g(5)=44\\)</span>","correct":true,"originalIndex":2},{"text":"La aproximación es <span class=\"math inline\">\\(\\dfrac{1}{2}(9+14+20+27+35+44) = \\dfrac{149}{2} = 74.5\\)</span>","correct":true,"originalIndex":3},{"text":"El ancho de cada rectángulo es <span class=\"math inline\">\\(\\Delta x = \\dfrac{1}{3}\\)</span>","correct":false,"originalIndex":4},{"text":"La aproximación es <span class=\"math inline\">\\(149\\)</span>","correct":false,"originalIndex":5}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ24_24"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ24_24",
  text: "<strong>Ejercicio 30.</strong> Sea <span class=\"math inline\">\\(g(x) = x^2 + 1\\)</span> en <span class=\"math inline\">\\([1,\\,3]\\)</span>. Use <strong>8 rectángulos</strong> con puntos terminales <strong>derechos</strong> para aproximar el área bajo la curva. Seleccione las afirmaciones correctas:",
  answers: [{"text":"El ancho de cada rectángulo es <span class=\"math inline\">\\(\\Delta x = \\dfrac{3-1}{8} = \\dfrac{1}{4} = 0.25\\)</span>","correct":true,"originalIndex":0},{"text":"Los puntos terminales derechos son <span class=\"math inline\">\\(1.25,\\;1.5,\\;1.75,\\;2,\\;2.25,\\;2.5,\\;2.75,\\;3\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(g(2)=5\\)</span>, <span class=\"math inline\">\\(g(2.5)=7.25\\)</span>, <span class=\"math inline\">\\(g(3)=10\\)</span>","correct":true,"originalIndex":2},{"text":"La aproximación es <span class=\"math inline\">\\(0.25\\,(2.5625+3.25+4.0625+5+6.0625+7.25+8.5625+10) = 11.6875\\)</span>","correct":true,"originalIndex":3},{"text":"Como <span class=\"math inline\">\\(g\\)</span> es creciente en <span class=\"math inline\">\\([1,3]\\)</span>, los puntos terminales derechos <strong>sobreestiman</strong> el área real <span class=\"math inline\">\\(\\left(\\int_1^3(x^2+1)\\,dx = \\dfrac{32}{3}\\right)\\)</span>","correct":true,"originalIndex":4},{"text":"El ancho de cada rectángulo es <span class=\"math inline\">\\(\\Delta x = 0.5\\)</span>","correct":false,"originalIndex":5},{"text":"Como <span class=\"math inline\">\\(g\\)</span> es creciente, los puntos derechos subestiman el área","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ25_25"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ25_25",
  text: "<strong>Ejercicio 31.</strong> Sea <span class=\"math inline\">\\(f(x) = \\cos x\\)</span> en <span class=\"math inline\">\\(\\left[0,\\,\\dfrac{\\pi}{2}\\right]\\)</span>. Use <strong>4 rectángulos</strong> con puntos terminales <strong>derechos</strong> para aproximar el área bajo la curva. Seleccione las afirmaciones correctas:",
  answers: [{"text":"El ancho de cada rectángulo es <span class=\"math inline\">\\(\\Delta x = \\dfrac{\\pi/2}{4} = \\dfrac{\\pi}{8}\\)</span>","correct":true,"originalIndex":0},{"text":"Los puntos terminales derechos son <span class=\"math inline\">\\(\\dfrac{\\pi}{8},\\;\\dfrac{\\pi}{4},\\;\\dfrac{3\\pi}{8},\\;\\dfrac{\\pi}{2}\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(f\\!\\left(\\dfrac{\\pi}{2}\\right) = \\cos\\dfrac{\\pi}{2} = 0\\)</span>","correct":true,"originalIndex":2},{"text":"La aproximación es <span class=\"math inline\">\\(\\dfrac{\\pi}{8}\\left[\\cos\\dfrac{\\pi}{8}+\\cos\\dfrac{\\pi}{4}+\\cos\\dfrac{3\\pi}{8}+\\cos\\dfrac{\\pi}{2}\\right] \\approx 0.7908\\)</span>","correct":true,"originalIndex":3},{"text":"Como <span class=\"math inline\">\\(f = \\cos x\\)</span> es decreciente en <span class=\"math inline\">\\([0,\\pi/2]\\)</span>, los puntos derechos <strong>subestiman</strong> el área real <span class=\"math inline\">\\(\\left(\\int_0^{\\pi/2}\\cos x\\,dx = 1\\right)\\)</span>","correct":true,"originalIndex":4},{"text":"El ancho de cada rectángulo es <span class=\"math inline\">\\(\\Delta x = \\dfrac{\\pi}{4}\\)</span>","correct":false,"originalIndex":5},{"text":"Los puntos terminales derechos son <span class=\"math inline\">\\(0,\\;\\dfrac{\\pi}{8},\\;\\dfrac{\\pi}{4},\\;\\dfrac{3\\pi}{8}\\)</span>","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ26_26"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ26_26",
  text: "<strong>Ejercicio 39.</strong> Encuentre <span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty} s(n)\\)</span> donde <span class=\"math inline\">\\(s(n) = \\dfrac{18}{n^2}\\left[\\dfrac{n(n+1)}{2}\\right]\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(s(n) = \\dfrac{18}{n^2}\\cdot\\dfrac{n(n+1)}{2} = \\dfrac{9(n+1)}{n} = 9\\!\\left(1+\\dfrac{1}{n}\\right)\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\left(1+\\dfrac{1}{n}\\right) = 1\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}s(n) = 9\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}s(n) = 18\\)</span>","correct":false,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}s(n) = \\dfrac{9}{2}\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}s(n) = 0\\)</span>","correct":false,"originalIndex":5}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ27_27"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ27_27",
  text: "<strong>Ejercicio 40.</strong> Encuentre <span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty} s(n)\\)</span> donde <span class=\"math inline\">\\(s(n) = \\dfrac{1}{n^2}\\left[\\dfrac{n(n+1)}{2}\\right]\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(s(n) = \\dfrac{1}{n^2}\\cdot\\dfrac{n(n+1)}{2} = \\dfrac{n+1}{2n} = \\dfrac{1}{2}\\!\\left(1+\\dfrac{1}{n}\\right)\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\dfrac{1}{2}\\!\\left(1+\\dfrac{1}{n}\\right) = \\dfrac{1}{2}\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}s(n) = \\dfrac{1}{2}\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}s(n) = 1\\)</span>","correct":false,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}s(n) = 0\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}s(n) = \\dfrac{1}{4}\\)</span>","correct":false,"originalIndex":5}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ28_28"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ28_28",
  text: "<strong>Ejercicio 51.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\sum_{i=1}^{n}\\dfrac{(i-1)^2}{n^3}\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Con <span class=\"math inline\">\\(j = i-1\\)</span>: <span class=\"math inline\">\\(\\displaystyle\\frac{1}{n^3}\\sum_{i=1}^{n}(i-1)^2 = \\frac{1}{n^3}\\sum_{j=0}^{n-1}j^2 = \\frac{1}{n^3}\\cdot\\frac{(n-1)n(2n-1)}{6}\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(= \\dfrac{(n-1)(2n-1)}{6n^2} = \\dfrac{2n^2-3n+1}{6n^2}\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\frac{2n^2-3n+1}{6n^2} = \\frac{2}{6} = \\frac{1}{3}\\)</span>","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(\\mathbf{\\dfrac{1}{3}}\\)</span>","correct":true,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(\\dfrac{1}{6}\\)</span>","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(\\dfrac{2}{3}\\)</span>","correct":false,"originalIndex":5}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ29_29"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ29_29",
  text: "<strong>Ejercicio 52.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\sum_{i=1}^{n}\\left(1+\\dfrac{2i}{n}\\right)^2\\!\\left(\\dfrac{2}{n}\\right)\\)</span> e interprételo como un área. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Esta suma de Riemann representa <span class=\"math inline\">\\(\\int_0^2(1+x)^2\\,dx\\)</span>, con <span class=\"math inline\">\\(\\Delta x = \\dfrac{2}{n}\\)</span> y <span class=\"math inline\">\\(x_i^* = \\dfrac{2i}{n}\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\int_0^2(1+x)^2\\,dx = \\left[\\dfrac{(1+x)^3}{3}\\right]_0^2\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(= \\dfrac{(1+2)^3}{3} - \\dfrac{(1+0)^3}{3} = \\dfrac{27}{3} - \\dfrac{1}{3} = \\dfrac{26}{3}\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\sum_{i=1}^{n}\\left(1+\\frac{2i}{n}\\right)^2\\!\\left(\\frac{2}{n}\\right) = \\dfrac{26}{3}\\)</span>","correct":true,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(\\dfrac{27}{3} = 9\\)</span>","correct":false,"originalIndex":4},{"text":"Esta suma representa <span class=\"math inline\">\\(\\int_0^2 x^2\\,dx\\)</span>","correct":false,"originalIndex":5},{"text":"El resultado es <span class=\"math inline\">\\(\\dfrac{8}{3}\\)</span>","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```



```{=html}
<div class="quiz-placeholder" data-qid="quiz_AreaQ30_30"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_AreaQ30_30",
  text: "<strong>Ejercicio 53.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\sum_{i=1}^{n}\\left(1+\\dfrac{i}{n}\\right)\\!\\left(\\dfrac{2}{n}\\right)\\)</span> e interprételo como un área. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\dfrac{2}{n}\\displaystyle\\sum_{i=1}^{n}\\left(1+\\dfrac{i}{n}\\right) = \\dfrac{2}{n}\\left[n + \\dfrac{1}{n}\\cdot\\dfrac{n(n+1)}{2}\\right]\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(= 2 + \\dfrac{n+1}{n} \\xrightarrow{n\\to\\infty} 2 + 1 = 3\\)</span>","correct":true,"originalIndex":1},{"text":"El resultado es <span class=\"math inline\">\\(\\mathbf{3}\\)</span>","correct":true,"originalIndex":2},{"text":"Esta suma de Riemann representa <span class=\"math inline\">\\(\\int_0^2\\left(1+\\dfrac{x}{2}\\right)dx = \\left[x+\\dfrac{x^2}{4}\\right]_0^2 = 2+1 = 3\\)</span>","correct":true,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(2\\)</span>","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(4\\)</span>","correct":false,"originalIndex":5},{"text":"Esta suma representa <span class=\"math inline\">\\(\\int_0^1(1+x)\\,dx\\)</span>","correct":false,"originalIndex":6}],
  allowRetry: true,
  correctMsg: "Correcto!",
  incorrectMsg: "Incorrecto",
  submitButton: "Enviar Respuesta",
  inputType: "checkbox",
  randomOrder: true,
  isRank: false
});
</script>
```

