## Configuracion basica del STM32F1XX

### Seleccionar el MCU

Este apartado es solo para la [[STM32 Blue pill]] asi que toda la explicacion se realizara en base a esa  placa.

Esta placa esta disenada con el [STM32F103C8T6](https://www.st.com/resource/en/datasheet/cd00161566.pdf) asi que ese sera el componente que seleccionesmos en la interfaz de [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)

#### Crear nuevo proyecto STM32

*File-->New--> STM32 Project*

#### Seleccionar STM32F103C8T6

![](adjuntos/seleccion_MCU.png)

Luego se presiona contuar, se asig aun nombre de componente y listo

### Configuracion de reloj

Para poder obtener el mejor rendimiento del [[STM32 Blue pill]] es necesario habilitar el acceso al reloj externo, en este caso la placa cuenta con un cristall externo de 8MHz

Configuraremos la velocidad maxima y de esta forma se hara para la mayoria de los ejemplos, en caso se requiera bajar la velocidad ya se contara con la informacion necesaria para hacerlo

HAbilitar **RCC** en **system Core** y Habilitar **High Speed Clock (HSC)**

![](adjuntos/clock.png)

En la pestana **Clock Configuration** seleccionar los siguientes componentes

* PLL Source Mux = HSE
* PLL = 8
* PLL MUL= X9
* System Clock Mux = PLL_CLOCK
* SYSCLK = 72
* AHB Prescaler = 1

Con esta configuracion se obtinen 72 MHz. 

![](adjuntos/system_clock.png)

Con esto ya se tendria configurado el reloj del sistema, este es el punto de partida para todos los proyectos con STM32

Para finalizar se presionar el boton de generar codigo. 

Esta configuracion genera el siguiente codigo, en el cual se pueden ver todas las etapas configuradas en el entorno grafico

```c
void SystemClock_Config(void)
{
  /*Se inicia la estructura en 0 para eliminar 
  cualquier basura que pueda existir en los registros*/
  RCC_OscInitTypeDef RCC_OscInitStruct = {0}; 
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  /** Initializes the RCC Oscillators according to the specified parameters
  * in the RCC_OscInitTypeDef structure.
  */
  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSE;
  RCC_OscInitStruct.HSEState = RCC_HSE_ON;
  RCC_OscInitStruct.HSEPredivValue = RCC_HSE_PREDIV_DIV1;
  RCC_OscInitStruct.HSIState = RCC_HSI_ON;
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_ON;
  RCC_OscInitStruct.PLL.PLLSource = RCC_PLLSOURCE_HSE;
  RCC_OscInitStruct.PLL.PLLMUL = RCC_PLL_MUL9;
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();
  }

  /** Initializes the CPU, AHB and APB buses clocks
  */
  RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK|RCC_CLOCKTYPE_SYSCLK
                              |RCC_CLOCKTYPE_PCLK1|RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_PLLCLK;
  RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV2;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;

  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_2) != HAL_OK)
  {
    Error_Handler();
  }
}
```

Esta funcion es llamada en el `main.c` despues de `HAL_Init()`

# Configuracion de HAL

La configuracion se realiza atravez del archivo stm32f**4**xx_ha_config.h no es necesario modificar este archivo, si se quiere hacer algun cambio se puede instanciar y cambiar segun la tabla disponible en [Descripcion of STM32F4 HAL and LL](https://www.st.com/resource/en/user_manual/um1725-description-of-stm32f4-hal-and-lowlayer-drivers-stmicroelectronics.pdf) *seccion 3.10 - tabla 11*




[[STM32F103_HAL]]

Volver a [[HAL]]
