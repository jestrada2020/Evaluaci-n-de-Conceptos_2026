---
title: "Evaluación: Solución de Problemas (Integración)"
---







# Solución de Problemas





```{=html}
<div class="quiz-placeholder" data-qid="quiz_ProbQ1_1"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ1_1",
  text: "<strong>Ejercicio 1 (a).</strong> Sea la función <span class=\"math inline\">\\(L(x) = \\displaystyle\\int_1^x \\dfrac{1}{t}\\,dt\\)</span> definida para <span class=\"math inline\">\\(x > 0\\)</span>. Evalúe <span class=\"math inline\">\\(L(1)\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"<span class=\"math inline\">\\(L(1) = 0\\)</span>","correct":true,"originalIndex":0},{"text":"Por definición, si los límites inferior y superior de integración coinciden, el valor de la integral es cero: <span class=\"math inline\">\\(\\displaystyle\\int_a^a f(t)\\,dt = 0\\)</span>.","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(L(1) = 1\\)</span>","correct":false,"originalIndex":2},{"text":"<span class=\"math inline\">\\(L(1) = \\ln(0)\\)</span>","correct":false,"originalIndex":3},{"text":"La integral en <span class=\"math inline\">\\(x=1\\)</span> diverge o no está definida.","correct":false,"originalIndex":4}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ2_2"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ2_2",
  text: "<strong>Ejercicio 1 (b).</strong> Determine la derivada <span class=\"math inline\">\\(L'(x)\\)</span> de la función <span class=\"math inline\">\\(L(x) = \\displaystyle\\int_1^x \\dfrac{1}{t}\\,dt\\)</span> para <span class=\"math inline\">\\(x > 0\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Por el Teorema Fundamental del Cálculo Parte 1, la derivada es <span class=\"math inline\">\\(L'(x) = \\dfrac{1}{x}\\)</span>.","correct":true,"originalIndex":0},{"text":"Dado que <span class=\"math inline\">\\(L'(x) > 0\\)</span> para todo <span class=\"math inline\">\\(x > 0\\)</span>, la función <span class=\"math inline\">\\(L(x)\\)</span> es estrictamente creciente en su dominio.","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(L'(x) = \\ln x\\)</span>","correct":false,"originalIndex":2},{"text":"<span class=\"math inline\">\\(L'(x) = -\\dfrac{1}{x^2}\\)</span>","correct":false,"originalIndex":3},{"text":"<span class=\"math inline\">\\(L'(x) = \\dfrac{1}{t}\\)</span>","correct":false,"originalIndex":4}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ3_3"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ3_3",
  text: "<strong>Ejercicio 1 (d).</strong> Se desea demostrar algebraicamente que <span class=\"math inline\">\\(L(x_1 x_2) = L(x_1) + L(x_2)\\)</span> para <span class=\"math inline\">\\(x_1, x_2 > 0\\)</span> usando la definición <span class=\"math inline\">\\(L(x) = \\displaystyle\\int_1^x \\dfrac{1}{t}\\,dt\\)</span>. Seleccione las afirmaciones correctas sobre los pasos válidos de esta demostración:",
  answers: [{"text":"Se separa la integral en dos partes usando la propiedad de aditividad del intervalo: <span class=\"math inline\">\\(L(x_1 x_2) = \\displaystyle\\int_1^{x_1} \\dfrac{1}{t}\\,dt + \\int_{x_1}^{x_1 x_2} \\dfrac{1}{t}\\,dt\\)</span>.","correct":true,"originalIndex":0},{"text":"En la segunda integral, se realiza el cambio de variable lineal <span class=\"math inline\">\\(t = x_1 y\\)</span>, de donde <span class=\"math inline\">\\(dt = x_1 dy\\)</span>.","correct":true,"originalIndex":1},{"text":"Los límites de integración para <span class=\"math inline\">\\(t\\)</span> se transforman en límites para <span class=\"math inline\">\\(y\\)</span>: si <span class=\"math inline\">\\(t=x_1 \\Rightarrow y=1\\)</span>, y si <span class=\"math inline\">\\(t=x_1 x_2 \\Rightarrow y=x_2\\)</span>.","correct":true,"originalIndex":2},{"text":"Al sustituir, la segunda integral se simplifica a: <span class=\"math inline\">\\(\\displaystyle\\int_{x_1}^{x_1 x_2} \\dfrac{1}{t}\\,dt = \\int_1^{x_2} \\dfrac{1}{x_1 y} (x_1 dy) = \\int_1^{x_2} \\dfrac{1}{y}\\,dy = L(x_2)\\)</span>.","correct":true,"originalIndex":3},{"text":"El cambio de variable correcto es <span class=\"math inline\">\\(t = \\dfrac{y}{x_1}\\)</span>.","correct":false,"originalIndex":4},{"text":"La segunda integral se reduce directamente a <span class=\"math inline\">\\(x_1 L(x_2)\\)</span> sin simplificar diferencial.","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ4_4"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ4_4",
  text: "<strong>Ejercicio 2 (b).</strong> Calcule el límite <span class=\"math inline\">\\(\\displaystyle\\lim_{x\\to 2} \\dfrac{\\displaystyle\\int_2^x \\sin(t^2)\\,dt}{x-2}\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Al evaluar directamente en <span class=\"math inline\">\\(x=2\\)</span>, se obtiene la forma indeterminada <span class=\"math inline\">\\(0/0\\)</span>.","correct":true,"originalIndex":0},{"text":"Aplicando la regla de L\\'Hôpital, la derivada del numerador respecto a <span class=\"math inline\">\\(x\\)</span> es <span class=\"math inline\">\\(\\sin(x^2)\\)</span> por el Teorema Fundamental del Cálculo.","correct":true,"originalIndex":1},{"text":"La derivada del denominador respecto a <span class=\"math inline\">\\(x\\)</span> es <span class=\"math inline\">\\(1\\)</span>.","correct":true,"originalIndex":2},{"text":"El valor exacto del límite es <span class=\"math inline\">\\(\\sin(4) \\approx -0.7568\\)</span>.","correct":true,"originalIndex":3},{"text":"La derivada del numerador es <span class=\"math inline\">\\(\\cos(x^2)\\)</span>.","correct":false,"originalIndex":4},{"text":"El límite es <span class=\"math inline\">\\(\\cos(4)\\)</span>.","correct":false,"originalIndex":5},{"text":"El límite diverge a infinito.","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ5_5"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ5_5",
  text: "<strong>Ejercicio 20 (a).</strong> Sea la función integral del seno definida por <span class=\"math inline\">\\(\\operatorname{Si}(x) = \\displaystyle\\int_0^x \\dfrac{\\sin t}{t}\\,dt\\)</span>. Halle la derivada <span class=\"math inline\">\\(\\operatorname{Si}'(x)\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Por el Teorema Fundamental del Cálculo Parte 1, <span class=\"math inline\">\\(\\operatorname{Si}'(x) = \\dfrac{\\sin x}{x}\\)</span> para <span class=\"math inline\">\\(x \\neq 0\\)</span>.","correct":true,"originalIndex":0},{"text":"La derivada es continua en todo <span class=\"math inline\">\\(\\mathbb{R}\\)</span> definiendo su valor límite en <span class=\"math inline\">\\(x=0\\)</span> como <span class=\"math inline\">\\(\\displaystyle\\lim_{x\\to 0} \\dfrac{\\sin x}{x} = 1\\)</span>.","correct":true,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\operatorname{Si}'(x) = \\dfrac{x\\cos x - \\sin x}{x^2}\\)</span>","correct":false,"originalIndex":2},{"text":"<span class=\"math inline\">\\(\\operatorname{Si}'(x) = \\operatorname{Si}(x) \\cos x\\)</span>","correct":false,"originalIndex":3},{"text":"<span class=\"math inline\">\\(\\operatorname{Si}'(x) = -\\dfrac{\\cos x}{x}\\)</span>","correct":false,"originalIndex":4}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ6_6"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ6_6",
  text: "<strong>Ejercicio 20 (b).</strong> Determine los puntos <span class=\"math inline\">\\(x > 0\\)</span> en los que la función integral del seno <span class=\"math inline\">\\(\\operatorname{Si}(x) = \\displaystyle\\int_0^x \\dfrac{\\sin t}{t}\\,dt\\)</span> alcanza sus máximos relativos. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Los puntos críticos ocurren cuando <span class=\"math inline\">\\(\\operatorname{Si}'(x) = \\dfrac{\\sin x}{x} = 0\\)</span>, es decir, en <span class=\"math inline\">\\(x = n\\pi\\)</span> para <span class=\"math inline\">\\(n = 1, 2, 3, \\dots\\)</span>.","correct":true,"originalIndex":0},{"text":"La derivada cambia de positiva a negativa en los múltiplos impares de <span class=\"math inline\">\\(\\pi\\)</span>: <span class=\"math inline\">\\(x = \\pi, 3\\pi, 5\\pi, \\dots\\)</span>.","correct":true,"originalIndex":1},{"text":"Por lo tanto, la función tiene máximos relativos en <span class=\"math inline\">\\(x = \\pi, 3\\pi, 5\\pi, \\dots\\)</span>.","correct":true,"originalIndex":2},{"text":"Los máximos relativos ocurren en múltiplos pares de <span class=\"math inline\">\\(\\pi\\)</span>: <span class=\"math inline\">\\(x = 2\\pi, 4\\pi, 6\\pi, \\dots\\)</span>.","correct":false,"originalIndex":3},{"text":"Los puntos críticos son mínimos relativos para todos los valores impares de <span class=\"math inline\">\\(n\\)</span>.","correct":false,"originalIndex":4}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ7_7"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ7_7",
  text: "<strong>Ejercicio 20 (c).</strong> Determine la ecuación que satisfacen los puntos de inflexión de la función integral del seno <span class=\"math inline\">\\(\\operatorname{Si}(x) = \\displaystyle\\int_0^x \\dfrac{\\sin t}{t}\\,dt\\)</span> e identifique el primer punto de inflexión positivo. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La segunda derivada de la función es <span class=\"math inline\">\\(\\operatorname{Si}''(x) = \\dfrac{x\\cos x - \\sin x}{x^2}\\)</span>.","correct":true,"originalIndex":0},{"text":"Los puntos de inflexión ocurren donde <span class=\"math inline\">\\(\\operatorname{Si}''(x) = 0\\)</span>, lo que conduce a la ecuación trascendente <span class=\"math inline\">\\(\\tan x = x\\)</span> (para <span class=\"math inline\">\\(x \\neq 0\\)</span>).","correct":true,"originalIndex":1},{"text":"El primer punto de inflexión positivo es la primera solución de <span class=\"math inline\">\\(\\tan x = x\\)</span>, la cual es aproximadamente <span class=\"math inline\">\\(x \\approx 4.4934\\)</span>.","correct":true,"originalIndex":2},{"text":"Los puntos de inflexión ocurren cuando <span class=\"math inline\">\\(\\sin x = 0\\)</span>.","correct":false,"originalIndex":3},{"text":"La ecuación que cumplen los puntos de inflexión es <span class=\"math inline\">\\(\\cos x = x\\)</span>.","correct":false,"originalIndex":4},{"text":"El primer punto de inflexión positivo ocurre en <span class=\"math inline\">\\(x = \\pi\\)</span>.","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ8_8"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ8_8",
  text: "<strong>Ejercicio 2.</strong> Sea la función <span class=\"math inline\">\\(F(x) = \\displaystyle\\int_2^x \\sin(t^2)\\,dt\\)</span>. Analice las propiedades locales de la gráfica de <span class=\"math inline\">\\(F\\)</span> en el punto <span class=\"math inline\">\\(x = 2\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"El valor de la función es <span class=\"math inline\">\\(F(2) = 0\\)</span> por coincidencia de límites de integración.","correct":true,"originalIndex":0},{"text":"La primera derivada es <span class=\"math inline\">\\(F'(2) = \\sin(4) \\approx -0.7568 < 0\\)</span>, lo que implica que <span class=\"math inline\">\\(F\\)</span> es decreciente en <span class=\"math inline\">\\(x=2\\)</span>.","correct":true,"originalIndex":1},{"text":"La segunda derivada es <span class=\"math inline\">\\(F''(2) = 4\\cos(4) \\approx -2.6146 < 0\\)</span>, por lo que la gráfica es cóncava hacia abajo en <span class=\"math inline\">\\(x=2\\)</span>.","correct":true,"originalIndex":2},{"text":"La función tiene un mínimo local en <span class=\"math inline\">\\(x=2\\)</span> porque <span class=\"math inline\">\\(F(2)=0\\)</span>.","correct":false,"originalIndex":3},{"text":"La gráfica es cóncava hacia arriba en <span class=\"math inline\">\\(x=2\\)</span> porque <span class=\"math inline\">\\(F''(2) > 0\\)</span>.","correct":false,"originalIndex":4},{"text":"La función es creciente en <span class=\"math inline\">\\(x=2\\)</span> porque <span class=\"math inline\">\\(F'(2) > 0\\)</span>.","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ9_9"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ9_9",
  text: "<strong>Ejercicio 3 (a).</strong> Se desea aproximar la integral definida de la función <span class=\"math inline\">\\(y = x^4 - 4x^3 + 4x^2\\)</span> en el intervalo <span class=\"math inline\">\\([0, 2]\\)</span> mediante una suma de Riemann de extremo derecho con una partición regular de <span class=\"math inline\">\\(n\\)</span> subintervalos. Seleccione las expresiones correctas para el planteamiento:",
  answers: [{"text":"El ancho de cada subintervalo es <span class=\"math inline\">\\(\\Delta x = \\dfrac{2}{n}\\)</span>.","correct":true,"originalIndex":0},{"text":"Los puntos de evaluación del extremo derecho son <span class=\"math inline\">\\(c_i = \\dfrac{2i}{n}\\)</span> para <span class=\"math inline\">\\(i = 1, 2, \\dots, n\\)</span>.","correct":true,"originalIndex":1},{"text":"La suma de Riemann se expresa como <span class=\"math inline\">\\(S_n = \\displaystyle\\sum_{i=1}^n \\left[ \\left(\\dfrac{2i}{n}\\right)^4 - 4\\left(\\dfrac{2i}{n}\\right)^3 + 4\\left(\\dfrac{2i}{n}\\right)^2 \\right] \\dfrac{2}{n}\\)</span>.","correct":true,"originalIndex":2},{"text":"El ancho de subintervalo es <span class=\"math inline\">\\(\\Delta x = \\dfrac{1}{n}\\)</span>.","correct":false,"originalIndex":3},{"text":"Los puntos de evaluación son <span class=\"math inline\">\\(c_i = \\dfrac{2(i-1)}{n}\\)</span>.","correct":false,"originalIndex":4},{"text":"La suma de Riemann usa <span class=\"math inline\">\\(f(c_i) = \\left(\\dfrac{i}{n}\\right)^4\\)</span>.","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ10_10"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ10_10",
  text: "<strong>Ejercicio 3 (b/c).</strong> Calcule el límite de la suma de Riemann <span class=\"math inline\">\\(S_n\\)</span> planteada en el ejercicio anterior cuando <span class=\"math inline\">\\(n \\to \\infty\\)</span> para hallar el área exacta de la región. Seleccione las afirmaciones correctas:",
  answers: [{"text":"El límite cuando <span class=\"math inline\">\\(n \\to \\infty\\)</span> de la suma de Riemann es equivalente a la integral definida <span class=\"math inline\">\\(\\displaystyle\\int_0^2 (x^4 - 4x^3 + 4x^2)\\,dx\\)</span>.","correct":true,"originalIndex":0},{"text":"La antiderivada de la función es <span class=\"math inline\">\\(F(x) = \\dfrac{x^5}{5} - x^4 + \\dfrac{4x^3}{3}\\)</span>.","correct":true,"originalIndex":1},{"text":"Evaluando los límites de integración obtenemos <span class=\"math inline\">\\(\\left( \\dfrac{32}{5} - 16 + \\dfrac{32}{3} \\right) - 0 = \\dfrac{16}{15}\\)</span>.","correct":true,"originalIndex":2},{"text":"El área exacta bajo la curva es <span class=\"math inline\">\\(\\mathbf{\\dfrac{16}{15}}\\)</span> (aproximadamente <span class=\"math inline\">\\(1.0667\\)</span>).","correct":true,"originalIndex":3},{"text":"El área exacta es <span class=\"math inline\">\\(\\dfrac{8}{15}\\)</span>.","correct":false,"originalIndex":4},{"text":"La antiderivada es <span class=\"math inline\">\\(F(x) = x^5 - 4x^4 + 4x^3\\)</span>.","correct":false,"originalIndex":5},{"text":"El valor del límite es <span class=\"math inline\">\\(\\dfrac{2}{3}\\)</span>.","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ11_11"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ11_11",
  text: "<strong>Ejercicio 13.</strong> Calcule el límite <span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty} \\dfrac{\\sqrt{1} + \\sqrt{2} + \\dots + \\sqrt{n}}{n^{3/2}}\\)</span> identificándolo como el límite de una suma de Riemann. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La expresión del límite se puede reescribir como <span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty} \\sum_{i=1}^n \\sqrt{\\dfrac{i}{n}} \\left(\\dfrac{1}{n}\\right)\\)</span>.","correct":true,"originalIndex":0},{"text":"Esta suma corresponde a la partición de extremo derecho para la función <span class=\"math inline\">\\(f(x) = \\sqrt{x}\\)</span> en el intervalo <span class=\"math inline\">\\([0, 1]\\)</span> con <span class=\"math inline\">\\(\\Delta x = 1/n\\)</span>.","correct":true,"originalIndex":1},{"text":"El límite de la suma es igual a la integral definida <span class=\"math inline\">\\(\\displaystyle\\int_0^1 \\sqrt{x}\\,dx\\)</span>.","correct":true,"originalIndex":2},{"text":"El valor final del límite es <span class=\"math inline\">\\(\\left[ \\dfrac{2}{3}x^{3/2} \\right]_0^1 = \\dfrac{2}{3}\\)</span>.","correct":true,"originalIndex":3},{"text":"La función correspondiente es <span class=\"math inline\">\\(f(x) = x^{3/2}\\)</span>.","correct":false,"originalIndex":4},{"text":"El valor del límite es <span class=\"math inline\">\\(\\dfrac{1}{2}\\)</span>.","correct":false,"originalIndex":5},{"text":"El límite diverge a infinito.","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ12_12"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ12_12",
  text: "<strong>Ejercicio 14.</strong> Calcule el límite <span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty} \\dfrac{1^5 + 2^5 + \\dots + n^5}{n^6}\\)</span> mediante sumas de Riemann e integración. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La expresión de la suma se puede reescribir como <span class=\"math inline\">\\(\\displaystyle\\lim_{n\\to\\infty} \\sum_{i=1}^n \\left(\\dfrac{i}{n}\\right)^5 \\left(\\dfrac{1}{n}\\right)\\)</span>.","correct":true,"originalIndex":0},{"text":"Esta suma representa la suma de Riemann de la función <span class=\"math inline\">\\(f(x) = x^5\\)</span> en el intervalo <span class=\"math inline\">\\([0, 1]\\)</span> con <span class=\"math inline\">\\(\\Delta x = 1/n\\)</span>.","correct":true,"originalIndex":1},{"text":"La integral definida asociada es <span class=\"math inline\">\\(\\displaystyle\\int_0^1 x^5\\,dx\\)</span>.","correct":true,"originalIndex":2},{"text":"El valor exacto de la integral y del límite es <span class=\"math inline\">\\(\\dfrac{1}{6}\\)</span>.","correct":true,"originalIndex":3},{"text":"La integral asociada es <span class=\"math inline\">\\(\\displaystyle\\int_0^1 x^6\\,dx\\)</span>.","correct":false,"originalIndex":4},{"text":"El valor del límite es <span class=\"math inline\">\\(\\dfrac{1}{5}\\)</span>.","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ13_13"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ13_13",
  text: "<strong>Ejercicio 6 (a).</strong> La aproximación de la cuadratura gaussiana de dos puntos para una integral en <span class=\"math inline\">\\([-1, 1]\\)</span> está dada por la regla <span class=\"math inline\">\\(\\displaystyle\\int_{-1}^1 f(x)\\,dx \\approx f\\left(-\\dfrac{1}{\\sqrt{3}}\\right) + f\\left(\\dfrac{1}{\\sqrt{3}}\\right)\\)</span>. Úsela para estimar <span class=\"math inline\">\\(\\displaystyle\\int_{-1}^1 \\cos x\\,dx\\)</span> y compárela con su valor exacto. Seleccione las afirmaciones correctas:",
  answers: [{"text":"El valor exacto de la integral es <span class=\"math inline\">\\(2\\sin(1) \\approx 1.68294\\)</span>.","correct":true,"originalIndex":0},{"text":"La aproximación de dos puntos da <span class=\"math inline\">\\(2\\cos\\left(\\dfrac{1}{\\sqrt{3}}\\right)\\)</span> debido a la paridad de la función coseno.","correct":true,"originalIndex":1},{"text":"Evaluando numéricamente la aproximación obtenemos <span class=\"math inline\">\\(2\\cos(0.57735) \\approx 1.67592\\)</span>.","correct":true,"originalIndex":2},{"text":"El error absoluto cometido en la aproximación es muy bajo, aproximadamente <span class=\"math inline\">\\(0.00702\\)</span>.","correct":true,"originalIndex":3},{"text":"El valor exacto de la integral es <span class=\"math inline\">\\(2\\cos(1)\\)</span>.","correct":false,"originalIndex":4},{"text":"La aproximación gaussiana da exactamente <span class=\"math inline\">\\(2\\)</span>.","correct":false,"originalIndex":5},{"text":"El error absoluto cometido es mayor a <span class=\"math inline\">\\(0.1\\)</span>.","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ14_14"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ14_14",
  text: "<strong>Ejercicio 6 (b).</strong> Use la aproximación de dos puntos de cuadratura gaussiana <span class=\"math inline\">\\(f\\left(-\\dfrac{1}{\\sqrt{3}}\\right) + f\\left(\\dfrac{1}{\\sqrt{3}}\\right)\\)</span> para estimar la integral definida <span class=\"math inline\">\\(\\displaystyle\\int_{-1}^1 \\dfrac{1}{1+x^2}\\,dx\\)</span> y compárela con el valor exacto. Seleccione las afirmaciones correctas:",
  answers: [{"text":"El valor exacto es <span class=\"math inline\">\\(\\displaystyle\\int_{-1}^1 \\dfrac{1}{1+x^2}\\,dx = [\\arctan x]_{-1}^1 = \\dfrac{\\pi}{2} \\approx 1.57080\\)</span>.","correct":true,"originalIndex":0},{"text":"La aproximación gaussiana es <span class=\"math inline\">\\(f(-1/\\sqrt{3}) + f(1/\\sqrt{3}) = \\dfrac{1}{1 + 1/3} + \\dfrac{1}{1 + 1/3}\\)</span> ya que <span class=\"math inline\">\\((\\pm 1/\\sqrt{3})^2 = 1/3\\)</span>.","correct":true,"originalIndex":1},{"text":"El valor obtenido mediante la aproximación es <span class=\"math inline\">\\(\\dfrac{3}{4} + \\dfrac{3}{4} = 1.5\\)</span>.","correct":true,"originalIndex":2},{"text":"El error absoluto cometido es <span class=\"math inline\">\\(|\\pi/2 - 1.5| \\approx 0.07080\\)</span>.","correct":true,"originalIndex":3},{"text":"El valor exacto es <span class=\"math inline\">\\(\\pi\\)</span>.","correct":false,"originalIndex":4},{"text":"La aproximación gaussiana da <span class=\"math inline\">\\(1.25\\)</span>.","correct":false,"originalIndex":5},{"text":"La aproximación es exacta porque el integrando es racional.","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ15_15"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ15_15",
  text: "<strong>Ejercicio 6 (c).</strong> Se sabe que la fórmula de cuadratura gaussiana de dos puntos es exacta (error nulo) para polinomios de grado 3 o menor. Compruebe este hecho integrando la función cúbica <span class=\"math inline\">\\(f(x) = x^3 - 2x^2 + x - 3\\)</span> en el intervalo <span class=\"math inline\">\\([-1, 1]\\)</span>. Seleccione las afirmaciones correctas sobre los resultados exacto y aproximado:",
  answers: [{"text":"El valor exacto de la integral es <span class=\"math inline\">\\(\\displaystyle\\int_{-1}^1 (x^3 - 2x^2 + x - 3)\\,dx = \\left[ \\dfrac{x^4}{4} - \\dfrac{2x^3}{3} + \\dfrac{x^2}{2} - 3x \\right]_{-1}^1 = -\\dfrac{22}{3}\\)</span>.","correct":true,"originalIndex":0},{"text":"En la aproximación gaussiana, los términos de grado impar (cúbico y lineal) se cancelan por simetría: <span class=\"math inline\">\\((-1/\\sqrt{3})^3 + (1/\\sqrt{3})^3 = 0\\)</span> y <span class=\"math inline\">\\((-1/\\sqrt{3}) + (1/\\sqrt{3}) = 0\\)</span>.","correct":true,"originalIndex":1},{"text":"La suma de la aproximación gaussiana se reduce a <span class=\"math inline\">\\(-2\\left(2\\left(\\dfrac{1}{\\sqrt{3}}\\right)^2\\right) - 6 = -\\dfrac{4}{3} - 6 = -\\dfrac{22}{3}\\)</span>.","correct":true,"originalIndex":2},{"text":"La aproximación gaussiana y el valor exacto coinciden perfectamente en <span class=\"math inline\">\\(-\\dfrac{22}{3}\\)</span>, lo que verifica la exactitud para grado 3.","correct":true,"originalIndex":3},{"text":"La aproximación gaussiana da <span class=\"math inline\">\\(-8\\)</span>.","correct":false,"originalIndex":4},{"text":"El valor exacto de la integral es <span class=\"math inline\">\\(-6\\)</span>.","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ16_16"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ16_16",
  text: "<strong>Ejercicio 11.</strong> Demuestre la identidad de integrales <span class=\"math inline\">\\(\\displaystyle\\int_0^x f(t)(x-t)\\,dt = \\int_0^x \\left(\\int_0^t f(v)\\,dv\\right)dt\\)</span> mediante la derivación de ambos miembros respecto a <span class=\"math inline\">\\(x\\)</span>. Definimos <span class=\"math inline\">\\(G(x) = x\\displaystyle\\int_0^x f(t)\\,dt - \\int_0^x tf(t)\\,dt\\)</span> y <span class=\"math inline\">\\(H(x) = \\displaystyle\\int_0^x \\left(\\int_0^t f(v)\\,dv\\right)dt\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Aplicando la regla del producto y el TFC, la derivada de <span class=\"math inline\">\\(G(x)\\)</span> es <span class=\"math inline\">\\(G'(x) = \\displaystyle\\int_0^x f(t)\\,dt + xf(x) - xf(x) = \\int_0^x f(t)\\,dt\\)</span>.","correct":true,"originalIndex":0},{"text":"Por el TFC Parte 1, la derivada del segundo miembro es <span class=\"math inline\">\\(H'(x) = \\displaystyle\\int_0^x f(v)\\,dv\\)</span>.","correct":true,"originalIndex":1},{"text":"Dado que <span class=\"math inline\">\\(G'(x) = H'(x)\\)</span> y que las condiciones iniciales en <span class=\"math inline\">\\(x=0\\)</span> son <span class=\"math inline\">\\(G(0) = H(0) = 0\\)</span>, se demuestra que <span class=\"math inline\">\\(G(x) = H(x)\\)</span> para todo <span class=\"math inline\">\\(x\\)</span>.","correct":true,"originalIndex":2},{"text":"La derivada de <span class=\"math inline\">\\(G(x)\\)</span> es simplemente <span class=\"math inline\">\\(f(x)(x-x) = 0\\)</span>.","correct":false,"originalIndex":3},{"text":"La derivada de <span class=\"math inline\">\\(H(x)\\)</span> es <span class=\"math inline\">\\(f(x)\\)</span>.","correct":false,"originalIndex":4},{"text":"Las condiciones iniciales son <span class=\"math inline\">\\(G(0) = 1\\)</span> y <span class=\"math inline\">\\(H(0) = 1\\)</span>.","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ17_17"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ17_17",
  text: "<strong>Ejercicio 12.</strong> Se desea calcular la integral general <span class=\"math inline\">\\(\\displaystyle\\int f(x)f'(x)\\,dx\\)</span> y aplicarla para evaluar <span class=\"math inline\">\\(\\displaystyle\\int_0^{\\pi/2} \\sin x \\cos x\\,dx\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Usando la sustitución <span class=\"math inline\">\\(u = f(x)\\)</span>, con <span class=\"math inline\">\\(du = f'(x)\\,dx\\)</span>, la integral indefinida es <span class=\"math inline\">\\(\\displaystyle\\int u\\,du = \\dfrac{(f(x))^2}{2} + C\\)</span>.","correct":true,"originalIndex":0},{"text":"Para límites de integración <span class=\"math inline\">\\(a\\)</span> y <span class=\"math inline\">\\(b\\)</span>, se tiene <span class=\"math inline\">\\(\\displaystyle\\int_a^b f(x)f'(x)\\,dx = \\dfrac{1}{2}\\left[ (f(b))^2 - (f(a))^2 \\right]\\)</span>.","correct":true,"originalIndex":1},{"text":"Aplicando la fórmula a <span class=\"math inline\">\\(f(x) = \\sin x\\)</span> en <span class=\"math inline\">\\([0, \\pi/2]\\)</span>, obtenemos <span class=\"math inline\">\\(\\displaystyle\\int_0^{\\pi/2} \\sin x \\cos x\\,dx = \\dfrac{1}{2}[(\\sin(\\pi/2))^2 - (\\sin(0))^2] = \\dfrac{1}{2}[1 - 0] = \\dfrac{1}{2}\\)</span>.","correct":true,"originalIndex":2},{"text":"La antiderivada general es <span class=\"math inline\">\\(F(x) = [f'(x)]^2 + C\\)</span>.","correct":false,"originalIndex":3},{"text":"La integral definida da <span class=\"math inline\">\\(f(b) - f(a)\\)</span>.","correct":false,"originalIndex":4},{"text":"El valor de la integral de seno por coseno en <span class=\"math inline\">\\([0, \\pi/2]\\)</span> es <span class=\"math inline\">\\(1\\)</span>.","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ18_18"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ18_18",
  text: "<strong>Ejercicio 17.</strong> Se puede demostrar la fórmula de la suma de cuadrados <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^n i^2 = \\dfrac{n(n+1)(2n+1)}{6}\\)</span> mediante la suma telescópica de la diferencia <span class=\"math inline\">\\((i+1)^3 - i^3\\)</span>. Seleccione las afirmaciones correctas sobre este procedimiento algebraico:",
  answers: [{"text":"La expansión del binomio da la diferencia <span class=\"math inline\">\\((i+1)^3 - i^3 = 3i^2 + 3i + 1\\)</span>.","correct":true,"originalIndex":0},{"text":"Al sumar telescópicamente de <span class=\"math inline\">\\(1\\)</span> a <span class=\"math inline\">\\(n\\)</span>, el lado izquierdo se reduce a <span class=\"math inline\">\\(\\displaystyle\\sum_{i=1}^n [(i+1)^3 - i^3] = (n+1)^3 - 1^3\\)</span>.","correct":true,"originalIndex":1},{"text":"El lado derecho sumado da <span class=\"math inline\">\\(3\\displaystyle\\sum_{i=1}^n i^2 + 3\\dfrac{n(n+1)}{2} + n\\)</span>.","correct":true,"originalIndex":2},{"text":"Igualando ambos miembros y despejando la suma de cuadrados se obtiene la fórmula correspondiente.","correct":true,"originalIndex":3},{"text":"La diferencia expandida es <span class=\"math inline\">\\((i+1)^3 - i^3 = 3i^2 + 1\\)</span>.","correct":false,"originalIndex":4},{"text":"La suma telescópica del lado izquierdo da como resultado <span class=\"math inline\">\\(n^3\\)</span>.","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ19_19"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ19_19",
  text: "<strong>Ejercicio 18.</strong> La desigualdad triangular para integrales definidas establece que si <span class=\"math inline\">\\(f\\)</span> es integrable en <span class=\"math inline\">\\([a, b]\\)</span> con <span class=\"math inline\">\\(a < b\\)</span>, entonces <span class=\"math inline\">\\(\\left| \\displaystyle\\int_a^b f(x)\\,dx \\right| \\le \\int_a^b |f(x)|\\,dx\\)</span>. Seleccione las justificaciones matemáticas correctas para esta propiedad:",
  answers: [{"text":"Para cualquier número real se cumple la desigualdad lineal <span class=\"math inline\">\\(-|f(x)| \\le f(x) \\le |f(x)|\\)</span>.","correct":true,"originalIndex":0},{"text":"Por la propiedad de conservación de la desigualdad para integrales definidas (monotonía), se tiene <span class=\"math inline\">\\(-\\displaystyle\\int_a^b |f(x)|\\,dx \\le \\int_a^b f(x)\\,dx \\le \\int_a^b |f(x)|\\,dx\\)</span>.","correct":true,"originalIndex":1},{"text":"Usando la equivalencia de desigualdades con valor absoluto: <span class=\"math inline\">\\(-M \\le Y \\le M \\iff |Y| \\le M\\)</span>, se obtiene inmediatamente el resultado.","correct":true,"originalIndex":2},{"text":"La desigualdad es falsa si la función <span class=\"math inline\">\\(f(x)\\)</span> toma valores negativos en el intervalo.","correct":false,"originalIndex":3},{"text":"La desigualdad triangular solo es válida para funciones constantes y simétricas.","correct":false,"originalIndex":4}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ20_20"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ20_20",
  text: "<strong>Ejercicio 15.</strong> Acote el valor de la integral definida <span class=\"math inline\">\\(I = \\displaystyle\\int_0^1 \\sqrt{1+x^4}\\,dx\\)</span>. Seleccione las afirmaciones correctas sobre sus límites e intervalos:",
  answers: [{"text":"Para <span class=\"math inline\">\\(x \\in [0, 1]\\)</span>, se cumple que <span class=\"math inline\">\\(0 \\le x^4 \\le 1\\)</span>, por lo tanto, <span class=\"math inline\">\\(1 \\le 1+x^4 \\le 2\\)</span>.","correct":true,"originalIndex":0},{"text":"Tomando la raíz cuadrada (que es una función creciente), obtenemos <span class=\"math inline\">\\(1 \\le \\sqrt{1+x^4} \\le \\sqrt{2}\\)</span> para todo <span class=\"math inline\">\\(x \\in [0, 1]\\)</span>.","correct":true,"originalIndex":1},{"text":"Por la propiedad de monotonía de las integrales, <span class=\"math inline\">\\(\\displaystyle\\int_0^1 1\\,dx \\le \\int_0^1 \\sqrt{1+x^4}\\,dx \\le \\int_0^1 \\sqrt{2}\\,dx\\)</span>.","correct":true,"originalIndex":2},{"text":"El valor de la integral <span class=\"math inline\">\\(I\\)</span> está acotado entre <span class=\"math inline\">\\(1\\)</span> y <span class=\"math inline\">\\(\\sqrt{2} \\approx 1.4142\\)</span>.","correct":true,"originalIndex":3},{"text":"La integral diverge a infinito.","correct":false,"originalIndex":4},{"text":"Cota inferior de la integral es <span class=\"math inline\">\\(0\\)</span> y cota superior es <span class=\"math inline\">\\(1\\)</span>.","correct":false,"originalIndex":5},{"text":"El valor exacto de la integral es <span class=\"math inline\">\\(1.5\\)</span>.","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ21_21"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ21_21",
  text: "<strong>Ejercicio 16 (a).</strong> Demuestre la propiedad de simetría <span class=\"math inline\">\\(I = \\displaystyle\\int_0^b \\dfrac{f(x)}{f(x)+f(b-x)}\\,dx = \\dfrac{b}{2}\\)</span>, para <span class=\"math inline\">\\(f\\)</span> continua y sin raíces comunes en el denominador. Seleccione las afirmaciones correctas sobre el desarrollo de la demostración:",
  answers: [{"text":"Usando la sustitución <span class=\"math inline\">\\(u = b-x\\)</span>, tenemos <span class=\"math inline\">\\(dx = -du\\)</span>, y los límites de integración se invierten de <span class=\"math inline\">\\([0, b]\\)</span> a <span class=\"math inline\">\\([b, 0]\\)</span>.","correct":true,"originalIndex":0},{"text":"Esto nos permite expresar la integral como <span class=\"math inline\">\\(I = -\\displaystyle\\int_b^0 \\dfrac{f(b-u)}{f(b-u)+f(u)}\\,du = \\int_0^b \\dfrac{f(b-x)}{f(x)+f(b-x)}\\,dx\\)</span> (utilizando <span class=\"math inline\">\\(x\\)</span> como variable muda).","correct":true,"originalIndex":1},{"text":"Sumando ambas expresiones para la integral: <span class=\"math inline\">\\(2I = \\displaystyle\\int_0^b \\dfrac{f(x)+f(b-x)}{f(x)+f(b-x)}\\,dx = \\int_0^b 1\\,dx = b\\)</span>.","correct":true,"originalIndex":2},{"text":"Despejando <span class=\"math inline\">\\(I\\)</span>, se obtiene <span class=\"math inline\">\\(I = \\dfrac{b}{2}\\)</span>.","correct":true,"originalIndex":3},{"text":"La sustitución adecuada es <span class=\"math inline\">\\(u = x+b\\)</span>.","correct":false,"originalIndex":4},{"text":"El resultado de la integral es siempre <span class=\"math inline\">\\(b\\)</span>.","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ22_22"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ22_22",
  text: "<strong>Ejercicio 16 (b).</strong> Use la propiedad de simetría demostrada en la pregunta anterior para evaluar la integral definida <span class=\"math inline\">\\(\\displaystyle\\int_0^1 \\dfrac{\\sin x}{\\sin(1-x)+\\sin x}\\,dx\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La integral corresponde exactamente a la forma simétrica con <span class=\"math inline\">\\(b = 1\\)</span> y <span class=\"math inline\">\\(f(x) = \\sin x\\)</span>.","correct":true,"originalIndex":0},{"text":"Por la propiedad demostrada, el valor de la integral es <span class=\"math inline\">\\(b/2 = 1/2 = 0.5\\)</span>.","correct":true,"originalIndex":1},{"text":"El resultado de la integral es exactamente <span class=\"math inline\">\\(0.5\\)</span>.","correct":true,"originalIndex":2},{"text":"La integral no se puede evaluar analíticamente porque requiere métodos numéricos.","correct":false,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(\\sin(1)\\)</span>.","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(1\\)</span>.","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ23_23"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ23_23",
  text: "<strong>Ejercicio 16 (c).</strong> Extienda la propiedad de simetría al intervalo general <span class=\"math inline\">\\([a, b]\\)</span>, es decir: <span class=\"math inline\">\\(\\displaystyle\\int_a^b \\dfrac{f(x)}{f(x)+f(a+b-x)}\\,dx = \\dfrac{b-a}{2}\\)</span>. Aplíquela para evaluar la integral <span class=\"math inline\">\\(\\displaystyle\\int_1^3 \\dfrac{\\sqrt{x}}{\\sqrt{x}+\\sqrt{4-x}}\\,dx\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"En este caso, los límites de integración son <span class=\"math inline\">\\(a=1\\)</span> y <span class=\"math inline\">\\(b=3\\)</span>, de donde <span class=\"math inline\">\\(a+b-x = 4-x\\)</span>.","correct":true,"originalIndex":0},{"text":"La función es <span class=\"math inline\">\\(f(x) = \\sqrt{x}\\)</span>, y el integrando corresponde exactamente a la forma simétrica.","correct":true,"originalIndex":1},{"text":"El valor de la integral es <span class=\"math inline\">\\(\\dfrac{b-a}{2} = \\dfrac{3-1}{2} = 1\\)</span>.","correct":true,"originalIndex":2},{"text":"El resultado exacto de la integral es <span class=\"math inline\">\\(\\mathbf{1}\\)</span>.","correct":true,"originalIndex":3},{"text":"El resultado es <span class=\"math inline\">\\(2\\)</span>.","correct":false,"originalIndex":4},{"text":"El resultado es <span class=\"math inline\">\\(\\sqrt{3}-1\\)</span>.","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ24_24"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ24_24",
  text: "<strong>Ejercicio 9 (b) parte 1.</strong> Sea <span class=\"math inline\">\\(f\\)</span> una función continua definida en el intervalo <span class=\"math inline\">\\([0, 8]\\)</span> constituida por segmentos de recta: de <span class=\"math inline\">\\((0,0)\\)</span> a <span class=\"math inline\">\\((2,-2)\\)</span>, de <span class=\"math inline\">\\((2,-2)\\)</span> a <span class=\"math inline\">\\((4,0)\\)</span>, de <span class=\"math inline\">\\((4,0)\\)</span> a <span class=\"math inline\">\\((6,2)\\)</span>, y de <span class=\"math inline\">\\((6,2)\\)</span> a <span class=\"math inline\">\\((8,3)\\)</span>. Definimos la función de acumulación <span class=\"math inline\">\\(F(x) = \\displaystyle\\int_0^x f(t)\\,dt\\)</span>. Calcule el valor de <span class=\"math inline\">\\(F(2)\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La región entre la gráfica de <span class=\"math inline\">\\(f\\)</span> y el eje <span class=\"math inline\">\\(t\\)</span> de <span class=\"math inline\">\\(t=0\\)</span> a <span class=\"math inline\">\\(t=2\\)</span> es un triángulo por debajo del eje.","correct":true,"originalIndex":0},{"text":"El área geométrica del triángulo es <span class=\"math inline\">\\(\\dfrac{1}{2} \\cdot 2 \\cdot 2 = 2\\)</span>, pero al estar por debajo del eje <span class=\"math inline\">\\(t\\)</span>, su valor como integral es negativo.","correct":true,"originalIndex":1},{"text":"Por tanto, el valor es <span class=\"math inline\">\\(F(2) = -2\\)</span>.","correct":true,"originalIndex":2},{"text":"<span class=\"math inline\">\\(F(2) = 0\\)</span>","correct":false,"originalIndex":3},{"text":"<span class=\"math inline\">\\(F(2) = 2\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(F(2)\\)</span> no está definida porque la función no es diferenciable en 2.","correct":false,"originalIndex":5}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ25_25"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ25_25",
  text: "<strong>Ejercicio 9 (b) parte 2.</strong> Con la misma función <span class=\"math inline\">\\(f(t)\\)</span> y <span class=\"math inline\">\\(F(x) = \\displaystyle\\int_0^x f(t)\\,dt\\)</span> de la pregunta anterior, calcule <span class=\"math inline\">\\(F(6)\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Separamos la integral: <span class=\"math inline\">\\(F(6) = \\displaystyle\\int_0^4 f(t)\\,dt + \\int_4^6 f(t)\\,dt\\)</span>.","correct":true,"originalIndex":0},{"text":"La integral de <span class=\"math inline\">\\(0\\)</span> a <span class=\"math inline\">\\(4\\)</span> corresponde al triángulo completo por debajo del eje <span class=\"math inline\">\\(t\\)</span>, cuya área integrada es <span class=\"math inline\">\\(\\dfrac{1}{2} \\cdot 4 \\cdot (-2) = -4\\)</span>.","correct":true,"originalIndex":1},{"text":"La integral de <span class=\"math inline\">\\(4\\)</span> a <span class=\"math inline\">\\(6\\)</span> es el triángulo por encima del eje con vértices en <span class=\"math inline\">\\((4,0)\\)</span>, <span class=\"math inline\">\\((6,0)\\)</span> y <span class=\"math inline\">\\((6,2)\\)</span>, cuya área es <span class=\"math inline\">\\(\\dfrac{1}{2} \\cdot 2 \\cdot 2 = 2\\)</span>.","correct":true,"originalIndex":2},{"text":"Por balance de áreas simétricas: <span class=\"math inline\">\\(F(6) = -4 + 2 = -2\\)</span>.","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(F(6) = 0\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(F(6) = -4\\)</span>","correct":false,"originalIndex":5},{"text":"<span class=\"math inline\">\\(F(6) = 2\\)</span>","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ26_26"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ26_26",
  text: "<strong>Ejercicio 9 (b) parte 3.</strong> Con la misma función <span class=\"math inline\">\\(f(t)\\)</span> y <span class=\"math inline\">\\(F(x) = \\displaystyle\\int_0^x f(t)\\,dt\\)</span> de la pregunta anterior, calcule <span class=\"math inline\">\\(F(8)\\)</span> sumando el área trapezoide restante. Seleccione las afirmaciones correctas:",
  answers: [{"text":"El valor de la integral se puede calcular como <span class=\"math inline\">\\(F(8) = F(6) + \\displaystyle\\int_6^8 f(t)\\,dt\\)</span>.","correct":true,"originalIndex":0},{"text":"De <span class=\"math inline\">\\(t=6\\)</span> a <span class=\"math inline\">\\(t=8\\)</span>, la función es un trapecio con bases paralelas <span class=\"math inline\">\\(f(6)=2\\)</span> y <span class=\"math inline\">\\(f(8)=3\\)</span>, y un ancho de <span class=\"math inline\">\\(8-6=2\\)</span>.","correct":true,"originalIndex":1},{"text":"El área del trapecio es <span class=\"math inline\">\\(\\dfrac{2+3}{2} \\cdot 2 = 5\\)</span>.","correct":true,"originalIndex":2},{"text":"Por tanto, sumando las partes tenemos <span class=\"math inline\">\\(F(8) = -2 + 5 = 3\\)</span>.","correct":true,"originalIndex":3},{"text":"<span class=\"math inline\">\\(F(8) = 0\\)</span>","correct":false,"originalIndex":4},{"text":"<span class=\"math inline\">\\(F(8) = 2\\)</span>","correct":false,"originalIndex":5},{"text":"<span class=\"math inline\">\\(F(8) = -3\\)</span>","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ27_27"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ27_27",
  text: "<strong>Ejercicio 9 (c).</strong> Con la misma función <span class=\"math inline\">\\(f(t)\\)</span> y <span class=\"math inline\">\\(F(x) = \\displaystyle\\int_0^x f(t)\\,dt\\)</span> de la pregunta anterior, analice los puntos críticos de <span class=\"math inline\">\\(F(x)\\)</span> en el intervalo abierto <span class=\"math inline\">\\((0, 8)\\)</span> y clasifique su mínimo relativo. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Por el Teorema Fundamental del Cálculo, la derivada es <span class=\"math inline\">\\(F'(x) = f(x)\\)</span>.","correct":true,"originalIndex":0},{"text":"Los puntos críticos ocurren donde <span class=\"math inline\">\\(F'(x) = f(x) = 0\\)</span>, lo cual sucede en <span class=\"math inline\">\\(x=4\\)</span> en el intervalo <span class=\"math inline\">\\((0, 8)\\)</span>.","correct":true,"originalIndex":1},{"text":"Dado que <span class=\"math inline\">\\(f(x)\\)</span> cambia de valores negativos (para <span class=\"math inline\">\\(x < 4\\)</span>) a positivos (para <span class=\"math inline\">\\(x > 4\\)</span>), la prueba de la primera derivada confirma que en <span class=\"math inline\">\\(x=4\\)</span> hay un mínimo relativo único.","correct":true,"originalIndex":2},{"text":"El mínimo relativo de la función es <span class=\"math inline\">\\(F(4) = -4\\)</span>.","correct":true,"originalIndex":3},{"text":"Hay un máximo relativo en <span class=\"math inline\">\\(x=4\\)</span>.","correct":false,"originalIndex":4},{"text":"El punto crítico se encuentra en <span class=\"math inline\">\\(x=2\\)</span> porque ahí la derivada cambia.","correct":false,"originalIndex":5},{"text":"No hay mínimos relativos porque la derivada siempre es positiva.","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ28_28"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ28_28",
  text: "<strong>Ejercicio 10 (c).</strong> Un automóvil acelera y se registran sus velocidades <span class=\"math inline\">\\(v(t)\\)</span> (en millas por hora) en subintervalos regulares de tiempo <span class=\"math inline\">\\(t\\)</span> (en horas) como se muestra en la tabla:\n<br/><br/>\n<table style='width: 60%; margin: auto; border: 1px solid #CBD5E0; border-collapse: collapse; text-align: center; font-size: 15px;'>\n  <tr style='background-color: #EDF2F7; font-weight: bold;'>\n    <th style='padding: 8px; border: 1px solid #CBD5E0;'><span class=\"math inline\">\\(t\\)</span> (horas)</th>\n    <th style='padding: 8px; border: 1px solid #CBD5E0;'><span class=\"math inline\">\\(v(t)\\)</span> (mi/h)</th>\n  </tr>\n  <tr><td style='padding: 6px; border: 1px solid #CBD5E0;'><span class=\"math inline\">\\(0.0\\)</span></td><td style='padding: 6px; border: 1px solid #CBD5E0;'><span class=\"math inline\">\\(0\\)</span></td></tr>\n  <tr><td style='padding: 6px; border: 1px solid #CBD5E0;'><span class=\"math inline\">\\(0.2\\)</span></td><td style='padding: 6px; border: 1px solid #CBD5E0;'><span class=\"math inline\">\\(20\\)</span></td></tr>\n  <tr><td style='padding: 6px; border: 1px solid #CBD5E0;'><span class=\"math inline\">\\(0.4\\)</span></td><td style='padding: 6px; border: 1px solid #CBD5E0;'><span class=\"math inline\">\\(60\\)</span></td></tr>\n  <tr><td style='padding: 6px; border: 1px solid #CBD5E0;'><span class=\"math inline\">\\(0.6\\)</span></td><td style='padding: 6px; border: 1px solid #CBD5E0;'><span class=\"math inline\">\\(55\\)</span></td></tr>\n  <tr><td style='padding: 6px; border: 1px solid #CBD5E0;'><span class=\"math inline\">\\(0.8\\)</span></td><td style='padding: 6px; border: 1px solid #CBD5E0;'><span class=\"math inline\">\\(40\\)</span></td></tr>\n  <tr><td style='padding: 6px; border: 1px solid #CBD5E0;'><span class=\"math inline\">\\(1.0\\)</span></td><td style='padding: 6px; border: 1px solid #CBD5E0;'><span class=\"math inline\">\\(27.5\\)</span></td></tr>\n</table>\n<br/>\nCalcule la aceleración media del automóvil en el intervalo de tiempo <span class=\"math inline\">\\([0, 0.4]\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La aceleración media se define como el cambio de velocidad dividido entre el cambio de tiempo: <span class=\"math inline\">\\(a_{avg} = \\dfrac{v(0.4) - v(0)}{0.4 - 0}\\)</span>.","correct":true,"originalIndex":0},{"text":"Sustituyendo los valores de la tabla: <span class=\"math inline\">\\(a_{avg} = \\dfrac{60 - 0}{0.4} = 150\\text{ mi/h}^2\\)</span>.","correct":true,"originalIndex":1},{"text":"La aceleración media es exactamente <span class=\"math inline\">\\(150\\text{ mi/h}^2\\)</span>.","correct":true,"originalIndex":2},{"text":"La aceleración media es <span class=\"math inline\">\\(120\\text{ mi/h}^2\\)</span>.","correct":false,"originalIndex":3},{"text":"La aceleración media es <span class=\"math inline\">\\(60\\text{ mi/h}^2\\)</span>.","correct":false,"originalIndex":4}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ29_29"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ29_29",
  text: "<strong>Ejercicio 10 (d).</strong> Con los datos de velocidad de la tabla de la pregunta anterior, aproxime el desplazamiento total (distancia recorrida) en el intervalo <span class=\"math inline\">\\([0, 1.0]\\)</span> usando la regla de los trapecios con <span class=\"math inline\">\\(n = 5\\)</span> subintervalos y <span class=\"math inline\">\\(\\Delta t = 0.2\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"La fórmula de la regla de los trapecios es <span class=\"math inline\">\\(S \\approx \\dfrac{\\Delta t}{2} [v(0) + 2v(0.2) + 2v(0.4) + 2v(0.6) + 2v(0.8) + v(1.0)]\\)</span>.","correct":true,"originalIndex":0},{"text":"El factor exterior es <span class=\"math inline\">\\(\\dfrac{\\Delta t}{2} = \\dfrac{0.2}{2} = 0.1\\)</span>.","correct":true,"originalIndex":1},{"text":"La suma ponderada dentro de los corchetes es <span class=\"math inline\">\\(0 + 2(20) + 2(60) + 2(55) + 2(40) + 27.5 = 0 + 40 + 120 + 110 + 80 + 27.5 = 377.5\\)</span>.","correct":true,"originalIndex":2},{"text":"Por tanto, el desplazamiento aproximado es <span class=\"math inline\">\\(0.1 \\cdot 377.5 = 37.75\\)</span> millas.","correct":true,"originalIndex":3},{"text":"El desplazamiento aproximado es <span class=\"math inline\">\\(37.0\\)</span> millas.","correct":false,"originalIndex":4},{"text":"El desplazamiento aproximado es <span class=\"math inline\">\\(45\\)</span> millas.","correct":false,"originalIndex":5},{"text":"La regla de los trapecios da <span class=\"math inline\">\\(35.5\\)</span> millas.","correct":false,"originalIndex":6}],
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
<div class="quiz-placeholder" data-qid="quiz_ProbQ30_30"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_ProbQ30_30",
  text: "<strong>Ejercicio 21.</strong> Determine los límites de integración <span class=\"math inline\">\\(a\\)</span> y <span class=\"math inline\">\\(b\\)</span> (<span class=\"math inline\">\\(a < b\\)</span>) que minimizan el valor de la integral definida <span class=\"math inline\">\\(I = \\displaystyle\\int_a^b (x^2 - 16)\\,dx\\)</span>. Seleccione las afirmaciones correctas:",
  answers: [{"text":"Para minimizar la integral, debemos integrar sobre toda la región donde la función integrando <span class=\"math inline\">\\(f(x) = x^2 - 16\\)</span> es negativa o cero.","correct":true,"originalIndex":0},{"text":"La desigualdad <span class=\"math inline\">\\(x^2 - 16 \\le 0\\)</span> se cumple para el intervalo <span class=\"math inline\">\\([-4, 4]\\)</span>.","correct":true,"originalIndex":1},{"text":"Cualquier intervalo más pequeño omitiría áreas donde el integrando es negativo, y cualquier intervalo más grande añadiría áreas donde es positivo, aumentando el valor de la integral.","correct":true,"originalIndex":2},{"text":"Los límites óptimos son <span class=\"math inline\">\\(a = -4\\)</span> y <span class=\"math inline\">\\(b = 4\\)</span>.","correct":true,"originalIndex":3},{"text":"Los límites óptimos son <span class=\"math inline\">\\(a = 0\\)</span> y <span class=\"math inline\">\\(b = 4\\)</span>.","correct":false,"originalIndex":4},{"text":"Los límites óptimos son <span class=\"math inline\">\\(a = -16\\)</span> y <span class=\"math inline\">\\(b = 16\\)</span>.","correct":false,"originalIndex":5},{"text":"La integral se minimiza cuando <span class=\"math inline\">\\(a = b\\)</span> para dar un valor de 0.","correct":false,"originalIndex":6}],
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

