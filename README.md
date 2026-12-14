# MLflow + Docker: del dato al modelo desplegado

## Propósito del proyecto

Este proyecto muestra el ciclo de vida de un modelo tradicional de Machine Learning, desde los datos hasta la inferencia. Se basa en el tutorial [Machine Learning Model Serving for Newbies with MLflow](https://towardsdatascience.com/machine-learning-model-serving-for-newbies-with-mlflow-76f9f0ac3cb2/?sk=3fabd570be956c5830591f9ac0fa7991).

El clasificador se utiliza como ejemplo pedagógico: el foco está en cómo se prepara la información, se entrena y evalúa un modelo, se registra y versiona, y finalmente se despliega para recibir datos. El entrenamiento, MLflow, el registro y el serving se ejecutan en contenedores Docker. La instalación local de Python es opcional y se limita a la exploración del dataset.

## Datos y modelo

Los scripts utilizan el conjunto de datos de cáncer de mama incluido en `scikit-learn`; no descargan datos externos. El conjunto contiene 30 características numéricas y una variable objetivo. El código separa las características (`features`) del objetivo (`target`) y divide los datos de forma estratificada en conjuntos de entrenamiento y prueba, con una semilla fija para que la partición sea reproducible.

Que el dataset venga integrado en una librería no implica que se haya validado su calidad para un uso productivo. Este ejercicio no realiza una auditoría de datos ni una selección manual de características. Aplica `StandardScaler` como transformación dentro de una tubería (`Pipeline`) de `scikit-learn`, junto con un `RandomForestClassifier` de 100 árboles. La tubería se guarda con el estimador para aplicar la misma transformación cuando el modelo recibe datos nuevos.

En el flujo con Registry se calculan las métricas `accuracy_train` y `accuracy_test`. Estas permiten comparar el desempeño sobre los datos de entrenamiento y prueba, aunque no sustituyen una evaluación completa del modelo. La predicción se adapta para devolver la probabilidad de la clase positiva, redondeada a cuatro decimales, en lugar de la etiqueta de clase.

## Componentes y flujo con MLflow

El flujo principal, definido en `docker-compose.yml`, se compone de tres servicios:

- **`server`** inicia el servidor de MLflow. Utiliza SQLite (`mlflow.db`) como backend de tracking y guarda los artefactos bajo `mlflow-artifact-root`. La interfaz permite consultar experimentos, ejecuciones, métricas y modelos registrados.
- **`trainmodel`** ejecuta `clf-train-registry.py` una vez que el servidor está disponible. El script entrena el modelo, registra la ejecución en el experimento `my-experiment`, guarda las métricas y el modelo como artefacto, y crea una versión de `clf-model` en el Model Registry. También incluye un ejemplo de entrada para que MLflow pueda inferir la firma del modelo. Al quedar lista la versión, se le asigna el alias `Staging`.
- **`servemodel`** espera a que el entrenamiento termine y sirve el modelo identificado por `models:/clf-model@Staging`. El alias permite referirse a la versión designada para esa etapa sin fijar el servicio a un número de versión concreto.

El modelo desplegado recibe datos mediante la API de MLflow y devuelve probabilidades. El conjunto de prueba se puede escribir en `test.csv` para ilustrar el consumo de esa API. Los contenedores montan el directorio del proyecto, por lo que los artefactos y archivos generados quedan disponibles localmente.

## Los dos scripts de entrenamiento

- **`clf-train-registry.py`** usa un servidor de tracking, registra métricas y artefactos, crea una versión del modelo en el Registry y le asigna el alias `Staging`. Es el script del flujo integral.
- **`clf-train.py`** entrena el mismo tipo de modelo y lo guarda localmente en formato MLflow, pero no registra la ejecución, las métricas ni una versión en el Model Registry.

Por lo tanto, “sin Registry” no significa “sin MLflow”: el modelo local también se guarda y se sirve usando MLflow. La diferencia es que no existe el ciclo centralizado de tracking y versionado del servidor.

## Los archivos Compose

- **`docker-compose.yml`** representa el flujo completo: servidor MLflow, entrenamiento con tracking y Registry, y serving de la versión asociada al alias `Staging`.
- **`docker-compose-no-registry.yml`** ejecuta el entrenamiento y el serving del modelo local, sin servidor de tracking ni Model Registry.
- **`compose-server.yml`** inicia únicamente el servidor MLflow; no entrena ni despliega un modelo.

El flujo completo requiere que los servicios de entrenamiento y serving se coordinen con el servidor MLflow: el entrenamiento espera a que el servidor esté saludable y el serving espera a que el entrenamiento termine correctamente.

## Relación con el Data Lifecycle

| Data Lifecycle | Ciclo de vida del modelo en este proyecto |
|---|---|
| **Ingestión:** obtener los datos de una fuente. | Cargar el dataset incluido en `scikit-learn`. |
| **Transformación:** preparar datos para su uso. | Separar características y objetivo, dividir los datos y aplicar el escalador. |
| **Consumo:** utilizar los datos transformados. | Enviar filas a la API y consumir las probabilidades predichas. |
|  | Entrenar el estimador con los datos de entrenamiento. |
|  | Validar el modelo con los datos de prueba y registrar métricas. |
|  | Registrar y versionar el artefacto; identificar una versión con el alias `Staging`. |
|  | Desplegar el modelo y atender solicitudes de inferencia. |

Ingestión, transformación y consumo siguen siendo conceptos relevantes. El ciclo de vida del modelo los amplía: además de preparar y consumir datos, se deben entrenar y validar modelos, conservar sus artefactos y métricas, administrar versiones y desplegar una versión para realizar inferencias.
