# ARA 2635 — Mountaineer · Snow: detailed usage guide

## English

### What this agent is for
ARA 2635 is a local-first, trilingual (EN/PT/ES) earth & climate agent page themed on **Snow** and voiced as a **Mountaineer**. It helps you reason about a snowy ascent before and during planning: how cold the wind will actually feel on exposed skin, how much liquid water a given depth of snow represents when melted, and how those two numbers change decisions about layers, pacing, turnaround times and water carries. Everything runs in your browser from a single `index.html`; there is no account, no tracking and no network call, so it works in a hut, on a train, or offline at a trailhead.

### Opening the page
Open the published GitHub Pages site, or download the repository and open `index.html` directly in any modern browser. No build step, server or install is required. Use the language switcher (EN / PT / ES) in the header; the choice is remembered locally and every label, hint and result sentence is translated, not just the headings.

### The tools, one by one
1. **Wind chill estimator.** Enter air temperature (°C) and wind speed (km/h). The agent applies the standard wind-chill relationship and reports the *felt* temperature plus a plain-language risk band (for example, when exposed skin can frostbite in minutes). Try a ridge scenario: −10 °C with 40 km/h wind feels far colder than the thermometer suggests, which is exactly when a mountaineer adds a shell layer and face cover before leaving shelter.
2. **Snow water equivalent.** Enter snow depth (cm) and, if you know it, snow density. The agent estimates the millimetres of liquid water stored in that snowpack. Fresh powder holds little water; old, wet spring snow holds much more. Use it to judge how heavy a melting snow bridge may become by afternoon, or how much water you could realistically melt for drinking.
3. **Guided checks.** Short prompts walk you through reading the result: Is the felt temperature below your clothing system's limit? Is the snowpack gaining water weight through the day? Each check ends with a concrete action (add a layer, shorten the route, carry liquid water instead of planning to melt snow).

### A recommended workflow
- **The evening before:** enter the forecast temperature and summit wind; note the felt temperature and pack layers for that number, not the valley number.
- **At the trailhead:** re-enter observed conditions; if wind chill has dropped a band, move the turnaround time earlier.
- **During the ascent:** when snow changes from powder to wet, re-run the snow-water estimate to anticipate heavier, weaker snow on the descent.
- **After the trip:** compare your estimates with what you felt and drank; this calibration makes the next outing's numbers meaningful.

### Safety notes
This page is a planning aid, not a forecast and not avalanche advice. Always combine it with an official mountain weather forecast, an avalanche bulletin where relevant, a map, and your own training. If the felt temperature implies frostbite in minutes, treat exposed-skin stops as timed tasks. Turnaround decisions belong to the party on the mountain, never to a calculator.

### Your data
Inputs and language preference stay in your browser's local storage. Nothing is uploaded. Clearing site data resets the page to defaults.

### Troubleshooting
- *Numbers look unchanged:* check you edited the field you meant and that wind is in km/h, not m/s (multiply m/s by 3.6).
- *A result seems extreme:* wind chill is only defined for cold, windy conditions; in calm or warm air the felt temperature approaches the air temperature.
- *Page looks unstyled offline:* make sure you opened `index.html` itself, not a saved shortcut.

### Verifying the project
Run `node tests/run.mjs` (Node 20). The tests check that the page keeps its trilingual strings, the snow tools, and the banner reference intact.

---

## Português (pt-BR)

### Para que serve este agente
O ARA 2635 é uma página de agente de terra e clima, local-first e trilíngue (EN/PT/ES), com tema **Neve** e voz de **Montanhista**. Ele ajuda a pensar uma ascensão nevada antes e durante o planejamento: quanto frio o vento realmente causa na pele exposta, quanta água líquida uma certa profundidade de neve representa ao derreter, e como esses dois números mudam decisões sobre camadas de roupa, ritmo, horário de retorno e transporte de água. Tudo roda no navegador a partir de um único `index.html`; sem conta, sem rastreamento e sem chamadas de rede, funciona num refúgio, no trem ou offline no início da trilha.

### Abrindo a página
Abra o site publicado no GitHub Pages ou baixe o repositório e abra `index.html` diretamente em qualquer navegador moderno. Não há etapa de build, servidor ou instalação. Use o seletor de idioma (EN / PT / ES) no cabeçalho; a escolha é lembrada localmente e cada rótulo, dica e frase de resultado é traduzida, não só os títulos.

### As ferramentas, uma a uma
1. **Estimador de sensação térmica pelo vento.** Informe a temperatura do ar (°C) e a velocidade do vento (km/h). O agente aplica a relação padrão de wind chill e mostra a temperatura *sentida* e uma faixa de risco em linguagem simples (por exemplo, quando a pele exposta pode congelar em minutos). Teste um cenário de crista: −10 °C com vento de 40 km/h parece muito mais frio do que o termômetro indica — é aí que o montanhista veste a camada corta-vento e cobre o rosto antes de sair do abrigo.
2. **Equivalente em água da neve.** Informe a profundidade da neve (cm) e, se souber, a densidade. O agente estima os milímetros de água líquida guardados naquele manto de neve. Neve fresca e fofa guarda pouca água; neve velha e úmida de primavera guarda muito mais. Use para julgar quanto uma ponte de neve pode pesar à tarde ou quanta água daria para derreter para beber.
3. **Verificações guiadas.** Perguntas curtas ajudam a ler o resultado: a temperatura sentida está abaixo do limite do seu sistema de roupas? O manto está ganhando peso de água ao longo do dia? Cada verificação termina com uma ação concreta (adicionar uma camada, encurtar a rota, levar água líquida em vez de planejar derreter neve).

