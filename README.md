# ChatBot en Botpress y Make
Proyecto de desarrollo de un chatbot en Botpress, conectado a una automatización de procesos en Make, diseñado para descubrir una ciudad conversando, permitiendo obtener datos como:
- La población
- Comida típica
- El clima
- Sitios turísticos

## Configuración

### Botpress:
- Primero que todo será necesario crear una cuenta en `https://botpress.com/es`
- Una vez creada la cuenta será necesario crear un bot, bastará con dar clic en el botón **Create bot**
- Seleccionaremos Botpress Studio y para importar, le daremos clic al icono de Botpress, luego la opción **Import/Export** y finalmente **Import from file**

### Make
- Primero que todo será necesario crear una cuenta en `https://www.make.com/en`
- Adicionalmente para este ejercicio necesitaremos una API Key del servicio OpenWeather `https://openweathermap.org/api` y una API Key del servicio de Gemini AI `https://aistudio.google.com/`
- Una vez creada la cuenta será necesario crear nuestros flujos de procesos, para lo cual en el menú lateral izquierdo se dará clic en **Scenarios**
- Crearemos un nuevo escenario y una vez nos encontremos en modo edición, bastará con dar clic en el botón al lado de **share** y seleccionando **Import blueprint**

**Nota:**
Al importar el escenario, se deberá configurar la conexión para OpenWeather como para Gemini AI:
- Para OpenWeather seleccionamos el nodo HTTP en el segundo flujo y en la sección **Query parameters** buscaremos la opción **appid**, en el valor se colocará la API Key obtenida del servicio
- Para Gemini AI seleccionamos el nodo Google Gemini AI del primer flujo, nos aparecerá un botón con el título **Connection**, bastará con darle clic y colocar la API Key obtenida
