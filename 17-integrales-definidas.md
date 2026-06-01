---
title: "Evaluación: Integrales Definidas"
---







# Integrales Definidas





```{=html}
<div class="quiz-placeholder" data-qid="quiz_IntQ1_1"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ1_1",
  text: "Seleccione las afirmaciones correctas sobre la <strong>integral definida</strong> <span class=\"math inline\">\\(\\int_a^b f(x)\\,dx\\)</span>:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_a^b f(x)\\,dx = \\lim_{n\\to\\infty}\\sum_{i=1}^n f(x_i^*)\\,\\Delta x\\)</span>","correct":true,"originalIndex":0},{"text":"Cuando la partición es uniforme, <span class=\"math inline\">\\(\\Delta x = \\dfrac{b-a}{n}\\)</span>","correct":true,"originalIndex":1},{"text":"Si <span class=\"math inline\">\\(f(x)\\geq 0\\)</span> en <span class=\"math inline\">\\([a,b]\\)</span>, la integral definida representa el área de la región bajo la curva","correct":true,"originalIndex":2},{"text":"Si <span class=\"math inline\">\\(f\\)</span> es continua en <span class=\"math inline\">\\([a,b]\\)</span>, entonces <span class=\"math inline\">\\(f\\)</span> es integrable en <span class=\"math inline\">\\([a,b]\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_a^b f(x)\\,dx\\)</span> sólo existe cuando <span class=\"math inline\">\\(f(x)\\geq 0\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_a^b f(x)\\,dx\\)</span> es siempre un número positivo","correct":false,"originalIndex":5},{"text":"<span class=\"math inline\">\\(\\Delta x = \\dfrac{a-b}{n}\\)</span>","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ2_2"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ2_2",
  text: "<strong>Ejercicio 23.</strong> Evalúe <span class=\"math inline\">\\(\\displaystyle\\int_0^3 4\\,dx\\)</span> usando una fórmula geométrica. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La región bajo <span class=\"math inline\">\\(f(x)=4\\)</span> en <span class=\"math inline\">\\([0,3]\\)</span> es un <strong>rectángulo</strong> de base <span class=\"math inline\">\\(3\\)</span> y altura <span class=\"math inline\">\\(4\\)</span>","correct":true,"originalIndex":0},{"text":"Área del rectángulo <span class=\"math inline\">\\(= \\text{base}\\times\\text{altura} = 3\\times 4 = 12\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^3 4\\,dx = 12\\)</span>","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(3 + 4 = 7\\)</span>","correct":false,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(4^3 = 64\\)</span>","correct":false,"originalIndex":4},{"text":"La región es un triángulo de base <span class=\"math inline\">\\(3\\)</span> y altura <span class=\"math inline\">\\(4\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ3_3"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ3_3",
  text: "<strong>Ejercicio 25.</strong> Evalúe <span class=\"math inline\">\\(\\displaystyle\\int_0^4 x\\,dx\\)</span> usando una fórmula geométrica. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La región bajo <span class=\"math inline\">\\(f(x)=x\\)</span> en <span class=\"math inline\">\\([0,4]\\)</span> es un <strong>triángulo rectángulo</strong> con base <span class=\"math inline\">\\(4\\)</span> y altura <span class=\"math inline\">\\(f(4)=4\\)</span>","correct":true,"originalIndex":0},{"text":"Área del triángulo <span class=\"math inline\">\\(= \\dfrac{1}{2}(4)(4) = 8\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^4 x\\,dx = 8\\)</span>","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(16\\)</span>","correct":false,"originalIndex":3},{"text":"La región es un trapecio","correct":false,"originalIndex":4},{"text":"Área <span class=\"math inline\">\\(= (4)(4) = 16\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ4_4"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ4_4",
  text: "<strong>Ejercicio 26.</strong> Evalúe <span class=\"math inline\">\\(\\displaystyle\\int_0^4 \\dfrac{x}{2}\\,dx\\)</span> usando una fórmula geométrica. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La región bajo <span class=\"math inline\">\\(f(x)=\\dfrac{x}{2}\\)</span> en <span class=\"math inline\">\\([0,4]\\)</span> es un triángulo con base <span class=\"math inline\">\\(4\\)</span> y altura <span class=\"math inline\">\\(f(4)=2\\)</span>","correct":true,"originalIndex":0},{"text":"Área <span class=\"math inline\">\\(= \\dfrac{1}{2}(4)(2) = 4\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^4 \\dfrac{x}{2}\\,dx = 4\\)</span>","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(8\\)</span>","correct":false,"originalIndex":3},{"text":"La altura del triángulo es <span class=\"math inline\">\\(f(4)=4\\)</span>","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(2\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ5_5"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ5_5",
  text: "<strong>Ejercicio 27.</strong> Evalúe <span class=\"math inline\">\\(\\displaystyle\\int_0^6 (3x+4)\\,dx\\)</span> usando una fórmula geométrica. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f(x)=3x+4\\)</span> es lineal; la región bajo la curva en <span class=\"math inline\">\\([0,6]\\)</span> es un <strong>trapecio</strong>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f(0)=4\\)</span> y <span class=\"math inline\">\\(f(6)=3(6)+4=22\\)</span>","correct":true,"originalIndex":1},{"text":"Área del trapecio <span class=\"math inline\">\\(= \\dfrac{1}{2}(f(0)+f(6))\\cdot(6) = \\dfrac{1}{2}(4+22)(6) = 78\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^6(3x+4)\\,dx = 78\\)</span>","correct":true,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(54\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(f(6) = 18\\)</span>","correct":false,"originalIndex":5},{"text":"La región es un triángulo, no un trapecio","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ6_6"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ6_6",
  text: "<strong>Ejercicio 28.</strong> Evalúe <span class=\"math inline\">\\(\\displaystyle\\int_0^6 (6-x)\\,dx\\)</span> usando una fórmula geométrica. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f(x)=6-x\\)</span> es lineal con <span class=\"math inline\">\\(f(0)=6\\)</span> y <span class=\"math inline\">\\(f(6)=0\\)</span>; la región es un <strong>triángulo</strong>","correct":true,"originalIndex":0},{"text":"El triángulo tiene base <span class=\"math inline\">\\(6\\)</span> (en el eje <span class=\"math inline\">\\(x\\)</span>) y altura <span class=\"math inline\">\\(6\\)</span> (en el eje <span class=\"math inline\">\\(y\\)</span>)","correct":true,"originalIndex":1},{"text":"Área <span class=\"math inline\">\\(= \\dfrac{1}{2}(6)(6) = 18\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^6(6-x)\\,dx = 18\\)</span>","correct":true,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(36\\)</span>","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(6\\)</span>","correct":false,"originalIndex":5},{"text":"La región es un trapecio porque la función no comienza en cero","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ7_7"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ7_7",
  text: "<strong>Ejercicio 29.</strong> Evalúe <span class=\"math inline\">\\(\\displaystyle\\int_{-1}^{1}(1-|x|)\\,dx\\)</span> usando una fórmula geométrica. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La gráfica de <span class=\"math inline\">\\(f(x)=1-|x|\\)</span> forma un <strong>triángulo</strong> con vértices en <span class=\"math inline\">\\((-1,0)\\)</span>, <span class=\"math inline\">\\((0,1)\\)</span> y <span class=\"math inline\">\\((1,0)\\)</span>","correct":true,"originalIndex":0},{"text":"El triángulo tiene base <span class=\"math inline\">\\(2\\)</span> (de <span class=\"math inline\">\\(x=-1\\)</span> a <span class=\"math inline\">\\(x=1\\)</span>) y altura <span class=\"math inline\">\\(1\\)</span>","correct":true,"originalIndex":1},{"text":"Área <span class=\"math inline\">\\(= \\dfrac{1}{2}(2)(1) = 1\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_{-1}^{1}(1-|x|)\\,dx = 1\\)</span>","correct":true,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(2\\)</span>","correct":false,"originalIndex":4},{"text":"La región es un semicírculo de radio <span class=\"math inline\">\\(1\\)</span>","correct":false,"originalIndex":5},{"text":"El resultado es <span class=\"math inline\">\\(\\dfrac{1}{2}\\)</span>","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ8_8"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ8_8",
  text: "<strong>Ejercicio 31.</strong> Evalúe <span class=\"math inline\">\\(\\displaystyle\\int_{-7}^{7}\\sqrt{49-x^2}\\,dx\\)</span> usando una fórmula geométrica. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La ecuación <span class=\"math inline\">\\(y=\\sqrt{49-x^2}\\)</span> describe la <strong>semicircunferencia superior</strong> de radio <span class=\"math inline\">\\(7\\)</span> centrada en el origen","correct":true,"originalIndex":0},{"text":"El área bajo esta curva es la mitad del área de un círculo de radio <span class=\"math inline\">\\(7\\)</span>: <span class=\"math inline\">\\(\\dfrac{1}{2}\\pi(7)^2\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_{-7}^{7}\\sqrt{49-x^2}\\,dx = \\dfrac{49\\pi}{2}\\)</span>","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(49\\pi\\)</span>","correct":false,"originalIndex":3},{"text":"La región es un círculo completo de radio <span class=\"math inline\">\\(7\\)</span>","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(\\dfrac{7\\pi}{2}\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ9_9"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ9_9",
  text: "<strong>Ejercicios 37–38.</strong> Dados <span class=\"math inline\">\\(\\displaystyle\\int_2^4 x^3\\,dx = 60\\)</span>, <span class=\"math inline\">\\(\\displaystyle\\int_2^4 x\\,dx = 6\\)</span> y <span class=\"math inline\">\\(\\displaystyle\\int_2^4 dx = 2\\)</span>, evalúe las integrales. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^4(x-9)\\,dx = \\int_2^4 x\\,dx - 9\\int_2^4 dx = 6-9(2) = -12\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^4(x^3+4)\\,dx = \\int_2^4 x^3\\,dx + 4\\int_2^4 dx = 60+4(2) = 68\\)</span>","correct":true,"originalIndex":1},{"text":"Ambas integrales se resuelven aplicando la <strong>propiedad de linealidad</strong> de la integral definida","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^4(x-9)\\,dx = 6-9 = -3\\)</span>","correct":false,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^4(x^3+4)\\,dx = 60+4 = 64\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^4(x-9)\\,dx = 60-9 = 51\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ10_10"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ10_10",
  text: "<strong>Ejercicios 39–40.</strong> Dados <span class=\"math inline\">\\(\\displaystyle\\int_2^4 x^3\\,dx = 60\\)</span>, <span class=\"math inline\">\\(\\displaystyle\\int_2^4 x\\,dx = 6\\)</span> y <span class=\"math inline\">\\(\\displaystyle\\int_2^4 dx = 2\\)</span>, evalúe las integrales. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^4\\!\\left(\\frac{1}{2}x^3-3x+2\\right)dx = \\frac{1}{2}(60)-3(6)+2(2) = 30-18+4 = 16\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^4(10+4x-3x^3)\\,dx = 10(2)+4(6)-3(60) = 20+24-180 = -136\\)</span>","correct":true,"originalIndex":1},{"text":"Para el ejercicio 39 se usan las tres integrales dadas simultáneamente","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^4\\!\\left(\\frac{1}{2}x^3-3x+2\\right)dx = 32\\)</span>","correct":false,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^4(10+4x-3x^3)\\,dx = -116\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^4\\!\\left(\\frac{1}{2}x^3-3x+2\\right)dx = 30\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ11_11"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ11_11",
  text: "<strong>Ejercicio 42.</strong> Dadas <span class=\"math inline\">\\(\\displaystyle\\int_0^3 f(x)\\,dx = 4\\)</span> y <span class=\"math inline\">\\(\\displaystyle\\int_3^6 f(x)\\,dx = -1\\)</span>, evalúe las integrales. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^6 f(x)\\,dx = \\int_0^3 f\\,dx + \\int_3^6 f\\,dx = 4+(-1) = 3\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_6^3 f(x)\\,dx = -\\int_3^6 f(x)\\,dx = -(-1) = 1\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_3^3 f(x)\\,dx = 0\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_3^6(-5f(x))\\,dx = -5\\int_3^6 f\\,dx = -5(-1) = 5\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^6 f(x)\\,dx = 4\\cdot(-1) = -4\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_6^3 f(x)\\,dx = -1\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ12_12"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ12_12",
  text: "<strong>Ejercicio 43.</strong> Dadas <span class=\"math inline\">\\(\\displaystyle\\int_2^6 f(x)\\,dx = 10\\)</span> y <span class=\"math inline\">\\(\\displaystyle\\int_2^6 g(x)\\,dx = -2\\)</span>, evalúe las integrales. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^6[f(x)+g(x)]\\,dx = 10+(-2) = 8\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^6[g(x)-f(x)]\\,dx = -2-10 = -12\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^6 2g(x)\\,dx = 2(-2) = -4\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^6 3f(x)\\,dx = 3(10) = 30\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^6[f(x)+g(x)]\\,dx = 10\\cdot(-2) = -20\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^6 3f(x)\\,dx = 10+3 = 13\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ13_13"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ13_13",
  text: "<strong>Ejercicio 44.</strong> Dadas <span class=\"math inline\">\\(\\displaystyle\\int_{-1}^{1} f(x)\\,dx = 0\\)</span> y <span class=\"math inline\">\\(\\displaystyle\\int_0^1 f(x)\\,dx = 5\\)</span>, evalúe las integrales. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_{-1}^{0}f(x)\\,dx = \\int_{-1}^{1}f\\,dx - \\int_0^{1}f\\,dx = 0-5 = -5\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^1 f\\,dx - \\int_{-1}^0 f\\,dx = 5-(-5) = 10\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_{-1}^{1}3f(x)\\,dx = 3\\cdot 0 = 0\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^1 3f(x)\\,dx = 3\\cdot 5 = 15\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_{-1}^{0}f(x)\\,dx = 5\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_{-1}^{1}3f(x)\\,dx = 15\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ14_14"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ14_14",
  text: "<strong>Ejercicios 65–70 (¿Verdadero o falso?).</strong> Seleccione las afirmaciones correctas sobre propiedades de la integral definida:",
  answers: [{"text":"<strong>Ej. 65 — VERDADERO:</strong> <span class=\"math inline\">\\(\\displaystyle\\int_a^b[f(x)+g(x)]\\,dx = \\int_a^b f\\,dx + \\int_a^b g\\,dx\\)</span> (linealidad)","correct":true,"originalIndex":0},{"text":"<strong>Ej. 66 — FALSO:</strong> En general <span class=\"math inline\">\\(\\displaystyle\\int_a^b f(x)g(x)\\,dx \\neq \\left[\\int_a^b f\\,dx\\right]\\!\\left[\\int_a^b g\\,dx\\right]\\)</span>","correct":true,"originalIndex":1},{"text":"<strong>Ej. 67 — VERDADERO:</strong> Si la norma de la partición tiende a cero, el número de subintervalos tiende a infinito","correct":true,"originalIndex":2},{"text":"<strong>Ej. 68 — VERDADERO:</strong> Si <span class=\"math inline\">\\(f\\)</span> es creciente en <span class=\"math inline\">\\([a,b]\\)</span>, el valor mínimo de <span class=\"math inline\">\\(f(x)\\)</span> en <span class=\"math inline\">\\([a,b]\\)</span> es <span class=\"math inline\">\\(f(a)\\)</span>","correct":true,"originalIndex":3},{"text":"<strong>Ej. 69 — FALSO:</strong> <span class=\"math inline\">\\(\\displaystyle\\int_a^b f(x)\\,dx\\)</span> puede ser negativo si <span class=\"math inline\">\\(f(x)<0\\)</span>; no necesariamente es positivo","correct":true,"originalIndex":4},{"text":"<strong>Ej. 70 — VERDADERO:</strong> <span class=\"math inline\">\\(\\displaystyle\\int_2^2\\sin(x^2)\\,dx = 0\\)</span> porque los límites de integración son iguales","correct":true,"originalIndex":5},{"text":"<strong>Ej. 66 — VERDADERO:</strong> la integral de un producto es el producto de las integrales","correct":false,"originalIndex":6},{"text":"<strong>Ej. 69 — VERDADERO:</strong> la integral definida siempre es positiva","correct":false,"originalIndex":7}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ15_15"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ15_15",
  text: "<strong>Ejercicio 79.</strong> Calcule <span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\dfrac{1}{n^3}\\left[1^2+2^2+3^2+\\cdots+n^2\\right]\\)</span> usando una suma de Riemann apropiada. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\dfrac{1}{n^3}\\displaystyle\\sum_{i=1}^{n}i^2 = \\dfrac{1}{n^3}\\cdot\\dfrac{n(n+1)(2n+1)}{6}\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(= \\dfrac{(n+1)(2n+1)}{6n^2} = \\dfrac{1}{6}\\!\\left(1+\\dfrac{1}{n}\\right)\\!\\left(2+\\dfrac{1}{n}\\right) \\xrightarrow{n\\to\\infty} \\dfrac{2}{6} = \\dfrac{1}{3}\\)</span>","correct":true,"originalIndex":1},{"text":"Este límite equivale a la suma de Riemann de <span class=\"math inline\">\\(\\displaystyle\\int_0^1 x^2\\,dx\\)</span> con <span class=\"math inline\">\\(x_i = \\dfrac{i}{n}\\)</span> y <span class=\"math inline\">\\(\\Delta x = \\dfrac{1}{n}\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty}\\dfrac{1}{n^3}\\left[1^2+2^2+\\cdots+n^2\\right] = \\dfrac{1}{3}\\)</span>","correct":true,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(\\dfrac{1}{6}\\)</span>","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(\\dfrac{2}{3}\\)</span>","correct":false,"originalIndex":5},{"text":"El resultado es <span class=\"math inline\">\\(1\\)</span>","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ16_16"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ16_16",
  text: "<strong>Ejercicio 24.</strong> Evalúe <span class=\"math inline\">\\(\\displaystyle\\int_{-a}^{a} 4\\,dx\\)</span> (con <span class=\"math inline\">\\(a>0\\)</span>) usando una fórmula geométrica. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La región bajo <span class=\"math inline\">\\(f(x)=4\\)</span> en <span class=\"math inline\">\\([-a,a]\\)</span> es un rectángulo de base <span class=\"math inline\">\\(2a\\)</span> y altura <span class=\"math inline\">\\(4\\)</span>","correct":true,"originalIndex":0},{"text":"Área <span class=\"math inline\">\\(= 4 \\times 2a = 8a\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_{-a}^{a}4\\,dx = 8a\\)</span>","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(4a\\)</span>","correct":false,"originalIndex":3},{"text":"La base del rectángulo es <span class=\"math inline\">\\(a\\)</span>, no <span class=\"math inline\">\\(2a\\)</span>","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(4\\)</span>, independientemente de <span class=\"math inline\">\\(a\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ17_17"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ17_17",
  text: "<strong>Ejercicio 30.</strong> Evalúe <span class=\"math inline\">\\(\\displaystyle\\int_{-a}^{a}(a-|x|)\\,dx\\)</span> (con <span class=\"math inline\">\\(a>0\\)</span>) usando una fórmula geométrica. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La gráfica de <span class=\"math inline\">\\(f(x)=a-|x|\\)</span> en <span class=\"math inline\">\\([-a,a]\\)</span> forma un triángulo con vértices en <span class=\"math inline\">\\((-a,0)\\)</span>, <span class=\"math inline\">\\((0,a)\\)</span> y <span class=\"math inline\">\\((a,0)\\)</span>","correct":true,"originalIndex":0},{"text":"El triángulo tiene base <span class=\"math inline\">\\(2a\\)</span> y altura <span class=\"math inline\">\\(a\\)</span>","correct":true,"originalIndex":1},{"text":"Área <span class=\"math inline\">\\(= \\dfrac{1}{2}(2a)(a) = a^2\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_{-a}^{a}(a-|x|)\\,dx = a^2\\)</span>","correct":true,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(2a\\)</span>","correct":false,"originalIndex":4},{"text":"Área <span class=\"math inline\">\\(= \\dfrac{1}{2}(a)(a) = \\dfrac{a^2}{2}\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ18_18"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ18_18",
  text: "<strong>Ejercicio 32.</strong> Evalúe <span class=\"math inline\">\\(\\displaystyle\\int_{-r}^{r}\\sqrt{r^2-x^2}\\,dx\\)</span> (con <span class=\"math inline\">\\(r>0\\)</span>) usando una fórmula geométrica. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(y=\\sqrt{r^2-x^2}\\)</span> es la semicircunferencia superior de radio <span class=\"math inline\">\\(r\\)</span> centrada en el origen","correct":true,"originalIndex":0},{"text":"El área bajo esta curva es la mitad del área de un círculo de radio <span class=\"math inline\">\\(r\\)</span>: <span class=\"math inline\">\\(\\dfrac{\\pi r^2}{2}\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_{-r}^{r}\\sqrt{r^2-x^2}\\,dx = \\dfrac{\\pi r^2}{2}\\)</span>","correct":true,"originalIndex":2},{"text":"El resultado es <span class=\"math inline\">\\(\\pi r^2\\)</span>","correct":false,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(\\dfrac{\\pi r}{2}\\)</span>","correct":false,"originalIndex":4},{"text":"La región es un círculo completo de radio <span class=\"math inline\">\\(r\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ19_19"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ19_19",
  text: "<strong>Ejercicios 35–36.</strong> Dados <span class=\"math inline\">\\(\\displaystyle\\int_2^4 x^3\\,dx=60\\)</span>, <span class=\"math inline\">\\(\\displaystyle\\int_2^4 x\\,dx=6\\)</span> y <span class=\"math inline\">\\(\\displaystyle\\int_2^4 dx=2\\)</span>, evalúe las integrales. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^4 8x\\,dx = 8\\int_2^4 x\\,dx = 8(6) = 48\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^4 25\\,dx = 25\\int_2^4 dx = 25(2) = 50\\)</span>","correct":true,"originalIndex":1},{"text":"Ambas integrales aplican la propiedad de la constante multiplicativa","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^4 8x\\,dx = 8(4-2) = 16\\)</span>","correct":false,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^4 25\\,dx = 25\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_2^4 8x\\,dx = 8\\cdot60 = 480\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ20_20"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ20_20",
  text: "<strong>Ejercicio 41.</strong> Dadas <span class=\"math inline\">\\(\\displaystyle\\int_0^5 f(x)\\,dx = 10\\)</span> y <span class=\"math inline\">\\(\\displaystyle\\int_5^7 f(x)\\,dx = 3\\)</span>, evalúe las integrales. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^7 f(x)\\,dx = \\int_0^5 f\\,dx + \\int_5^7 f\\,dx = 10+3 = 13\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_5^0 f(x)\\,dx = -\\int_0^5 f(x)\\,dx = -10\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_5^5 f(x)\\,dx = 0\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^7 3f(x)\\,dx = 3\\int_0^7 f\\,dx = 3(13) = 39\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^7 f(x)\\,dx = 10-3 = 7\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^7 3f(x)\\,dx = 3(10) = 30\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ21_21"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ21_21",
  text: "<strong>Ejercicio 49 (Para pensar).</strong> Sea <span class=\"math inline\">\\(f\\)</span> continua en <span class=\"math inline\">\\([0,5]\\)</span> con <span class=\"math inline\">\\(\\displaystyle\\int_0^5 f(x)\\,dx = 4\\)</span>. Evalúe cada integral. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^5[f(x)+2]\\,dx = \\int_0^5 f\\,dx + 2\\int_0^5 dx = 4+2(5) = 14\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_{-2}^3 f(x+2)\\,dx = \\int_0^5 f(u)\\,du = 4\\)</span> (sustitución <span class=\"math inline\">\\(u=x+2\\)</span>)","correct":true,"originalIndex":1},{"text":"Si <span class=\"math inline\">\\(f\\)</span> es <strong>par</strong>: <span class=\"math inline\">\\(\\displaystyle\\int_{-5}^5 f(x)\\,dx = 2\\int_0^5 f\\,dx = 8\\)</span>","correct":true,"originalIndex":2},{"text":"Si <span class=\"math inline\">\\(f\\)</span> es <strong>impar</strong>: <span class=\"math inline\">\\(\\displaystyle\\int_{-5}^5 f(x)\\,dx = 0\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^5[f(x)+2]\\,dx = 4+2 = 6\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_{-2}^3 f(x+2)\\,dx = \\frac{4}{5}\\cdot3\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ22_22"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ22_22",
  text: "<strong>Ejercicio 50 (Para pensar).</strong> Sea <span class=\"math inline\">\\(f(x)=\\begin{cases}4 & x<4\\\\ x & x\\geq4\\end{cases}\\)</span>. Evalúe <span class=\"math inline\">\\(\\displaystyle\\int_0^8 f(x)\\,dx\\)</span> usando fórmulas geométricas. Seleccione las afirmaciones correctas:",
  answers: [{"text":"En <span class=\"math inline\">\\([0,4]\\)</span>: <span class=\"math inline\">\\(f(x)=4\\)</span>, que es un rectángulo de base <span class=\"math inline\">\\(4\\)</span> y altura <span class=\"math inline\">\\(4\\)</span>; área <span class=\"math inline\">\\(= 16\\)</span>","correct":true,"originalIndex":0},{"text":"En <span class=\"math inline\">\\([4,8]\\)</span>: <span class=\"math inline\">\\(f(x)=x\\)</span>, que es un trapecio con <span class=\"math inline\">\\(f(4)=4\\)</span>, <span class=\"math inline\">\\(f(8)=8\\)</span> y base <span class=\"math inline\">\\(4\\)</span>; área <span class=\"math inline\">\\(= \\frac{1}{2}(4+8)(4) = 24\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^8 f(x)\\,dx = 16+24 = 40\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^8 f(x)\\,dx = 32\\)</span>","correct":false,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_4^8 x\\,dx = 16\\)</span>","correct":false,"originalIndex":4},{"text":"El área en <span class=\"math inline\">\\([0,4]\\)</span> es <span class=\"math inline\">\\(f(4)\\times4 = 32\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ23_23"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ23_23",
  text: "<strong>Ejercicio 51 (Para pensar).</strong> Sea <span class=\"math inline\">\\(f(x)=\\begin{cases}6 & x>6\\\\ -\\frac{1}{2}x+9 & x\\leq6\\end{cases}\\)</span>. Evalúe <span class=\"math inline\">\\(\\displaystyle\\int_0^{12} f(x)\\,dx\\)</span> usando fórmulas geométricas. Seleccione las afirmaciones correctas:",
  answers: [{"text":"En <span class=\"math inline\">\\([0,6]\\)</span>: <span class=\"math inline\">\\(f(x)=-\\frac{x}{2}+9\\)</span> es lineal con <span class=\"math inline\">\\(f(0)=9\\)</span> y <span class=\"math inline\">\\(f(6)=6\\)</span>; la región es un trapecio","correct":true,"originalIndex":0},{"text":"Área del trapecio en <span class=\"math inline\">\\([0,6]\\)</span>: <span class=\"math inline\">\\(\\dfrac{1}{2}(9+6)(6) = 45\\)</span>","correct":true,"originalIndex":1},{"text":"En <span class=\"math inline\">\\([6,12]\\)</span>: <span class=\"math inline\">\\(f(x)=6\\)</span> es constante; área <span class=\"math inline\">\\(= 6\\times6 = 36\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^{12}f(x)\\,dx = 45+36 = 81\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^{12}f(x)\\,dx = 72\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^6\\!\\left(-\\frac{x}{2}+9\\right)dx = 54\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ24_24"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ24_24",
  text: "<strong>Ejercicio 57.</strong> ¿Cuál de los siguientes valores se aproxima mejor a <span class=\"math inline\">\\(\\displaystyle\\int_0^4\\sqrt{x}\\,dx\\)</span>? Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^4\\sqrt{x}\\,dx = \\left[\\frac{2}{3}x^{3/2}\\right]_0^4 = \\frac{2}{3}(4)^{3/2} = \\frac{2}{3}(8) = \\frac{16}{3}\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\dfrac{16}{3}\\approx 5.33\\)</span>, por lo que la mejor aproximación entre las opciones es <span class=\"math inline\">\\(\\mathbf{5}\\)</span>","correct":true,"originalIndex":1},{"text":"La mejor aproximación entre <span class=\"math inline\">\\(\\{5,\\,-3,\\,10,\\,2,\\,8\\}\\)</span> es <span class=\"math inline\">\\(\\mathbf{5}\\)</span>","correct":true,"originalIndex":2},{"text":"La mejor aproximación es <span class=\"math inline\">\\(8\\)</span>","correct":false,"originalIndex":3},{"text":"La mejor aproximación es <span class=\"math inline\">\\(2\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^4\\sqrt{x}\\,dx = 4\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ25_25"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ25_25",
  text: "<strong>Ejercicio 60.</strong> ¿Cuál de los siguientes valores se aproxima mejor a <span class=\"math inline\">\\(\\displaystyle\\int_0^9(1+\\sqrt{x})\\,dx\\)</span>? Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^9(1+\\sqrt{x})\\,dx = \\left[x+\\frac{2}{3}x^{3/2}\\right]_0^9\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(= 9+\\dfrac{2}{3}(9)^{3/2} = 9+\\dfrac{2}{3}(27) = 9+18 = 27\\)</span>","correct":true,"originalIndex":1},{"text":"La mejor aproximación entre <span class=\"math inline\">\\(\\{-3,\\,9,\\,27,\\,3\\}\\)</span> es <span class=\"math inline\">\\(\\mathbf{27}\\)</span>","correct":true,"originalIndex":2},{"text":"La mejor aproximación es <span class=\"math inline\">\\(9\\)</span>","correct":false,"originalIndex":3},{"text":"La mejor aproximación es <span class=\"math inline\">\\(3\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_0^9(1+\\sqrt{x})\\,dx = 18\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ26_26"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ26_26",
  text: "<strong>Ejercicio 71.</strong> Calcule la suma de Riemann para <span class=\"math inline\">\\(f(x)=x^2+3x\\)</span> en <span class=\"math inline\">\\([0,8]\\)</span> con la partición <span class=\"math inline\">\\(x_0=0,\\,x_1=1,\\,x_2=2,\\,x_3=7,\\,x_4=8\\)</span> y puntos <span class=\"math inline\">\\(c_1=1,\\,c_2=2,\\,c_3=5,\\,c_4=8\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Los anchos son <span class=\"math inline\">\\(\\Delta x_1=1,\\;\\Delta x_2=1,\\;\\Delta x_3=5,\\;\\Delta x_4=1\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f(c_1)=f(1)=1+3=4\\)</span>;\\quad <span class=\"math inline\">\\(f(c_2)=f(2)=4+6=10\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(f(c_3)=f(5)=25+15=40\\)</span>;\\quad <span class=\"math inline\">\\(f(c_4)=f(8)=64+24=88\\)</span>","correct":true,"originalIndex":2},{"text":"Suma de Riemann <span class=\"math inline\">\\(= 4(1)+10(1)+40(5)+88(1) = 4+10+200+88 = 302\\)</span>","correct":true,"originalIndex":3},{"text":"Suma de Riemann <span class=\"math inline\">\\(= 128\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\Delta x_3 = 3\\)</span> porque <span class=\"math inline\">\\(x_3-x_2 = 7-2\\)</span>… no, <span class=\"math inline\">\\(\\Delta x_3=5\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ27_27"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ27_27",
  text: "<strong>Ejercicio 73.</strong> Demuestre que <span class=\"math inline\">\\(\\displaystyle\\int_a^b x\\,dx = \\dfrac{b^2-a^2}{2}\\)</span> usando sumas de Riemann. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Con puntos terminales derechos <span class=\"math inline\">\\(x_i = a+i\\Delta x\\)</span> y <span class=\"math inline\">\\(\\Delta x=\\dfrac{b-a}{n}\\)</span>: <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^n x_i\\,\\Delta x = \\frac{b-a}{n}\\left[na + \\frac{b-a}{n}\\cdot\\frac{n(n+1)}{2}\\right]\\)</span>","correct":true,"originalIndex":0},{"text":"Simplificando: <span class=\"math inline\">\\(= (b-a)\\left[a+\\dfrac{(b-a)(n+1)}{2n}\\right]\\)</span>","correct":true,"originalIndex":1},{"text":"Tomando el límite cuando <span class=\"math inline\">\\(n\\to\\infty\\)</span>: <span class=\"math inline\">\\((b-a)\\left[a+\\dfrac{b-a}{2}\\right] = \\dfrac{(b-a)(a+b)}{2} = \\dfrac{b^2-a^2}{2}\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_a^b x\\,dx = \\dfrac{b^2-a^2}{2}\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_a^b x\\,dx = \\dfrac{b^2}{2}\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_a^b x\\,dx = b-a\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ28_28"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ28_28",
  text: "<strong>Ejercicio 74.</strong> Demuestre que <span class=\"math inline\">\\(\\displaystyle\\int_a^b x^2\\,dx = \\dfrac{b^3-a^3}{3}\\)</span> usando sumas de Riemann. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Con <span class=\"math inline\">\\(x_i = a+i\\Delta x\\)</span>, se tiene <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^n x_i^2\\,\\Delta x \\xrightarrow{n\\to\\infty} \\int_a^b x^2\\,dx\\)</span>","correct":true,"originalIndex":0},{"text":"El límite de la suma produce <span class=\"math inline\">\\((b-a)\\left[a^2+a(b-a)+\\dfrac{(b-a)^2}{3}\\right]\\)</span>","correct":true,"originalIndex":1},{"text":"Factorizando: <span class=\"math inline\">\\((b-a)\\cdot\\dfrac{a^2+ab+b^2}{3} = \\dfrac{(b-a)(a^2+ab+b^2)}{3} = \\dfrac{b^3-a^3}{3}\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_a^b x^2\\,dx = \\dfrac{b^3-a^3}{3}\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_a^b x^2\\,dx = \\dfrac{b^2-a^2}{2}\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(\\displaystyle\\int_a^b x^2\\,dx = \\dfrac{b^3}{3}\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ29_29"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ29_29",
  text: "<strong>Ejercicio 52 (Para discusión).</strong> Encuentre valores de <span class=\"math inline\">\\(a\\)</span> y <span class=\"math inline\">\\(b\\)</span> que hagan correcto cada enunciado. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Para <span class=\"math inline\">\\(\\displaystyle\\int_{-2}^1 f\\,dx + \\int_1^5 f\\,dx = \\int_a^b f\\,dx\\)</span>: la respuesta es <span class=\"math inline\">\\(a=-2,\\;b=5\\)</span> (propiedad aditiva de intervalos)","correct":true,"originalIndex":0},{"text":"Para <span class=\"math inline\">\\(\\displaystyle\\int_{-3}^3 f\\,dx + \\int_3^6 f\\,dx - \\int_a^b f\\,dx = \\int_{-1}^6 f\\,dx\\)</span>: despejando, <span class=\"math inline\">\\(\\int_a^b f\\,dx = \\int_{-3}^{-1}f\\,dx\\)</span>, entonces <span class=\"math inline\">\\(a=-3,\\;b=-1\\)</span>","correct":true,"originalIndex":1},{"text":"En el inciso <span class=\"math inline\">\\(a)\\)</span>, la propiedad utilizada es: <span class=\"math inline\">\\(\\int_a^c f\\,dx + \\int_c^b f\\,dx = \\int_a^b f\\,dx\\)</span>","correct":true,"originalIndex":2},{"text":"Para el inciso <span class=\"math inline\">\\(a)\\)</span>: <span class=\"math inline\">\\(a=1\\)</span> y <span class=\"math inline\">\\(b=5\\)</span>","correct":false,"originalIndex":3},{"text":"Para el inciso <span class=\"math inline\">\\(b)\\)</span>: <span class=\"math inline\">\\(a=-3\\)</span> y <span class=\"math inline\">\\(b=6\\)</span>","correct":false,"originalIndex":4},{"text":"Para el inciso <span class=\"math inline\">\\(a)\\)</span>: <span class=\"math inline\">\\(a=-2\\)</span> y <span class=\"math inline\">\\(b=1\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_IntQ30_30"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_IntQ30_30",
  text: "<strong>Ejercicios 53–54.</strong> Sea <span class=\"math inline\">\\(f\\)</span> una función <strong>decreciente</strong> en <span class=\"math inline\">\\([1,5]\\)</span> y <span class=\"math inline\">\\(\\sum_{i=1}^n f(x_i)\\Delta x\\)</span> una suma de Riemann con subintervalos iguales. Use <span class=\"math inline\">\\(<\\)</span>, <span class=\"math inline\">\\(>\\)</span> o <span class=\"math inline\">\\(=\\)</span> para comparar con <span class=\"math inline\">\\(\\displaystyle\\int_1^5 f(x)\\,dx\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Si <span class=\"math inline\">\\(x_i\\)</span> es el <strong>punto terminal izquierdo</strong> (Ej. 53): <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^n f(x_i)\\Delta x\\ \\mathbf{>}\\ \\int_1^5 f(x)\\,dx\\)</span> porque <span class=\"math inline\">\\(f\\)</span> decreciente <span class=\"math inline\">\\(\\Rightarrow\\)</span> valores izquierdos son mayores","correct":true,"originalIndex":0},{"text":"Si <span class=\"math inline\">\\(x_i\\)</span> es el <strong>punto terminal derecho</strong> (Ej. 54): <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^n f(x_i)\\Delta x\\ \\mathbf{<}\\ \\int_1^5 f(x)\\,dx\\)</span> porque <span class=\"math inline\">\\(f\\)</span> decreciente <span class=\"math inline\">\\(\\Rightarrow\\)</span> valores derechos son menores","correct":true,"originalIndex":1},{"text":"Para una función <strong>creciente</strong> en <span class=\"math inline\">\\([a,b]\\)</span>, la situación se invierte: puntos izquierdos subestiman y puntos derechos sobreestiman la integral","correct":true,"originalIndex":2},{"text":"Si <span class=\"math inline\">\\(x_i\\)</span> es punto izquierdo con <span class=\"math inline\">\\(f\\)</span> decreciente: la suma subestima la integral","correct":false,"originalIndex":3},{"text":"Si <span class=\"math inline\">\\(x_i\\)</span> es punto derecho con <span class=\"math inline\">\\(f\\)</span> decreciente: la suma sobreestima la integral","correct":false,"originalIndex":4},{"text":"Los puntos medios siempre dan exactamente el valor de la integral","correct":false,"originalIndex":5}],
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

