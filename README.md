proyecto integrador
Procesamiento y Limpieza de Datos JSON con Circe (Scala)
Descripción general
Este proyecto implementa un proceso de lectura, limpieza, normalización y análisis de datos JSON embebidos dentro de un archivo CSV, utilizando Scala y la librería Circe para el procesamiento de JSON.
El objetivo principal del código es extraer el campo crew, el cual contiene información en formato JSON, corregir inconsistencias de formato, normalizar valores nulos, convertir los datos a modelos Scala tipados y, finalmente, analizar la información para obtener estadísticas relevantes.
Tecnologías utilizadas
Scala
Circe (io.circe)
scala.io.Source
Modelo de datos basado en case class (Crew)
¿Qué hace este código?
El programa realiza las siguientes tareas principales:
Lee un archivo CSV desde el sistema de archivos
Identifica la columna crew, que contiene datos en formato JSON
Limpia el JSON mal formado (formato estilo Python)
Convierte el JSON a objetos Scala usando Circe
Normaliza los datos (valores vacíos, espacios, enteros inválidos)
Cuenta valores nulos para análisis de calidad de datos
Genera estadísticas por departamento y por trabajo
Exporta una muestra del resultado final como JSON limpio
Flujo general del procesamiento
1. Lectura del archivo CSV
El archivo CSV se lee completamente en memoria utilizando:
Source.fromFile(ruta, "UTF-8")
Cada línea representa un registro, y la primera línea se usa para identificar los encabezados.

2. Identificación de la columna crew
El programa busca dinámicamente la posición de la columna crew dentro del CSV.
Si la columna no existe, el programa finaliza para evitar errores posteriores.
Esto hace que el código sea robusto ante cambios en el orden de las columnas.
Limpieza del JSON embebido
Uno de los principales problemas del dataset es que el contenido del campo crew no es JSON válido, ya que:
Usa comillas simples (')
Usa valores tipo Python (None, True, False)
Contiene caracteres de escape incorrectos
Para resolver esto, se implementa una función de limpieza previa:
def cleanCrewJson(crewJson: String): String
Esta función transforma el texto a un formato compatible con el estándar JSON:
None → null
True / False → true / false
' → "
Importante:
Circe no limpia el JSON; Circe solo puede procesar JSON válido.
Por eso esta limpieza es un paso previo obligatorio.
Uso de Circe para procesar JSON
1. Conversión automática JSON ↔ Scala
El proyecto utiliza:
import io.circe.generic.auto.*
Esto permite que Circe genere automáticamente los decoders y encoders para la clase Crew, sin necesidad de escribirlos manualmente.
Modelo utilizado:
case class Crew(
  credit_id: Option[String],
  department: Option[String],
  gender: Option[Int],
  id: Option[Int],
  job: Option[String],
  name: Option[String],
  profile_path: Option[String]
)
El uso de Option permite representar correctamente valores null del JSON.
2. Decodificación del JSON con Circe
Una vez limpio el texto JSON, se utiliza:
decode[List[Crew]](jsonLimpio)
Este proceso:
Parsea el JSON
Valida su estructura
Convierte los datos en objetos Scala tipados
Si ocurre un error de parseo, el registro se ignora y el programa continúa, evitando que el proceso se detenga.
3. Generación de JSON limpio
Para exportar o mostrar los datos procesados, se utiliza:
muestra.asJson.spaces2
Gracias a:
import io.circe.syntax.*
Esto convierte los objetos Scala nuevamente a JSON, respetando los valores null y con formato legible.
Normalización y análisis de datos
El código implementa funciones de normalización para:
Eliminar textos vacíos
Unificar espacios
Evitar valores negativos en campos numéricos
Convertir valores inválidos en None
Además, se eliminan duplicados exactos usando .distinct.
Con los datos limpios, el programa:
Cuenta cuántos campos están en null
Muestra los primeros registros procesados
Genera estadísticas por departamento y por tipo de trabajo
Esto permite evaluar la calidad y distribución de la información.
