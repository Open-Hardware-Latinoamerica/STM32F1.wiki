# Hardware Abstraction Layer (HAL)

Es una API en la cual se puede tener acceso a todo los MCU de ST independiente del hardware que lo compone.

## Estructura de la API HAL

Each HAL driver can contain the following data structures: 

• Peripheral handle structures 
• Initialization and configuration structures 
• Specific process structures.

## Clasificación del API

Estas se clasifican en 2 categorías

### API genérica

Esta API contiene todo los elementos comunes a todos los MCU de STM32

### API externas

Esta se  divide en 2 subcategorías

#### API de familia específica

Es una API que aplica solo a funciones disponibles por una familia, por ejemplo el ADC

```c
HAL_StatusTypeDef HAL_ADCEx_InjectedStop(ADC_HandleTypeDef* hadc); 
HAL_StatusTypeDef HAL_ADCEx_InjectedStop_IT(ADC_HandleTypeDef* hadc); 
HAL_StatusTypeDef HAL_ADCEx_InjectedStart(ADC_HandleTypeDef* hadc); 
HAL_StatusTypeDef HAL_ADCEx_InjectedStart_IT(ADC_HandleTypeDef* hadc);
```

#### API de número de parte específico

Esta API esta relacionada solamente al dispositivo especifico, se puede generalizar usando condiciones de precompilación

```c
#if defined(STM32F427xx) || defined(STM32F437xx) || defined(STM32F429xx) || defined(STM32F439xx)

HAL_StatusTypeDef HAL_FLASHEx_OB_SelectPCROP(void); 
HAL_StatusTypeDef HAL_FLASHEx_OB_DeSelectPCROP(void); 

#endif
```

## [[Configuracion HAL]]