### Fluxo recomendado
- **Na véspera:** informe a temperatura prevista e o vento do cume; anote a temperatura sentida e prepare as camadas para esse número, não para o do vale.
- **No início da trilha:** informe as condições observadas; se a sensação térmica caiu de faixa, antecipe o horário de retorno.
- **Durante a ascensão:** quando a neve mudar de fofa para úmida, refaça a estimativa de água para antecipar neve mais pesada e fraca na descida.
- **Depois da saída:** compare as estimativas com o que você sentiu e bebeu; essa calibração dá sentido aos números da próxima vez.

### Segurança
Esta página é um auxílio de planejamento, não uma previsão do tempo nem orientação sobre avalanches. Combine sempre com previsão oficial de montanha, boletim de avalanches quando relevante, mapa e seu próprio treinamento. Se a temperatura sentida implica congelamento em minutos, trate paradas com pele exposta como tarefas cronometradas. A decisão de retorno pertence ao grupo na montanha, nunca a uma calculadora.

### Seus dados
Entradas e preferência de idioma ficam no armazenamento local do navegador. Nada é enviado. Limpar os dados do site restaura os padrões.

### Solução de problemas
- *Números não mudam:* confira se editou o campo certo e se o vento está em km/h, não m/s (multiplique m/s por 3,6).
- *Resultado extremo:* o wind chill só é definido para frio com vento; em ar calmo ou quente, a temperatura sentida se aproxima da do ar.
- *Página sem estilo offline:* abra o próprio `index.html`, não um atalho salvo.

### Verificando o projeto
Execute `node tests/run.mjs` (Node 20). Os testes conferem as strings trilíngues, as ferramentas de neve e a referência ao banner.

---

## Español

### Para qué sirve este agente
ARA 2635 es una página de agente de tierra y clima, local-first y trilingüe (EN/PT/ES), con tema **Nieve** y voz de **Montañista**. Ayuda a pensar una ascensión nevada antes y durante la planificación: cuánto frío causa realmente el viento en la piel expuesta, cuánta agua líquida representa una cierta profundidad de nieve al derretirse, y cómo esos dos números cambian decisiones sobre capas de ropa, ritmo, hora de retorno y transporte de agua. Todo funciona en el navegador desde un único `index.html`; sin cuenta, sin rastreo y sin llamadas de red, sirve en un refugio, en el tren o sin conexión al inicio del sendero.

### Abrir la página
Abre el sitio publicado en GitHub Pages o descarga el repositorio y abre `index.html` directamente en cualquier navegador moderno. No hay compilación, servidor ni instalación. Usa el selector de idioma (EN / PT / ES) en el encabezado; la elección se recuerda localmente y cada etiqueta, ayuda y frase de resultado está traducida, no solo los títulos.

### Las herramientas, una a una
1. **Estimador de sensación térmica por viento.** Ingresa la temperatura del aire (°C) y la velocidad del viento (km/h). El agente aplica la relación estándar de wind chill y muestra la temperatura *sentida* y una banda de riesgo en lenguaje sencillo (por ejemplo, cuándo la piel expuesta puede congelarse en minutos). Prueba una cresta: −10 °C con viento de 40 km/h se siente mucho más frío de lo que marca el termómetro; ahí el montañista se pone la capa cortaviento y se cubre la cara antes de salir del refugio.
2. **Equivalente en agua de la nieve.** Ingresa la profundidad de la nieve (cm) y, si la conoces, su densidad. El agente estima los milímetros de agua líquida guardados en ese manto. La nieve fresca y suelta guarda poca agua; la nieve vieja y húmeda de primavera guarda mucha más. Úsalo para juzgar cuánto puede pesar un puente de nieve por la tarde o cuánta agua podrías derretir para beber.
3. **Comprobaciones guiadas.** Preguntas cortas ayudan a leer el resultado: ¿la temperatura sentida está por debajo del límite de tu sistema de ropa? ¿El manto gana peso de agua durante el día? Cada comprobación termina con una acción concreta (añadir una capa, acortar la ruta, llevar agua líquida en vez de planear derretir nieve).

### Flujo recomendado
- **La víspera:** ingresa la temperatura prevista y el viento de la cumbre; anota la temperatura sentida y prepara las capas para ese número, no para el del valle.
- **Al inicio del sendero:** ingresa las condiciones observadas; si la sensación térmica bajó de banda, adelanta la hora de retorno.
- **Durante la ascensión:** cuando la nieve pase de suelta a húmeda, repite la estimación de agua para anticipar nieve más pesada y débil en el descenso.
- **Después de la salida:** compara las estimaciones con lo que sentiste y bebiste; esa calibración da sentido a los números de la próxima vez.

### Seguridad
Esta página es una ayuda de planificación, no un pronóstico ni orientación sobre avalanchas. Combínala siempre con un pronóstico oficial de montaña, boletín de avalanchas cuando corresponda, un mapa y tu propia formación. Si la temperatura sentida implica congelación en minutos, trata las paradas con piel expuesta como tareas cronometradas. La decisión de retorno pertenece al grupo en la montaña, nunca a una calculadora.

### Tus datos
Las entradas y la preferencia de idioma quedan en el almacenamiento local del navegador. Nada se sube. Borrar los datos del sitio restaura los valores por defecto.

### Solución de problemas
- *Los números no cambian:* revisa que editaste el campo correcto y que el viento está en km/h, no m/s (multiplica m/s por 3,6).
- *Resultado extremo:* el wind chill solo se define para frío con viento; con aire calmo o cálido, la temperatura sentida se acerca a la del aire.
- *Página sin estilo sin conexión:* abre el propio `index.html`, no un acceso directo guardado.

### Verificar el proyecto
Ejecuta `node tests/run.mjs` (Node 20). Las pruebas comprueban las cadenas trilingües, las herramientas de nieve y la referencia al banner.
