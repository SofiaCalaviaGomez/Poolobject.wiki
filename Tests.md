Aquí tienes una descripción detallada de cada uno de los tests implementados en la clase ReusablePoolTest para la wiki del proyecto:

## Tests de ReusablePool

### testGetInstance
Verifica el funcionamiento del patrón Singleton en la clase ReusablePool. El test comprueba que:
- La instancia obtenida mediante getInstance() no sea nula
- Al solicitar múltiples instancias, se devuelva siempre la misma referencia (característica esencial del patrón Singleton)

### testAcquireReusable
Prueba la funcionalidad para adquirir objetos reutilizables del pool. Este test verifica que:
- El objeto adquirido del pool no sea nulo
- El objeto retornado sea una instancia válida de la clase Reusable
- No se lance ninguna excepción durante el proceso normal de adquisición

### testReleaseReusable
Evalúa el mecanismo para liberar objetos reutilizables y devolverlos al pool. El test:
- Crea un nuevo objeto Reusable
- Lo libera al pool mediante releaseReusable()
- Adquiere un objeto del pool y verifica que sea el mismo que fue liberado anteriormente
- Comprueba que el pool tenga al menos un objeto disponible después de la liberación

### testAcquireReusableWhenNoFreeInstances
Prueba el comportamiento del pool cuando se intenta adquirir más objetos de los disponibles. Este test:
- Adquiere todos los objetos disponibles del pool
- Intenta adquirir un objeto adicional y verifica que se lance la excepción NotFreeInstanceException
- Comprueba que el mensaje de la excepción sea correcto
- Devuelve los objetos al pool para dejar el entorno limpio

### testReleaseReusableDuplicated
Verifica que no se puedan liberar objetos duplicados al pool. El test:
- Adquiere un objeto del pool
- Lo libera una vez
- Intenta liberarlo nuevamente y verifica que se lance la excepción DuplicatedInstanceException
- Comprueba que el mensaje de la excepción sea el esperado

### testPoolCycleOperations
Realiza una prueba completa del ciclo de operaciones del pool para verificar su comportamiento LIFO (Last In, First Out). El test:
- Adquiere todos los objetos disponibles y verifica que sean referencias distintas
- Libera los objetos en un orden específico
- Vuelve a adquirirlos y verifica que se respete el orden LIFO (el último objeto liberado debe ser el primero en ser adquirido)

### testReusableUtil
Evalúa la funcionalidad del método util() de la clase Reusable. El test verifica que:
- El string retornado contenga el código hash del objeto
- El mensaje incluya el texto esperado ":Uso del objeto Reutilizable"

### testExceptionMessages
Comprueba que las clases de excepción proporcionen los mensajes correctos. El test verifica:
- El mensaje de NotFreeInstanceException sea "No hay más instancias reutilizables disponibles. Reintentalo más tarde"
- El mensaje de DuplicatedInstanceException sea "Ya existe esa instancia en el pool."