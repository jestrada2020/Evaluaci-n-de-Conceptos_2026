---
title: "Evaluación: Método de Newton"
---







# Método de Newton





```{=html}
<div class="quiz-placeholder" data-qid="quiz_NewtonQ1_1"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ1_1",
  text: "Seleccione las afirmaciones correctas sobre la fórmula del <strong>Método de Newton</strong>:",
  answers: [{"text":"<span class=\"math inline\">\\(x_{n+1} = x_n - \\dfrac{f(x_n)}{f'(x_n)}\\)</span>","correct":true,"originalIndex":0},{"text":"La fórmula requiere que <span class=\"math inline\">\\(f'(x_n) \\neq 0\\)</span>","correct":true,"originalIndex":1},{"text":"Geométricamente, <span class=\"math inline\">\\(x_{n+1}\\)</span> es el punto donde la recta tangente a <span class=\"math inline\">\\(f\\)</span> en <span class=\"math inline\">\\((x_n,\\, f(x_n))\\)</span> intersecta el eje <span class=\"math inline\">\\(x\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(x_{n+1} = x_n + \\dfrac{f(x_n)}{f'(x_n)}\\)</span>","correct":false,"originalIndex":3},{"text":"<span class=\"math inline\">\\(x_{n+1} = x_n - \\dfrac{f'(x_n)}{f(x_n)}\\)</span>","correct":false,"originalIndex":4},{"text":"El método siempre converge para cualquier <span class=\"math inline\">\\(x_1\\)</span> elegido","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ2_2"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ2_2",
  text: "<strong>Ejercicio 1.</strong> Aplique el Método de Newton a <span class=\"math inline\">\\(f(x) = x^2 - 5\\)</span> con <span class=\"math inline\">\\(x_1 = 2.2\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = 2x\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f(x_1) = f(2.2) = -0.16\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(f'(x_1) = f'(2.2) = 4.4\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(x_2 \\approx 2.2364\\)</span>","correct":true,"originalIndex":3},{"text":"El método converge a <span class=\"math inline\">\\(\\sqrt{5} \\approx 2.2361\\)</span>","correct":true,"originalIndex":4},{"text":"<span class=\"math inline\">\\(f(x_1) = 0.16\\)</span>","correct":false,"originalIndex":5},{"text":"<span class=\"math inline\">\\(x_2 \\approx 2.1636\\)</span>","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ3_3"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ3_3",
  text: "<strong>Ejercicio 2.</strong> Aplique el Método de Newton a <span class=\"math inline\">\\(f(x) = x^3 - 3\\)</span> con <span class=\"math inline\">\\(x_1 = 1.4\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = 3x^2\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f(x_1) = f(1.4) \\approx -0.256\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(f'(x_1) = f'(1.4) = 5.88\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(x_2 \\approx 1.4435\\)</span>","correct":true,"originalIndex":3},{"text":"El método converge a <span class=\"math inline\">\\(\\sqrt[3]{3} \\approx 1.4422\\)</span>","correct":true,"originalIndex":4},{"text":"<span class=\"math inline\">\\(f'(x) = 2x\\)</span>","correct":false,"originalIndex":5},{"text":"<span class=\"math inline\">\\(x_2 \\approx 1.3565\\)</span>","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ4_4"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ4_4",
  text: "<strong>Ejercicio 3.</strong> Aplique el Método de Newton a <span class=\"math inline\">\\(f(x) = \\cos x\\)</span> con <span class=\"math inline\">\\(x_1 = 1.6\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = -\\sin x\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(x_2 \\approx 1.5708 \\approx \\dfrac{\\pi}{2}\\)</span>","correct":true,"originalIndex":1},{"text":"La raíz de <span class=\"math inline\">\\(\\cos x\\)</span> más cercana a <span class=\"math inline\">\\(x_1 = 1.6\\)</span> es <span class=\"math inline\">\\(x = \\dfrac{\\pi}{2}\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(f'(x) = \\sin x\\)</span>","correct":false,"originalIndex":3},{"text":"<span class=\"math inline\">\\(x_2 \\approx 1.6292\\)</span>","correct":false,"originalIndex":4},{"text":"La raíz más cercana a <span class=\"math inline\">\\(x_1 = 1.6\\)</span> es <span class=\"math inline\">\\(x = \\pi\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ5_5"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ5_5",
  text: "<strong>Ejercicio 4.</strong> Aplique el Método de Newton a <span class=\"math inline\">\\(f(x) = \\tan x\\)</span> con <span class=\"math inline\">\\(x_1 = 0.1\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = \\sec^2 x\\)</span>","correct":true,"originalIndex":0},{"text":"La raíz de <span class=\"math inline\">\\(\\tan x\\)</span> más cercana a <span class=\"math inline\">\\(x_1 = 0.1\\)</span> es <span class=\"math inline\">\\(x = 0\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(x_2 \\approx 0.0007\\)</span>, el método converge muy rápido a <span class=\"math inline\">\\(x = 0\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(f'(x) = \\sec x \\tan x\\)</span>","correct":false,"originalIndex":3},{"text":"La raíz más cercana es <span class=\"math inline\">\\(x = \\pi\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(x_2 \\approx 0.2\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ6_6"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ6_6",
  text: "<strong>Ejercicio 7.</strong> Aproxime el cero de <span class=\"math inline\">\\(f(x) = x^3 + x - 1\\)</span> usando el Método de Newton. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = 3x^2 + 1\\)</span>","correct":true,"originalIndex":0},{"text":"Como <span class=\"math inline\">\\(f'(x) > 0\\)</span> para todo <span class=\"math inline\">\\(x\\)</span>, la función es estrictamente creciente y tiene exactamente una raíz real","correct":true,"originalIndex":1},{"text":"La raíz se encuentra en el intervalo <span class=\"math inline\">\\((0,\\,1)\\)</span>","correct":true,"originalIndex":2},{"text":"La raíz aproximada es <span class=\"math inline\">\\(x \\approx 0.6823\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(f'(x) = 3x^2\\)</span>","correct":false,"originalIndex":4},{"text":"La función tiene tres raíces reales","correct":false,"originalIndex":5},{"text":"La raíz aproximada es <span class=\"math inline\">\\(x \\approx 1.5\\)</span>","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ7_7"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ7_7",
  text: "<strong>Ejercicio 11.</strong> Aproxime los ceros de <span class=\"math inline\">\\(f(x) = x^3 - 3.9x^2 + 4.79x - 1.881\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = 3x^2 - 7.8x + 4.79\\)</span>","correct":true,"originalIndex":0},{"text":"La función tiene tres raíces reales","correct":true,"originalIndex":1},{"text":"Las raíces aproximadas son <span class=\"math inline\">\\(x \\approx 0.9\\)</span>, <span class=\"math inline\">\\(x \\approx 1.1\\)</span> y <span class=\"math inline\">\\(x \\approx 1.9\\)</span>","correct":true,"originalIndex":2},{"text":"La función tiene exactamente una raíz real","correct":false,"originalIndex":3},{"text":"Las raíces aproximadas son <span class=\"math inline\">\\(x \\approx 1\\)</span>, <span class=\"math inline\">\\(x \\approx 2\\)</span> y <span class=\"math inline\">\\(x \\approx 3\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(f'(x) = 3x^2 - 3.9x + 4.79\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ8_8"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ8_8",
  text: "<strong>Ejercicio 14.</strong> Aproxime el cero de <span class=\"math inline\">\\(f(x) = x^3 - \\cos x\\)</span> usando el Método de Newton. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = 3x^2 + \\sin x\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f(0) = -1 < 0\\)</span> y <span class=\"math inline\">\\(f(1) \\approx 0.46 > 0\\)</span>, por lo que hay una raíz en <span class=\"math inline\">\\((0,\\,1)\\)</span>","correct":true,"originalIndex":1},{"text":"La raíz aproximada es <span class=\"math inline\">\\(x \\approx 0.8655\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(f'(x) = 3x^2 - \\sin x\\)</span>","correct":false,"originalIndex":3},{"text":"La función no tiene raíces reales","correct":false,"originalIndex":4},{"text":"La raíz aproximada es <span class=\"math inline\">\\(x \\approx 1.5708\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ9_9"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ9_9",
  text: "<strong>Ejercicio 15.</strong> Encuentre la intersección de <span class=\"math inline\">\\(f(x) = 2x+1\\)</span> y <span class=\"math inline\">\\(g(x) = \\sqrt{x+4}\\)</span> usando el Método de Newton. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Se define <span class=\"math inline\">\\(h(x) = f(x) - g(x) = 2x + 1 - \\sqrt{x+4}\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(h'(x) = 2 - \\dfrac{1}{2\\sqrt{x+4}}\\)</span>","correct":true,"originalIndex":1},{"text":"La intersección ocurre aproximadamente en <span class=\"math inline\">\\(x \\approx 0.5687\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(h(x) = f(x) + g(x)\\)</span>","correct":false,"originalIndex":3},{"text":"La intersección ocurre en <span class=\"math inline\">\\(x = 2\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(h'(x) = 2 + \\dfrac{1}{2\\sqrt{x+4}}\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ10_10"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ10_10",
  text: "<strong>Ejercicio 19 — Regla de la mecánica.</strong> La regla para aproximar <span class=\"math inline\">\\(\\sqrt{a}\\)</span> con <span class=\"math inline\">\\(a>0\\)</span> es <span class=\"math inline\">\\(x_{n+1} = \\dfrac{1}{2}\\!\\left(x_n + \\dfrac{a}{x_n}\\right)\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La fórmula se obtiene aplicando el Método de Newton a <span class=\"math inline\">\\(f(x) = x^2 - a\\)</span>","correct":true,"originalIndex":0},{"text":"Para aproximar <span class=\"math inline\">\\(\\sqrt{5}\\)</span> con <span class=\"math inline\">\\(x_1 = 2\\)</span>: <span class=\"math inline\">\\(\\;x_2 = 2.25\\)</span>","correct":true,"originalIndex":1},{"text":"Para aproximar <span class=\"math inline\">\\(\\sqrt{7}\\)</span> con <span class=\"math inline\">\\(x_1 = 2.5\\)</span>: <span class=\"math inline\">\\(\\;x_2 = 2.65\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(f'(x) = 2x\\)</span> cuando <span class=\"math inline\">\\(f(x) = x^2 - a\\)</span>","correct":true,"originalIndex":3},{"text":"La fórmula es <span class=\"math inline\">\\(x_{n+1} = x_n + \\dfrac{a}{x_n}\\)</span>","correct":false,"originalIndex":4},{"text":"Para aproximar <span class=\"math inline\">\\(\\sqrt{5}\\)</span> con <span class=\"math inline\">\\(x_1 = 2\\)</span>: <span class=\"math inline\">\\(\\;x_2 = 2.5\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ11_11"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ11_11",
  text: "<strong>Ejercicio 21.</strong> Para <span class=\"math inline\">\\(y = 2x^3 - 6x^2 + 6x - 1\\)</span> con <span class=\"math inline\">\\(x_1 = 1\\)</span>, el Método de Newton falla. Seleccione las afirmaciones correctas que explican por qué:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = 6x^2 - 12x + 6 = 6(x-1)^2\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f'(x_1) = f'(1) = 0\\)</span>, lo que produce una división por cero en la fórmula","correct":true,"originalIndex":1},{"text":"La recta tangente a <span class=\"math inline\">\\(f\\)</span> en <span class=\"math inline\">\\(x_1 = 1\\)</span> es horizontal y no intersecta el eje <span class=\"math inline\">\\(x\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(f(1) = 1 \\neq 0\\)</span>, por lo que <span class=\"math inline\">\\(x_1=1\\)</span> no es la raíz","correct":true,"originalIndex":3},{"text":"El método falla porque <span class=\"math inline\">\\(f(1) = 0\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(f'(x) = 6x^2 - 12x\\)</span>","correct":false,"originalIndex":5},{"text":"El método converge lentamente a la raíz","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ12_12"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ12_12",
  text: "<strong>Ejercicio 22.</strong> Para <span class=\"math inline\">\\(y = x^3 - 2x - 2\\)</span> con <span class=\"math inline\">\\(x_1 = 0\\)</span>, el Método de Newton no converge. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = 3x^2 - 2\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(x_2 = 0 - \\dfrac{f(0)}{f'(0)} = 0 - \\dfrac{-2}{-2} = -1\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(x_3 = -1 - \\dfrac{f(-1)}{f'(-1)} = -1 - \\dfrac{-1}{1} = 0\\)</span>","correct":true,"originalIndex":2},{"text":"El método oscila indefinidamente entre <span class=\"math inline\">\\(0\\)</span> y <span class=\"math inline\">\\(-1\\)</span> sin converger","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(x_2 = 1\\)</span>","correct":false,"originalIndex":4},{"text":"El método converge rápidamente a la raíz","correct":false,"originalIndex":5},{"text":"<span class=\"math inline\">\\(f'(0) = 0\\)</span>","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ13_13"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ13_13",
  text: "<strong>Ejercicio 25 — Punto fijo.</strong> Aproxime el punto fijo de <span class=\"math inline\">\\(f(x) = \\cos x\\)</span> (un valor <span class=\"math inline\">\\(x_0\\)</span> tal que <span class=\"math inline\">\\(f(x_0) = x_0\\)</span>). Seleccione las afirmaciones correctas:",
  answers: [{"text":"Un punto fijo <span class=\"math inline\">\\(x_0\\)</span> satisface la ecuación <span class=\"math inline\">\\(\\cos(x_0) = x_0\\)</span>","correct":true,"originalIndex":0},{"text":"Para aplicar Newton se define <span class=\"math inline\">\\(g(x) = \\cos x - x\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(g'(x) = -\\sin x - 1\\)</span>","correct":true,"originalIndex":2},{"text":"El punto fijo aproximado es <span class=\"math inline\">\\(x_0 \\approx 0.7391\\)</span>","correct":true,"originalIndex":3},{"text":"Un punto fijo satisface <span class=\"math inline\">\\(\\cos(x_0) = 0\\)</span>","correct":false,"originalIndex":4},{"text":"El punto fijo es <span class=\"math inline\">\\(x_0 = \\dfrac{\\pi}{2} \\approx 1.5708\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ14_14"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ14_14",
  text: "<strong>Ejercicio 41 — ¿Verdadero o falso?</strong> <em>Los ceros de <span class=\"math inline\">\\(f(x) = p(x)/q(x)\\)</span> coinciden con los ceros de <span class=\"math inline\">\\(p(x)\\)</span>.</em>  Seleccione las afirmaciones correctas:",
  answers: [{"text":"El enunciado es <strong>VERDADERO</strong>","correct":true,"originalIndex":0},{"text":"Si <span class=\"math inline\">\\(p(x_0) = 0\\)</span> y <span class=\"math inline\">\\(q(x_0) \\neq 0\\)</span>, entonces <span class=\"math inline\">\\(f(x_0) = 0\\)</span>","correct":true,"originalIndex":1},{"text":"Los valores donde <span class=\"math inline\">\\(p(x_0) = q(x_0) = 0\\)</span> no son ceros de <span class=\"math inline\">\\(f\\)</span>, sino puntos donde <span class=\"math inline\">\\(f\\)</span> no está definida","correct":true,"originalIndex":2},{"text":"El enunciado es <strong>FALSO</strong>","correct":false,"originalIndex":3},{"text":"Los ceros de <span class=\"math inline\">\\(f\\)</span> incluyen los valores donde <span class=\"math inline\">\\(q(x) = 0\\)</span>","correct":false,"originalIndex":4}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ15_15"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ15_15",
  text: "<strong>Ejercicio 42 — ¿Verdadero o falso?</strong> <em>Si los coeficientes de una función polinomial son todos positivos, entonces el polinomio no tiene ceros positivos.</em>  Seleccione las afirmaciones correctas:",
  answers: [{"text":"El enunciado es <strong>VERDADERO</strong>","correct":true,"originalIndex":0},{"text":"Por la Regla de los Signos de Descartes, si no hay cambios de signo en los coeficientes, no hay ceros reales positivos","correct":true,"originalIndex":1},{"text":"Ejemplo: <span class=\"math inline\">\\(p(x) = x^2 + x + 1\\)</span> tiene todos los coeficientes positivos y no tiene raíces reales","correct":true,"originalIndex":2},{"text":"El enunciado es <strong>FALSO</strong>","correct":false,"originalIndex":3},{"text":"Un polinomio con coeficientes positivos puede tener ceros positivos","correct":false,"originalIndex":4}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ16_16"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ16_16",
  text: "<strong>Ejercicio 5.</strong> Aplique el Método de Newton a <span class=\"math inline\">\\(f(x) = x^3 + 4\\)</span> con <span class=\"math inline\">\\(x_1 = -1.5\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = 3x^2\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f(x_1) = f(-1.5) = -0.625\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(f'(x_1) = f'(-1.5) = 6.75\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(x_2 \\approx -1.5 - (-0.625/6.75) \\approx -1.4074\\)</span>","correct":true,"originalIndex":3},{"text":"El método converge a la raíz <span class=\"math inline\">\\(-\\sqrt[3]{4} \\approx -1.5874\\)</span>","correct":true,"originalIndex":4},{"text":"<span class=\"math inline\">\\(f'(x) = 3x^3\\)</span>","correct":false,"originalIndex":5},{"text":"<span class=\"math inline\">\\(f(x_1) = 0.625\\)</span>","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ17_17"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ17_17",
  text: "<strong>Ejercicio 6.</strong> Aplique el Método de Newton a <span class=\"math inline\">\\(f(x) = 2 - x^3\\)</span> con <span class=\"math inline\">\\(x_1 = 1.2\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = -3x^2\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f(x_1) = f(1.2) = 0.272\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(f'(x_1) = f'(1.2) = -4.32\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(x_2 \\approx 1.2 - (0.272/(-4.32)) \\approx 1.2630\\)</span>","correct":true,"originalIndex":3},{"text":"El método converge a <span class=\"math inline\">\\(\\sqrt[3]{2} \\approx 1.2599\\)</span>","correct":true,"originalIndex":4},{"text":"<span class=\"math inline\">\\(f'(x) = 3x^2\\)</span>","correct":false,"originalIndex":5},{"text":"<span class=\"math inline\">\\(x_2 \\approx 1.1370\\)</span>","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ18_18"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ18_18",
  text: "<strong>Ejercicio 8.</strong> Aplique el Método de Newton a <span class=\"math inline\">\\(f(x) = x^5 + x - 1\\)</span> con <span class=\"math inline\">\\(x_1 = 0.75\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = 5x^4 + 1\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f(x_1) = f(0.75) = 0.75^5 + 0.75 - 1 \\approx -0.0024\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(f'(x_1) = 5(0.75)^4 + 1 \\approx 2.5781\\)</span>","correct":true,"originalIndex":2},{"text":"El método converge a la raíz única <span class=\"math inline\">\\(x \\approx 0.7549\\)</span>","correct":true,"originalIndex":3},{"text":"Como <span class=\"math inline\">\\(f'(x) > 0\\)</span> para todo <span class=\"math inline\">\\(x\\)</span>, la función es estrictamente creciente y tiene exactamente una raíz real","correct":true,"originalIndex":4},{"text":"<span class=\"math inline\">\\(f'(x) = 5x^5 + 1\\)</span>","correct":false,"originalIndex":5},{"text":"El polinomio tiene tres raíces reales","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ19_19"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ19_19",
  text: "<strong>Ejercicio 12.</strong> Aplique el Método de Newton a <span class=\"math inline\">\\(f(x) = x^4 + x^3 - 1\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = 4x^3 + 3x^2\\)</span>","correct":true,"originalIndex":0},{"text":"Con <span class=\"math inline\">\\(x_1 = 0.8\\)</span>, el método converge a la raíz positiva <span class=\"math inline\">\\(x \\approx 0.8196\\)</span>","correct":true,"originalIndex":1},{"text":"Con <span class=\"math inline\">\\(x_1 = -1.4\\)</span>, el método converge a la raíz negativa <span class=\"math inline\">\\(x \\approx -1.3803\\)</span>","correct":true,"originalIndex":2},{"text":"El polinomio tiene exactamente dos raíces reales","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(f'(x) = 4x^4 + 3x^3\\)</span>","correct":false,"originalIndex":4},{"text":"El polinomio tiene cuatro raíces reales","correct":false,"originalIndex":5},{"text":"<span class=\"math inline\">\\(x_1 = 0\\)</span> es un buen punto de inicio","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ20_20"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ20_20",
  text: "<strong>Ejercicio 13.</strong> Considere <span class=\"math inline\">\\(f(x) = -x + \\sin x\\)</span>. ¿Qué ocurre al aplicar el Método de Newton? Seleccione las afirmaciones correctas:",
  answers: [{"text":"La única raíz de <span class=\"math inline\">\\(f\\)</span> es <span class=\"math inline\">\\(x = 0\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f'(x) = -1 + \\cos x\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(f'(0) = -1 + \\cos(0) = 0\\)</span>, por lo que el método falla si <span class=\"math inline\">\\(x_1 = 0\\)</span>","correct":true,"originalIndex":2},{"text":"El método de Newton no puede aplicarse directamente con <span class=\"math inline\">\\(x_1 = 0\\)</span> porque hay división por cero","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(f'(x) = 1 + \\cos x\\)</span>","correct":false,"originalIndex":4},{"text":"El método siempre converge a <span class=\"math inline\">\\(x = 0\\)</span> independientemente de <span class=\"math inline\">\\(x_1\\)</span>","correct":false,"originalIndex":5},{"text":"La función no tiene raíces reales","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ21_21"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ21_21",
  text: "<strong>Ejercicio 16.</strong> Encuentre la intersección de <span class=\"math inline\">\\(f(x) = 3 - x\\)</span> y <span class=\"math inline\">\\(g(x) = \\dfrac{1}{x^2 + 1}\\)</span> usando el Método de Newton. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Se resuelve <span class=\"math inline\">\\(h(x) = f(x) - g(x) = 3 - x - \\dfrac{1}{x^2+1} = 0\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(h'(x) = -1 + \\dfrac{2x}{(x^2+1)^2}\\)</span>","correct":true,"originalIndex":1},{"text":"Con <span class=\"math inline\">\\(x_1 = 2.5\\)</span>, el método converge a <span class=\"math inline\">\\(x \\approx 2.89\\)</span>","correct":true,"originalIndex":2},{"text":"En el punto de intersección, <span class=\"math inline\">\\(y = 3 - 2.89 \\approx 0.11\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(h'(x) = -1 - \\dfrac{2x}{(x^2+1)^2}\\)</span>","correct":false,"originalIndex":4},{"text":"Las curvas se intersectan en dos puntos","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ22_22"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ22_22",
  text: "<strong>Ejercicio 17.</strong> Encuentre la intersección de <span class=\"math inline\">\\(f(x) = x\\)</span> y <span class=\"math inline\">\\(g(x) = \\tan x\\)</span> (con <span class=\"math inline\">\\(x > 0\\)</span>) usando el Método de Newton. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Se resuelve <span class=\"math inline\">\\(h(x) = \\tan x - x = 0\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(h'(x) = \\sec^2 x - 1 = \\tan^2 x\\)</span>","correct":true,"originalIndex":1},{"text":"La intersección positiva más pequeña (distinta del origen) es <span class=\"math inline\">\\(x \\approx 4.4934\\)</span>","correct":true,"originalIndex":2},{"text":"Con <span class=\"math inline\">\\(x_1 = 4.5\\)</span>, el método converge a <span class=\"math inline\">\\(x \\approx 4.4934\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(h'(x) = \\sec^2 x + 1\\)</span>","correct":false,"originalIndex":4},{"text":"La función <span class=\"math inline\">\\(\\tan x - x\\)</span> no tiene raíces positivas","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ23_23"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ23_23",
  text: "<strong>Ejercicio 23.</strong> Aplique el Método de Newton a <span class=\"math inline\">\\(f(x) = -x^3 + 6x^2 - 10x + 6\\)</span> con <span class=\"math inline\">\\(x_1 = 2\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = -3x^2 + 12x - 10\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f(2) = -8 + 24 - 20 + 6 = 2\\)</span>","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(f'(2) = -12 + 24 - 10 = 2\\)</span>","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(x_2 = 2 - 2/2 = 1\\)</span>, y luego <span class=\"math inline\">\\(x_3 = 2\\)</span>; el método cicla indefinidamente entre 1 y 2","correct":true,"originalIndex":3},{"text":"Este ejemplo muestra que el Método de Newton puede fallar en converger","correct":true,"originalIndex":4},{"text":"<span class=\"math inline\">\\(f(2) = 0\\)</span>, es decir, <span class=\"math inline\">\\(x = 2\\)</span> ya es una raíz","correct":false,"originalIndex":5},{"text":"El método siempre converge si <span class=\"math inline\">\\(x_1\\)</span> es cercano a la raíz","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ24_24"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ24_24",
  text: "<strong>Ejercicio 24.</strong> Aplique el Método de Newton a <span class=\"math inline\">\\(f(x) = 2\\sin x + \\cos 2x\\)</span> con <span class=\"math inline\">\\(x_1 = 3\\pi/2\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = 2\\cos x - 2\\sin 2x\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f'(3\\pi/2) = 2\\cos(3\\pi/2) - 2\\sin(3\\pi) = 0\\)</span>","correct":true,"originalIndex":1},{"text":"El método falla con <span class=\"math inline\">\\(x_1 = 3\\pi/2\\)</span> porque <span class=\"math inline\">\\(f'(x_1) = 0\\)</span> implica división por cero","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(f(3\\pi/2) = 2(-1) + \\cos(3\\pi) = -2 + 1 = -1 \\neq 0\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(f'(x) = 2\\cos x + 2\\sin 2x\\)</span>","correct":false,"originalIndex":4},{"text":"El método converge normalmente desde <span class=\"math inline\">\\(x_1 = 3\\pi/2\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ25_25"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ25_25",
  text: "<strong>Ejercicio 26.</strong> Use el Método de Newton para encontrar el punto fijo de <span class=\"math inline\">\\(g(x) = \\cot x\\)</span> en <span class=\"math inline\">\\((0,\\pi)\\)</span>, es decir, el valor <span class=\"math inline\">\\(x\\)</span> tal que <span class=\"math inline\">\\(x = \\cot x\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Se resuelve <span class=\"math inline\">\\(f(x) = x - \\cot x = 0\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f'(x) = 1 + \\csc^2 x\\)</span>","correct":true,"originalIndex":1},{"text":"Con <span class=\"math inline\">\\(x_1 = 0.9\\)</span>, el método converge a <span class=\"math inline\">\\(x \\approx 0.8603\\)</span>","correct":true,"originalIndex":2},{"text":"En el punto fijo se cumple que <span class=\"math inline\">\\(x = \\cot x \\approx 0.8603\\)</span>","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(f'(x) = 1 - \\csc^2 x\\)</span>","correct":false,"originalIndex":4},{"text":"La ecuación <span class=\"math inline\">\\(x = \\cot x\\)</span> no tiene solución en <span class=\"math inline\">\\((0,\\pi)\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ26_26"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ26_26",
  text: "<strong>Ejercicio 27.</strong> Muestre que la fórmula de recurrencia del Método de Newton aplicada a <span class=\"math inline\">\\(f(x) = \\dfrac{1}{x} - a\\)</span> produce <span class=\"math inline\">\\(x_{n+1} = x_n(2 - ax_n)\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = -\\dfrac{1}{x^2}\\)</span>","correct":true,"originalIndex":0},{"text":"Aplicando la fórmula: <span class=\"math inline\">\\(x_{n+1} = x_n - \\dfrac{1/x_n - a}{-1/x_n^2}\\)</span>","correct":true,"originalIndex":1},{"text":"Simplificando: <span class=\"math inline\">\\(x_{n+1} = x_n + x_n^2\\left(\\dfrac{1}{x_n} - a\\right) = x_n(2 - ax_n)\\)</span>","correct":true,"originalIndex":2},{"text":"Esta fórmula permite calcular <span class=\"math inline\">\\(1/a\\)</span> sin realizar divisiones","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(f'(x) = \\dfrac{1}{x^2}\\)</span>","correct":false,"originalIndex":4},{"text":"La fórmula resultante es <span class=\"math inline\">\\(x_{n+1} = x_n(1 - ax_n)\\)</span>","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ27_27"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ27_27",
  text: "<strong>Ejercicio 28.</strong> Use la fórmula <span class=\"math inline\">\\(x_{n+1} = x_n(2 - ax_n)\\)</span> (derivada del ejercicio anterior) para aproximar <span class=\"math inline\">\\(1/3\\)</span> y <span class=\"math inline\">\\(1/11\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Para <span class=\"math inline\">\\(a = 3\\)</span> con <span class=\"math inline\">\\(x_1 = 0.3\\)</span>: <span class=\"math inline\">\\(x_2 = 0.3(2 - 0.9) = 0.33\\)</span>","correct":true,"originalIndex":0},{"text":"Para <span class=\"math inline\">\\(a = 3\\)</span>, el método converge a <span class=\"math inline\">\\(1/3 \\approx 0.3333\\)</span>","correct":true,"originalIndex":1},{"text":"Para <span class=\"math inline\">\\(a = 11\\)</span> con <span class=\"math inline\">\\(x_1 = 0.09\\)</span>: <span class=\"math inline\">\\(x_2 = 0.09(2 - 0.99) = 0.0909\\)</span>","correct":true,"originalIndex":2},{"text":"Para <span class=\"math inline\">\\(a = 11\\)</span>, el método converge a <span class=\"math inline\">\\(1/11 \\approx 0.0909\\)</span>","correct":true,"originalIndex":3},{"text":"La convergencia requiere que <span class=\"math inline\">\\(x_1\\)</span> sea una aproximación inicial razonable de <span class=\"math inline\">\\(1/a\\)</span>","correct":true,"originalIndex":4},{"text":"Para <span class=\"math inline\">\\(a = 3\\)</span>, el método converge a <span class=\"math inline\">\\(1/4\\)</span>","correct":false,"originalIndex":5},{"text":"La fórmula solo funciona para <span class=\"math inline\">\\(a\\)</span> entero","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ28_28"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ28_28",
  text: "<strong>Ejercicio 29.</strong> Aplique el Método de Newton a <span class=\"math inline\">\\(f(x) = x^3 - 3x^2 + 3\\)</span> para encontrar sus raíces. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = 3x^2 - 6x = 3x(x-2)\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f\\)</span> tiene puntos críticos en <span class=\"math inline\">\\(x = 0\\)</span> (máximo local) y <span class=\"math inline\">\\(x = 2\\)</span> (mínimo local)","correct":true,"originalIndex":1},{"text":"El polinomio tiene tres raíces reales distintas","correct":true,"originalIndex":2},{"text":"La elección de <span class=\"math inline\">\\(x_1\\)</span> determina hacia cuál raíz converge el método","correct":true,"originalIndex":3},{"text":"Si <span class=\"math inline\">\\(x_1 = 0\\)</span> o <span class=\"math inline\">\\(x_1 = 2\\)</span>, el método falla porque <span class=\"math inline\">\\(f'(x_1) = 0\\)</span>","correct":true,"originalIndex":4},{"text":"<span class=\"math inline\">\\(f'(x) = 3x^2 - 6x + 3\\)</span>","correct":false,"originalIndex":5},{"text":"El polinomio tiene una única raíz real","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ29_29"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ29_29",
  text: "<strong>Ejercicio 33.</strong> Use el Método de Newton para encontrar el punto crítico de <span class=\"math inline\">\\(f(x) = x\\cos x\\)</span> en <span class=\"math inline\">\\((0,\\pi)\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = \\cos x - x\\sin x\\)</span>","correct":true,"originalIndex":0},{"text":"Se necesita resolver <span class=\"math inline\">\\(f'(x) = 0\\)</span>, es decir, <span class=\"math inline\">\\(\\cos x - x\\sin x = 0\\)</span>","correct":true,"originalIndex":1},{"text":"La ecuación equivale a <span class=\"math inline\">\\(\\cot x = x\\)</span>","correct":true,"originalIndex":2},{"text":"Aplicando el Método de Newton a <span class=\"math inline\">\\(g(x) = \\cos x - x\\sin x\\)</span> con <span class=\"math inline\">\\(x_1 = 0.9\\)</span>","correct":true,"originalIndex":3},{"text":"El punto crítico está en <span class=\"math inline\">\\(x \\approx 0.8603\\)</span>","correct":true,"originalIndex":4},{"text":"<span class=\"math inline\">\\(f'(x) = \\cos x + x\\sin x\\)</span>","correct":false,"originalIndex":5},{"text":"La ecuación <span class=\"math inline\">\\(\\cot x = x\\)</span> no tiene solución en <span class=\"math inline\">\\((0,\\pi)\\)</span>","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_NewtonQ30_30"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_NewtonQ30_30",
  text: "<strong>Ejercicio 43 — ¿Verdadero o falso?</strong> <em>Si <span class=\"math inline\">\\(f\\)</span> es una función cúbica (polinomio de grado 3) tal que <span class=\"math inline\">\\(f'(x) \\neq 0\\)</span> para todo <span class=\"math inline\">\\(x\\)</span>, entonces el Método de Newton aplicado a <span class=\"math inline\">\\(f\\)</span> converge desde cualquier punto inicial <span class=\"math inline\">\\(x_1\\)</span>.</em> Seleccione las afirmaciones correctas:",
  answers: [{"text":"El enunciado es <strong>VERDADERO</strong>","correct":true,"originalIndex":0},{"text":"Si <span class=\"math inline\">\\(f'(x) \\neq 0\\)</span> para todo <span class=\"math inline\">\\(x\\)</span>, entonces <span class=\"math inline\">\\(f\\)</span> es estrictamente monótona y tiene exactamente una raíz real","correct":true,"originalIndex":1},{"text":"Al ser <span class=\"math inline\">\\(f\\)</span> cúbica monótona, la tangente en cualquier punto apunta siempre hacia la raíz, garantizando convergencia","correct":true,"originalIndex":2},{"text":"El enunciado es <strong>FALSO</strong>","correct":false,"originalIndex":3},{"text":"Una función cúbica siempre tiene tres raíces reales, lo que puede confundir al método","correct":false,"originalIndex":4},{"text":"El Método de Newton nunca converge si <span class=\"math inline\">\\(f\\)</span> es de grado mayor que 2","correct":false,"originalIndex":5}],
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

