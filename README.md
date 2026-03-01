# ChatBot en Botpress y Make
Proyecto de desarrollo de un chatbot en Botpress, conectado a una automatización de procesos en Make, diseñado para descubrir una ciudad conversando, permitiendo obtener datos como:
- La población
- Comida típica
- El clima
- Sitios turísticos

## Botpress
<img width="1273" height="276" alt="image" src="https://github.com/user-attachments/assets/d68f1bd1-64e2-4c8b-aa43-c5f616b84eeb" />

## Make
<img width="1165" height="370" alt="image" src="https://github.com/user-attachments/assets/1c0207ff-b600-4480-8aa1-638dbb6a8eff" />
<img width="1239" height="466" alt="image" src="https://github.com/user-attachments/assets/7b82a21e-25a0-47f2-a9ea-5cd215b5d31b" />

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
